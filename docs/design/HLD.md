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

<p align="center"><img src="../diagrams/hld-01-system-context.png" alt="system context" /></p>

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

<p align="center"><img src="../diagrams/hld-02-architecture.png" alt="architecture" /></p>

**Why this shape**
- **Stores mirror the cloud.** Listeners write into `groupStore`, and screens re-render from the store. Firestore's offline cache queues writes, so the app works without internet.
- **`cloudDb` is a small interface.** Production wraps `@react-native-firebase/firestore`. Tests use an in-memory fake, so sync logic is tested without Firebase.
- **Pure domain services.** Settlement maths, receipt reconciliation and status rules have no UI or I/O, so they're covered by unit tests.

---

## 3. Main user journey

<p align="center"><img src="../diagrams/hld-03-main-user-journey.png" alt="main user journey" /></p>

---

## 4. Receipt reading pipeline

Reading is split into two stages so the screen can show progress ("Extracting bill…" → "Building bill details…").

<p align="center"><img src="../diagrams/hld-04-receipt-reading-pipeline.png" alt="receipt reading pipeline" /></p>

`reconcileBill` treats the printed total as the source of truth. Many Indian receipts print a GST breakdown for tax-inclusive prices. Counting those lines as extra charges would tax the bill twice.

---

## 5. Data model

### Firestore

<p align="center"><img src="../diagrams/hld-05-data-model.png" alt="data model" /></p>

**Why payments are separate documents:** security rules can then say exactly who may change each one. Only the payer or payee can mark a payment paid, and only those fields can change.

**Identity mapping:** each participant on a bill has a local id. `participantUids` links a participant to a Firebase account once that person signs in and joins. People can be added before they have Billy at all.

---

## 6. Bill lifecycle

A bill's status is **derived from its payments**, never stored on its own:

<p align="center"><img src="../diagrams/hld-06-bill-lifecycle.png" alt="bill lifecycle" /></p>

| Rule | Area |
|---|---|
| any payment `cancelled` → **closed**; all `paid` → **settled**; else **active** | status rules |
| Edit allowed only by the creator, only before the first payment | edit rules |
| A bill enters *your* History once none of *your* payments are pending | history rules |

---

## 7. Security model

<p align="center"><img src="../diagrams/hld-07-security-model.png" alt="security model" /></p>

- **No secrets in the app.** The Gemini key lives only on Vercel. The Firebase config in the app is public by design; the security rules protect the data.
- **Bills** are readable only by accounts in `memberUids`. Only the creator edits or deletes a bill.
- **Joining** requires the bill's secret invite code. You can add only yourself, and link yourself to exactly one unclaimed participant.
- **Payments** can be marked paid only by their payer or payee, and only the status fields can change.
- **Profiles** can be read one at a time by uid; listing them isn't allowed. The email lookup works only for your own verified email.
- The rules are covered by automated tests on the Firestore emulator.

---

## 8. Deployment and releases

<p align="center"><img src="../diagrams/hld-08-deployment-and-releases.png" alt="deployment and releases" /></p>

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
