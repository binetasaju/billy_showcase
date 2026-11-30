<div align="center">

<img src="assets/billy-icon.png" alt="Billy" width="110" />

# Billy

### Every Bill Matters.

**Scan a bill. Split by item. Pay your share.**

An AI-powered app for splitting shared bills fairly, item by item, and settling up over UPI.

[Demo](#-demo) · [Screenshots](#-screenshots) · [Features](#-features) · [Architecture](#%EF%B8%8F-architecture) · [Design Docs](docs/design/README.md) · [Try it](#-try-billy)

<br />

![React Native](https://img.shields.io/badge/React_Native-0.81-61DAFB?style=flat-square&logo=react&logoColor=white)
![Expo](https://img.shields.io/badge/Expo-54-000020?style=flat-square&logo=expo&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Google Gemini](https://img.shields.io/badge/AI-Google_Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-Auth_%7C_Firestore-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![Vercel](https://img.shields.io/badge/Backend-Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![Tests](https://img.shields.io/badge/Tests-346_passing-2EA44F?style=flat-square&logo=jest&logoColor=white)

</div>

> **About this repository:** this is Billy's public project page. The source code is private.
> If you're a recruiter or collaborator and would like a code walkthrough, [get in touch](#-contact).

---

## 🎬 Demo

**[▶ Watch the Billy demo video](https://drive.google.com/file/d/1MclNf752VtuSVBNFuuoakmtrRAYKszv6/view?usp=sharing)**

---

## 🍃 The problem

Splitting a bill equally is rarely fair. At a restaurant, one person orders a starter and a drink while another orders three courses. With groceries, flatmates buy different things, and a shared ₹2,000 receipt hides who owes what.

Working it out by hand means reading the receipt line by line, adding up each person's items, spreading tax and service charge fairly, then chasing everyone for money. Most people give up and split equally.

## 💡 The solution

1. **Capture:** photograph the receipt, or import a PDF or image.
2. **Extract:** Billy reads every item, price, tax and charge, on the phone and with AI.
3. **Review:** fix anything it got wrong. The receipt stays next to the list.
4. **Split:** equally, item by item, or with custom amounts. Shared items divide automatically.
5. **Share:** send one link on WhatsApp. Friends join and see only their own share.
6. **Settle:** everyone pays by UPI in one tap, and payments update live on every phone.

---

## 📱 Screenshots

| Home | Scan & review | Split by item |
|:---:|:---:|:---:|
| <img src="screenshots/home.png" width="240" /> | <img src="screenshots/review.png" width="240" /> | <img src="screenshots/split.png" width="240" /> |

| Bill & payments | Pay bills | History |
|:---:|:---:|:---:|
| <img src="screenshots/bill.png" width="240" /> | <img src="screenshots/pay.png" width="240" /> | <img src="screenshots/history.png" width="240" /> |

---

## ✨ Features

### 📸 Receipt capture
- Camera, gallery or **document scanner**, which finds the edges and flattens the receipt
- Crop, rotate, zoom, and **AI auto-crop**
- Import bills from PDFs and images

### 🤖 AI receipt reading
- **On-device OCR** (ML Kit): free, fast, works offline
- **Google Gemini** reads the text and the photo together in one call and returns structured JSON
- **Backup model** when Gemini is busy, and an **offline parser** when there's no internet
- **GST-aware reconciliation:** checks charges against the printed total so tax-inclusive bills aren't taxed twice
- Detects photos that aren't bills, and flags uncertain items for review

### ⚖️ Fair splitting
- **Equal**, **item-wise** and **custom** splits
- Shared items divide among the people who had them
- Tax and service charge spread **in proportion** to what each person ordered
- Rounding is corrected so shares always add up to the exact total

### 👥 People & groups
- Add friends from contacts, by their Billy account, or from a saved group
- **Shared groups** with invite links (flatmates, trips, office lunches)
- Group balances with a suggested settle-up

### 💸 UPI payments
- **One tap opens GPay / PhonePe / Paytm** with the amount filled in
- On Android, **payments are confirmed automatically** from the UPI app's reply
- On iPhone, Billy finds the installed UPI apps and confirms when you return
- Mark cash payments, and mark money received

### ☁️ Real-time sync
- Bills and payments sync through **Cloud Firestore**, with **live updates** between phones
- Works **offline**: changes queue and send when you reconnect
- **Shareable bill links:** friends tap a WhatsApp link, pick which person on the bill they are, and join

### 🔐 Accounts & privacy
- Email (with verification) and **Google sign-in**
- You only see payments that involve you
- Strict security rules: only members see a bill, only the creator edits it, only the payer or payee marks a payment paid
- Account deletion removes your data

### 📊 History & insights
- Monthly **spent vs received**
- Settled and closed bills by month
- Home card: what you'll get and what you owe, at a glance

---

## 🏗️ Architecture

```mermaid
flowchart LR
    U1([Bill creator]) --> APP
    U2([Friends on the bill]) --> APP
    U2 -. "taps shared link" .-> WEB

    APP["Billy mobile app<br/>Android / iOS"]
    WEB["Billy website<br/>Firebase Hosting"]
    API["Billy API<br/>Vercel serverless"]
    FB[("Firebase<br/>Auth + Firestore")]
    GEM["Google Gemini"]
    UPI["UPI apps<br/>GPay / PhonePe / Paytm"]
    EAS["Expo EAS Update"]

    APP -- "sign-in, bills, live payments" --> FB
    APP -- "receipt text + photo" --> API
    API -- "token-verified request" --> GEM
    APP -- "upi://pay" --> UPI
    WEB -- "Open in Billy" --> APP
    EAS -- "over-the-air updates" --> APP
```

```mermaid
flowchart LR
    IMG[Receipt photo] --> OCR["On-device OCR<br/>ML Kit"]
    IMG --> GEM
    OCR --> GEM["Gemini<br/>text + photo → JSON"]
    GEM -- "busy" --> BK[Backup model]
    GEM -- "offline" --> OFF[Offline parser]
    GEM & BK & OFF --> REC["Reconcile with<br/>printed total"]
    REC --> REV[User review] --> SPLIT[Settlement engine]
```

**📐 Full design documents:** [High-Level Design](docs/design/HLD.md) (architecture, data model, security, lifecycle) · [Low-Level Design](docs/design/LLD.md) (10 sequence diagrams)

### Key engineering decisions

| Decision | Why |
|---|---|
| OCR on the phone + Gemini for structure | Free, offline-capable text reading. The AI sees the text and the photo together for accuracy |
| AI behind a token-checked proxy | No API keys ship inside the app |
| Firestore with offline cache | Real-time sync between phones, on the free plan, even with patchy internet |
| Bill status derived from payments | Status can never drift out of sync with the payments it summarises |
| UPI intents, not a payment gateway | Zero fees, and Billy never touches money |
| Accounts linked by invite code, not phone number | Holding the link plus signing in proves who you are |
| Pure, unit-tested domain logic | 346 automated tests run in seconds |

---

## 🧰 Tech stack

| Area | Technologies |
|---|---|
| Mobile | React Native 0.81, Expo SDK 54, Expo Router, TypeScript |
| AI & OCR | Google Gemini (structured output), Google ML Kit text recognition, document scanner |
| Backend | Vercel serverless functions (TypeScript) |
| Data & auth | Firebase Authentication, Cloud Firestore (security rules + offline cache) |
| Payments | UPI deep links, custom Android native module (Kotlin) for payment results |
| Web | Firebase Hosting (bill links, Android App Links) |
| Releases | Android release builds (R8-shrunk), Expo EAS Update for over-the-air updates |
| Quality | Jest (346 tests), Firestore emulator tests for security rules |
| Analytics | Firebase Analytics |

---

## 👩‍💻 My contributions

Billy is a solo project. I did:

- **Product & design:** the idea, UX flows, branding and UI
- **Mobile app:** every screen, state management, and offline-first sync
- **AI pipeline:** OCR + Gemini receipt reading, model fallback, GST reconciliation and item matching
- **Backend:** the Vercel API proxy with Firebase token verification
- **Cloud & security:** the Firestore data model, security rules and their emulator tests
- **Native code:** a Kotlin module for UPI payment results
- **Testing & release:** 346 automated tests, release builds and over-the-air updates

---

## 📲 Try Billy

**Android:** download `billy.apk` from the [**Releases**](../../releases) page and install it. You may need to allow installs from your browser or file manager.

iOS: the app is built for iPhone too, but not yet distributed (it needs an Apple Developer account).

---

## 🗺️ Roadmap

- [x] AI receipt reading with backup model and offline fallback
- [x] Item-wise, equal and custom splits
- [x] Cloud sync with live payments
- [x] Shareable bill and group links
- [x] Automatic UPI payment confirmation (Android)
- [x] Secure AI proxy
- [x] Over-the-air updates
- [ ] Push notifications for payments and reminders
- [ ] Play Store release
- [ ] iOS release (TestFlight)
- [ ] Import e-bills from email

---

## 📬 Contact

**Bineta Saju** · [LinkedIn](https://www.linkedin.com/in/bineta-saju/) · [GitHub](https://github.com/binetasaju) · [☕ Buy me a coffee](https://buymeacoffee.com/bineta) · [Website](https://billy-ed9eb.web.app)

---

<div align="center">

**Made to make splitting bills a little less awkward. 💚**

*Every bill matters. Every share should be fair.*

<sub>© 2026 Bineta Saju. All rights reserved. The Billy name, design and screenshots may not be reused without permission.</sub>

</div>
