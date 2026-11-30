# Billy — High-Level Design

Billy splits a shared bill by item. You photograph the receipt, Billy reads it, you assign items to people, and everyone pays their share by UPI. Payments sync live between phones.

- [1. System context](#1-system-context)
- [2. Architecture](#2-architecture)
- [3. Main user journey](#3-main-user-journey)
- [4. Receipt reading pipeline](#4-receipt-reading-pipeline)
- [5. Data model](#5-data-model)
- [6. Bill lifecycle](#6-bill-lifecycle)
- [7. Security model](#7-security-model)
- [8. Deployment and releases](#8-deployment-and-releases)
- [9. Key design decisions](#9-key-design-decisions)

---

## 1. System context

Who and what Billy talks to.

```mermaid
flowchart LR
    U1([Bill creator]) --> APP
    U2([Friends on the bill]) --> APP
    U2 -. "taps shared link" .-> WEB

    APP["Billy mobile app<br/>Android / iOS"]
    WEB["Billy website<br/>Firebase Hosting"]
    API["Billy API<br/>Vercel serverless"]
    FB[("Firebase<br/>Auth + Firestore")]
    GEM["Google Gemini<br/>receipt understanding"]
    UPI["UPI apps<br/>GPay / PhonePe / Paytm"]
    EAS["Expo EAS Update<br/>over-the-air updates"]

    APP -- "sign-in, bills, payments" --> FB
    APP -- "receipt text + photo" --> API
    API -- "verified request + server key" --> GEM
    API -- "verify ID token" --> FB
    APP -- "upi://pay intent" --> UPI
    WEB -- "Open in Billy / App Links" --> APP
    EAS -- "JS bundle updates" --> APP
```

| Actor / system | Role |
|---|---|
| **Bill creator** | Scans the receipt, assigns items, shares the bill, collects money |
| **Friends** | Join the bill from a link, see their share, pay by UPI |
| **Firebase Auth** | Email and Google sign-in |
| **Cloud Firestore** | Bills, payments, profiles, groups. Real-time listeners keep phones in sync |
| **Billy API (Vercel)** | Proxies Gemini calls so the API key never ships inside the app |
| **Gemini** | Turns receipt text and the photo into structured items and charges |
| **UPI apps** | Do the actual money transfer. Billy never touches money |
| **Firebase Hosting** | Bill and group invite pages, Android App Links file, privacy policy |
| **EAS Update** | Ships JavaScript-only fixes without reinstalling the app |

---

## 2. Architecture

The app is layered: screens → stores → services → cloud adapters. Screens never import Firebase directly.

```mermaid
flowchart TB
    subgraph APP["Mobile app (Expo / React Native, TypeScript)"]
        direction TB
        subgraph UI["Screens (Expo Router)"]
            TABS["Tabs<br/>Home · Groups · Pay Bills · History · Profile"]
            FLOW["Bill flow<br/>Preview → Review items → Participants → Split"]
            BILL["Bill details<br/>group/[id]"]
            LINK["Link handlers<br/>bill/[id] · join/[id]"]
        end

        subgraph STORES["State stores (observable, AsyncStorage-backed)"]
            GS[groupStore]
            BS[billStore]
            AS[authStore]
            CGS[contactGroupStore]
        end

        subgraph SERVICES["Domain services (pure, unit-tested)"]
            EXT["billExtraction<br/>OCR → parse → match"]
            SET[calculateSettlement]
            REC[reconcileBill]
            UPIS["upi<br/>links + app chooser"]
            STATS["monthlyStats / viewerStatus"]
        end

        subgraph CLOUD["Cloud adapters"]
            SYNC["cloudSync<br/>on / off with session"]
            BSYNC[billSync]
            GSYNC[groupSync]
            PROF[profiles]
            DB["cloudDb<br/>thin Firestore interface"]
        end

        subgraph NATIVE["Native modules"]
            MLK["ML Kit<br/>on-device OCR"]
            SCAN["Document scanner"]
            UPIM["UpiIntent<br/>Android, returns result"]
        end
    end

    UI --> STORES
    UI --> SERVICES
    STORES <--> CLOUD
    SERVICES --> NATIVE
    CLOUD --> DB
    DB --> FS[(Firestore)]
    AS --> AUTH[Firebase Auth]
    EXT --> API[Billy API] --> GEM[Gemini]
```

**Why this shape**
- **Stores mirror the cloud.** Listeners write into `groupStore`, and screens re-render from the store. Firestore's offline cache queues writes, so the app works without internet.
- **`cloudDb` is a small interface.** Production wraps `@react-native-firebase/firestore`. Tests use an in-memory fake, so sync logic is tested without Firebase.
- **Pure domain services.** Settlement maths, receipt reconciliation and status rules have no UI or I/O, so they're covered by unit tests.

---

## 3. Main user journey

```mermaid
flowchart TD
    A([Open Billy]) --> B{Signed in?}
    B -- No --> L[Sign in<br/>email or Google] --> O[Onboarding<br/>name, UPI ID] --> H
    B -- Yes --> H[Home]

    H --> S[Scan / pick / import receipt]
    S --> P[Preview<br/>crop, rotate, AI auto-crop]
    P --> X[Read the bill<br/>OCR + Gemini]
    X --> R[Review items<br/>fix names, prices, charges]
    R --> PP[Add participants<br/>contacts, groups, Billy users]
    PP --> M{Split method}
    M -- Equal --> EQ[Equal split]
    M -- Item-wise --> IW[Assign items to people]
    M -- Custom --> CU[Custom amounts]
    EQ & IW & CU --> SV[Save bill<br/>settlements calculated]
    SV --> D[Bill details]

    D --> SH[Share link on WhatsApp]
    SH --> F([Friend taps link]) --> J[Join bill:<br/>pick which person you are]
    J --> D2[Friend sees their share]
    D2 --> PAY[Pay with UPI app]
    PAY --> MP[Payment marked paid]
    MP --> SYNC[Live update on every phone]
    SYNC --> Q{All paid?}
    Q -- Yes --> HIST[Bill moves to History]
    Q -- No --> D
```

---

## 4. Receipt reading pipeline

Reading is split into two stages so the screen can show progress ("Extracting bill…" → "Building bill details…").

```mermaid
flowchart LR
    IMG[Receipt photo] --> CHK{File OK?}
    CHK -- No --> ERR1[Ask to retake]
    CHK -- Yes --> CMP["Compress<br/>max 1200px, JPEG 0.8"]
    CMP --> OCR["ML Kit OCR<br/>on device, free, offline"]
    CMP --> B64[Photo as base64]
    OCR --> GEM
    B64 --> GEM["Gemini via Billy API<br/>text + photo, one call<br/>structured JSON output"]
    GEM -- "busy / quota" --> FB2[Backup model]
    GEM -- "offline / failed" --> OFF[Offline parser]
    GEM --> ISB{Is it a bill?}
    FB2 --> ISB
    OFF --> ISB
    ISB -- No --> ERR2[Not a bill message]
    ISB -- Yes --> MATCH["Match items to photo<br/>positions for highlighting"]
    MATCH --> RECON["Reconcile with printed total<br/>drop GST lines already included"]
    RECON --> STORE[billStore → Review screen]
```

`reconcileBill` treats the printed total as the source of truth. Many Indian receipts print a GST breakdown for tax-inclusive prices. Counting those lines as extra charges would tax the bill twice.

---

## 5. Data model

### Firestore

```mermaid
erDiagram
    USERS ||--o{ USER_GROUPS : owns
    USERS ||--o| EMAILS : "looked up by"
    BILLS ||--|{ PAYMENTS : has
    BILLS ||--o| INVITES : "shared via"
    SHARED_GROUPS ||--o| GROUP_INVITES : "shared via"
    USERS }o--o{ BILLS : "member of (memberUids)"

    USERS {
        string authUid PK
        string name
        string email
        string phone
        string upiId
        string photoUrl
    }
    EMAILS {
        string email PK
        string uid
    }
    BILLS {
        string billId PK
        string title
        string createdBy
        string status "active | settled | closed"
        number totalAmount
        string splitMethod
        map billSnapshot "items, charges"
        array participants
        map participantUids "participantId -> authUid"
        array memberUids "who can read"
        string inviteCode "secret in share link"
    }
    PAYMENTS {
        string id PK
        string fromId
        string toId
        number amount
        string status "pending | paid | cancelled"
        string paidAt
        string paymentMethod "upi | cash | other"
        string upiRef
        string markedBy
    }
    INVITES {
        string code PK
        string billId
        string title
        array participants "names + linked flag"
    }
    USER_GROUPS {
        string id PK
        string name
        array members
    }
    SHARED_GROUPS {
        string id PK
        string name
        array members
        string adminAuthUid
    }
    GROUP_INVITES {
        string code PK
        string groupId
    }
```

**Why payments are separate documents:** security rules can then say exactly who may change each one. Only the payer or payee can mark a payment paid, and only those fields can change.

**Identity mapping:** each participant on a bill has a local id. `participantUids` links a participant to a Firebase account once that person signs in and joins. People can be added before they have Billy at all.

---

## 6. Bill lifecycle

A bill's status is **derived from its payments**, never stored on its own:

```mermaid
stateDiagram-v2
    [*] --> Active: bill saved with pending payments
    [*] --> Settled: nobody owes anything (solo bill)
    Active --> Active: edit bill (only while nothing is paid)
    Active --> Active: one payment marked paid
    Active --> Settled: last pending payment marked paid
    Active --> Closed: creator closes the bill (pending payments cancelled)
    Active --> [*]: creator deletes
    Settled --> [*]: creator deletes
    Closed --> [*]: creator deletes
```

| Rule | Area |
|---|---|
| any payment `cancelled` → **closed**; all `paid` → **settled**; else **active** | status rules |
| Edit allowed only by the creator, only before the first payment | edit rules |
| A bill enters *your* History once none of *your* payments are pending | history rules |

---

## 7. Security model

```mermaid
flowchart LR
    subgraph Client
        APPX[Billy app]
    end
    subgraph Google
        AUTHX[Firebase Auth]
        RULES{{Firestore security rules}}
        FSX[(Firestore)]
    end
    subgraph Vercel
        APIX[/api/gemini/]
    end
    GEMX[Gemini]

    APPX -- "sign in" --> AUTHX
    AUTHX -- "ID token" --> APPX
    APPX -- "read / write with token" --> RULES --> FSX
    APPX -- "Bearer ID token" --> APIX
    APIX -- "verify token signature<br/>with Google public keys" --> APIX
    APIX -- "allow-listed model + server key" --> GEMX
```

- **No secrets in the app.** The Gemini key lives only on Vercel. The Firebase config in the app is public by design; the security rules protect the data.
- **Bills** are readable only by accounts in `memberUids`. Only the creator edits or deletes a bill.
- **Joining** requires the bill's secret invite code. You can add only yourself, and link yourself to exactly one unclaimed participant.
- **Payments** can be marked paid only by their payer or payee, and only the status fields can change.
- **Profiles** can be read one at a time by uid; listing them isn't allowed. The email lookup works only for your own verified email.
- The rules are covered by automated tests on the Firestore emulator.

---

## 8. Deployment and releases

```mermaid
flowchart LR
    DEV[Developer PC] -- "gradlew assembleRelease" --> APK["billy.apk<br/>arm64, R8-shrunk"]
    APK -- "shared directly" --> PH[Android phones]
    DEV -- "eas update --channel production" --> EASU[EAS Update]
    EASU -- "checked on app launch" --> PH
    DEV -- "vercel deploy" --> VER[Vercel: Billy API]
    DEV -- "firebase deploy" --> HOST[Firebase Hosting + Firestore rules]
    DEV -. "eas build -p ios (needs Apple account)" .-> IOS[iOS / TestFlight]
```

| Change type | How it reaches users |
|---|---|
| Screens, logic, text, images (JavaScript only) | `eas update`, over the air, no reinstall |
| Native code, new native libraries, permissions, icon | New APK, and `runtimeVersion` is raised so old installs don't get incompatible updates |
| Backend proxy | Vercel deploy, no app change |
| Security rules / web pages | `firebase deploy` |

---

## 9. Key design decisions

| Decision | Why |
|---|---|
| **OCR on the phone + Gemini for structure** | ML Kit is free and offline. Gemini reads the photo and text together in one call for better accuracy, and a backup model and offline parser cover failures |
| **Gemini behind a proxy** | Keeps the API key off devices. The proxy checks the Firebase token and allows only Billy's models |
| **Firestore with offline cache** | Real-time updates between phones on the free plan, and writes queue without internet |
| **Status derived, never stored separately** | Status can't drift out of sync with the payments it summarises |
| **UPI intent instead of a payment gateway** | No fees, no money handling. On Android the UPI app's result marks the payment automatically; otherwise Billy asks "Did it go through?" |
| **Accounts linked by invite code, never by phone number** | A phone number can't prove who someone is. Holding the shared link plus signing in can |
| **Pure services + fake `cloudDb`** | Over 340 unit tests run in seconds without devices or Firebase |
