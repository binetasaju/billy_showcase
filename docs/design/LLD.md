# Billy — Low-Level Design

Sequence diagrams for Billy's main flows, with the modules and Firestore paths each step touches. For the big picture, see [HLD.md](HLD.md).

- [1. Sign-in and cloud sync start](#1-sign-in-and-cloud-sync-start)
- [2. Scanning and reading a receipt](#2-scanning-and-reading-a-receipt)
- [3. Gemini proxy](#3-gemini-proxy)
- [4. Splitting and saving a bill](#4-splitting-and-saving-a-bill)
- [5. Sharing and joining a bill](#5-sharing-and-joining-a-bill)
- [6. Paying by UPI (Android)](#6-paying-by-upi-android)
- [7. Paying by UPI (iOS / fallback)](#7-paying-by-upi-ios--fallback)
- [8. Live payment updates between phones](#8-live-payment-updates-between-phones)
- [9. Editing, closing and deleting a bill](#9-editing-closing-and-deleting-a-bill)
- [10. Over-the-air updates](#10-over-the-air-updates)

---

## 1. Sign-in and cloud sync start

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Login as login.tsx
    participant Auth as services/auth
    participant FA as Firebase Auth
    participant AS as authStore
    participant CS as cloudSync
    participant BSy as billSync
    participant GSy as groupSync
    participant FS as Firestore

    User->>Login: Continue with Google / email
    Login->>Auth: signIn()
    Auth->>FA: signInWithCredential / signInWithEmailAndPassword
    FA-->>Auth: Firebase user + ID token
    Auth-->>AS: session saved
    AS-->>CS: session changed (signed in)
    CS->>FS: publishProfile users/{authUid}, emails/{email}
    CS->>BSy: startBillSync(db, me)
    BSy->>FS: listen bills where memberUids contains authUid
    loop for each bill
        BSy->>FS: listen bills/{id}/payments
    end
    CS->>GSy: startGroupSync(db, authUid)
    GSy->>FS: listen users/{authUid}/groups + sharedGroups
    CS->>FS: upload bills that exist only on this phone (once each)
    FS-->>BSy: snapshots (incl. pending local writes)
    BSy-->>CS: cloud bills
    CS-->>AS: groupStore updated → screens re-render
```

When the user signs out, the listeners stop and cloud copies are removed from the phone. Bills that were never uploaded stay.

---

## 2. Scanning and reading a receipt

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Home as Home / Preview
    participant Scan as documentScanner
    participant Ext as billExtraction
    participant OCR as ocr + mlkitOcr
    participant Parse as parseBill
    participant Gem as gemini.ts
    participant API as Billy API
    participant Match as matchItems
    participant Rec as reconcileBill
    participant BS as billStore

    User->>Home: Scan bill
    Home->>Scan: scanReceipt()
    alt scanner available
        Scan-->>Home: cropped, flattened image URI
    else unavailable or cancelled
        Home->>Home: fall back to camera / gallery
    end
    User->>Home: Continue
    Home->>Ext: extractBill(uri, onStage)
    Ext-->>Home: onStage("reading")
    Ext->>OCR: compress (1200px, JPEG 0.8) → base64
    Ext->>OCR: ML Kit text recognition (on device)
    OCR-->>Ext: raw text lines (+ optional blocks)
    Ext-->>Home: onStage("building")
    Ext->>Parse: parseBill(rawText, imageBase64)
    Parse->>Gem: generateContent (responseSchema JSON)
    Gem->>API: POST /api/gemini + Firebase ID token
    API-->>Gem: Gemini response
    alt 503 busy / 429 quota / timeout
        Gem->>API: retry with backup model
    end
    alt Gemini unreachable
        Parse->>Parse: offline parser on OCR text
    end
    Parse-->>Ext: ParsedBill (items, charges, printed total, isBill)
    alt isBill == false
        Ext-->>Home: ExtractionError("not a bill")
    else a bill
        Ext->>Match: match items to text positions
        Ext->>Rec: reconcile charges with printed total
        Rec-->>Ext: keep / drop GST lines, flag mismatch
        Ext->>BS: save draft bill
        Ext-->>Home: done → /review-items
    end
```

---

## 3. Gemini proxy

```mermaid
sequenceDiagram
    autonumber
    participant App as gemini.ts (app)
    participant FA as Firebase Auth (SDK)
    participant API as backend/api/gemini.ts
    participant Tok as lib/firebaseToken
    participant GK as Google public keys
    participant Gem as Gemini API

    App->>FA: getIdToken()
    FA-->>App: ID token
    App->>API: POST /api/gemini { model, request } Authorization: Bearer token
    API->>Tok: verify(token)
    Tok->>GK: fetch signing certs (cached)
    Tok-->>API: valid (aud = Billy project) or reject
    alt token invalid
        API-->>App: 401
    else model not allow-listed
        API-->>App: 400
    else ok
        API->>Gem: forward request with server API key
        Gem-->>API: response
        API-->>App: same status + body
    end
```

The app gets back the raw response, so its own retry logic still sees `429` and `503`.

---

## 4. Splitting and saving a bill

```mermaid
sequenceDiagram
    autonumber
    actor Creator
    participant Rev as review-items
    participant Ppl as participants
    participant Spl as split screen<br/>(equal / item-wise / custom)
    participant Calc as calculateSettlement
    participant Save as saveSplit
    participant GS as groupStore
    participant BSy as billSync
    participant FS as Firestore

    Creator->>Rev: fix items, prices, charges
    Rev->>Ppl: next
    Creator->>Ppl: add people (contacts, saved group, Billy user by email)
    Ppl->>Spl: choose split method
    Creator->>Spl: assign items / amounts
    Spl->>Calc: calculateSettlement(bill, people, method)
    Note over Calc: per-person item totals<br/>+ proportional tax & service charge<br/>→ payments: each person → payer
    Calc-->>Spl: shares + settlement transactions
    Creator->>Spl: Save
    Spl->>Save: saveSplit(...)
    Save->>GS: createGroup / updateGroup (status derived)
    GS->>GS: persist to AsyncStorage, notify screens
    GS->>BSy: save(bill)
    BSy->>FS: batch write
    Note over FS: bills/{id} (memberUids, participantUids, inviteCode)<br/>bills/{id}/payments/{from__to} status=pending<br/>invites/{code} (title, names, linked)
    Save-->>Spl: billId → /group/{id}
```

---

## 5. Sharing and joining a bill

```mermaid
sequenceDiagram
    autonumber
    actor Creator
    actor Friend
    participant GD as group/[id] (creator)
    participant WA as WhatsApp
    participant Web as billy-ed9eb.web.app
    participant BL as bill/[id] (friend)
    participant PI as pendingInvite
    participant BSy as billSync
    participant FS as Firestore
    participant Rules as Security rules

    Creator->>GD: Share link to everyone
    GD->>WA: https://…/bill/{id}?c={inviteCode}
    Friend->>WA: tap link
    alt Billy installed (Android App Links)
        WA->>BL: open bill/{id}?c=…
    else not installed
        WA->>Web: open page → "Open in Billy" / get the app
    end
    alt not signed in
        BL->>PI: remember link
        Friend->>BL: sign up / sign in
        PI-->>BL: resume link
    end
    BL->>BSy: getInvite(code)
    BSy->>FS: get invites/{code}
    FS-->>BL: title + participant names (linked or not)
    Friend->>BL: "I'm Priya"
    BL->>BSy: joinBill(billId, code, pid)
    BSy->>FS: update bills/{id} memberUids += me, participantUids.pid = me, joinCode, joinPid
    FS->>Rules: isJoin()?
    Note over Rules: code matches · adding only myself<br/>· exactly one unlinked participant
    alt refused (join still applying)
        Rules-->>BSy: permission denied
        BSy->>BSy: retry listener 400ms, 800ms… (up to 8)
    else allowed
        Rules-->>FS: commit
    end
    FS-->>BSy: bill now visible (memberUids contains me)
    BSy-->>BL: bill + payments loaded
    BL->>BL: router.replace(/group/{id})
```

---

## 6. Paying by UPI (Android)

The local `UpiIntent` native module opens the UPI app **for a result**, so a successful payment is marked automatically.

```mermaid
sequenceDiagram
    autonumber
    actor Payer
    participant GD as group/[id]
    participant UPIs as upi.ts
    participant Mod as UpiIntentModule.kt
    participant PM as Android PackageManager
    participant App as GPay / PhonePe / Paytm
    participant Res as upiResult
    participant GS as groupStore
    participant FS as Firestore

    Payer->>GD: Pay ₹420
    GD->>UPIs: buildUpiUri(pa, pn, am, tn)
    UPIs-->>GD: upi://pay?pa=…&am=420.00&cu=INR
    GD->>Mod: pay(uri, "Pay with")
    Mod->>PM: queryIntentActivities(uri)
    alt apps listed
        Mod->>App: startActivityForResult(chooser)
    else none listed (some ColorOS / MIUI)
        Mod->>App: startActivityForResult(intent) directly
        alt ActivityNotFoundException
            Mod-->>GD: launched=false
            GD->>GD: copy UPI ID + "No UPI app found"
        end
    end
    Payer->>App: enter UPI PIN
    App-->>Mod: onActivityResult(response)
    Mod-->>GD: { launched, resultCode, response }
    GD->>Res: parseUpiResponse(response)
    alt SUCCESS
        GD->>GS: markSettlementPaid(…, "upi", txnRef)
        GS->>FS: update payments/{id} status=paid, paidAt, upiRef, markedBy
        GD->>GD: toast "Paid via UPI"
    else FAILURE
        GD->>GD: "Payment didn't go through"
    else no clear answer
        GD->>Payer: "Did the payment go through?"
        Payer->>GD: Yes → markSettlementPaid
    end
```

---

## 7. Paying by UPI (iOS / fallback)

iOS has no chooser for `upi://` and returns no result, so Billy finds the installed apps itself and asks the payer afterwards.

```mermaid
sequenceDiagram
    autonumber
    actor Payer
    participant GD as group/[id]
    participant UPIs as upi.openUpiPayment
    participant L as Linking
    participant Sheet as ActionSheetIOS
    participant App as UPI app

    Payer->>GD: Pay
    GD->>GD: setActiveTx(pending)
    GD->>UPIs: openUpiPayment(config)
    loop GPay, PhonePe, Paytm
        UPIs->>L: canOpenURL(gpay://upi/pay?… etc.)
    end
    alt exactly one installed
        UPIs->>L: openURL(that app)
    else several
        UPIs->>Sheet: "Pay with" menu
        Payer->>Sheet: pick app (or Cancel → return false)
        UPIs->>L: openURL(picked)
    else none, but upi:// opens
        UPIs->>L: openURL(upi://…)
    else nothing
        UPIs->>UPIs: copy UPI ID + "No UPI app found"
        UPIs-->>GD: false → clear activeTx
    end
    L->>App: open with amount filled in
    Payer->>App: pay
    Payer->>GD: return to Billy
    GD->>Payer: "Did the payment go through?"
    Payer->>GD: Yes → markSettlementPaid(…, "upi")
```

`LSApplicationQueriesSchemes` in `app.json` must list every scheme checked here (`upi`, `gpay`, `tez`, `phonepe`, `paytmmp`).

---

## 8. Live payment updates between phones

```mermaid
sequenceDiagram
    autonumber
    participant P1 as Friend's phone
    participant FS as Firestore
    participant Rules as Security rules
    participant P2 as Creator's phone
    participant GS2 as groupStore (creator)
    participant UI2 as Screens (creator)

    P1->>FS: update bills/{id}/payments/{from__to} status=paid
    FS->>Rules: isMarkPaid()?
    Note over Rules: was pending · only status fields change<br/>· markedBy = me · me is payer or payee
    Rules-->>FS: allowed
    FS-->>P1: local snapshot right away (pending write)
    FS-->>P2: payments snapshot (listener)
    P2->>GS2: mirror payment → deriveStatus()
    GS2-->>UI2: "2 of 3 paid" / Settled
    Note over UI2: Pay Bills, Home, History,<br/>and monthly totals update
```

If the friend is offline, Firestore queues the write and sends it on reconnect. Their own screen shows "paid" immediately.

---

## 9. Editing, closing and deleting a bill

```mermaid
sequenceDiagram
    autonumber
    actor Creator
    participant Sheet as "Something wrong?" sheet
    participant GD as group/[id]
    participant GS as groupStore
    participant BSy as billSync
    participant FS as Firestore

    Creator->>Sheet: tap flag icon
    alt no one has paid (canEditBill)
        Creator->>Sheet: Edit bill
        Sheet->>GD: open split flow in edit mode
        GD->>GS: updateGroup (same id, new settlements)
        GS->>BSy: save → batch rewrite bill + payments + invite
    else someone has paid (canClose)
        Creator->>Sheet: Close bill → confirm
        GD->>GS: closeBill(id)
        GS->>BSy: closeBill
        BSy->>FS: batch: bill closed=true, pending payments → cancelled
    end
    opt Delete bill → confirm
        GD->>GS: deleteGroup(id)
        GS->>BSy: deleteBill
        BSy->>FS: delete payments, invite, bill
    end
    Note over Sheet: Non-creators see "Tell {creator}"<br/>which opens the share sheet with a message
```

---

## 10. Over-the-air updates

```mermaid
sequenceDiagram
    autonumber
    participant Dev as Developer
    participant EAS as EAS Update (expo.dev)
    participant Phone as Installed Billy
    participant Upd as expo-updates

    Dev->>EAS: eas update --channel production
    Note over EAS: bundle tagged runtimeVersion 1.0.0
    Phone->>Upd: app launch
    Upd->>EAS: check (channel=production, runtime=1.0.0)
    alt newer compatible update
        EAS-->>Upd: manifest + assets
        Upd->>Upd: download in background
        Note over Phone: current launch keeps old bundle<br/>(LAUNCH_WAIT_MS = 0)
        Phone->>Upd: next launch → new bundle
    else none, or different runtime
        EAS-->>Upd: no update
    end
```

When a release changes native code, `runtimeVersion` is raised, so older APKs never receive a bundle they can't run.

