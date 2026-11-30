<div align="center">

<img src="assets/billy-process.gif" alt="Billy in pixels: snap the receipt, AI reads it, split by item, everyone pays, done" height="160" align="middle" />
&nbsp;&nbsp;&nbsp;&nbsp;
<img src="assets/billy-icon.png" alt="Billy" width="110" align="middle" />

# Billy · Showcase

**Scan a bill. Split by item. Pay your share.**

An AI-powered Android app that splits shared bills fairly, item by item, and settles up over UPI.

![React Native](https://img.shields.io/badge/React_Native-0.81-61DAFB?style=flat-square&logo=react&logoColor=white)
![Expo](https://img.shields.io/badge/Expo-54-000020?style=flat-square&logo=expo&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Gemini](https://img.shields.io/badge/AI-Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-Firestore-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![Tests](https://img.shields.io/badge/Tests-346_passing-2EA44F?style=flat-square&logo=jest&logoColor=white)

### [▶ Watch the demo](https://drive.google.com/file/d/1MclNf752VtuSVBNFuuoakmtrRAYKszv6/view?usp=sharing) · [📐 Design docs](docs/design/README.md)

</div>

> [!IMPORTANT]
> **This is a showcase repository, not Billy's source code.**
> It contains the project overview, demo and design documents only. The actual app's code lives in a separate **private** repository.
> Want a code walkthrough? [Get in touch](#-contact).

## How it works

📸 **Snap** the receipt → 🤖 **AI reads** every item, tax and charge → ✏️ **Review** → ⚖️ **Split** equally, by item or custom → 🔗 **Share** one WhatsApp link → 💸 **Pay** by UPI in one tap → ⚡ everyone's phone **updates live**

<sub>Click a section to expand it.</sub>

<details>
<summary><b>🍃 Why Billy?</b></summary>
<br>

Splitting equally is rarely fair: one person has a starter and a drink, another three courses. Doing it by hand means reading the receipt line by line, spreading tax and service charge, then chasing everyone for money. Billy does the reading and the maths for you.

</details>

<details>
<summary><b>✨ Features</b></summary>
<br>

- **Receipt capture:** camera, gallery, document scanner, PDF import, crop and AI auto-crop
- **AI reading:** on-device OCR + Gemini (text and photo in one call), backup model, offline parser
- **GST-aware:** checks charges against the printed total so tax-inclusive bills aren't taxed twice
- **Fair splits:** equal, item-wise or custom; shared items, proportional tax, exact rounding
- **UPI payments:** opens GPay / PhonePe / Paytm with the amount filled; auto-confirmed on Android
- **Live sync:** payments update on every phone in real time, and it works offline
- **Bill links:** friends join from WhatsApp and see only their own share
- **Groups & history:** shared groups, balances, monthly spent vs received
- **Secure:** strict Firestore rules, AI calls behind a token-checked proxy, no keys in the app

</details>

<details>
<summary><b>🏗️ Architecture</b></summary>
<br>

<p align="center"><img src="docs/diagrams/hld-01-system-context.png" alt="System context" /></p>

**Receipt pipeline**

<p align="center"><img src="docs/diagrams/readme-receipt-pipeline.png" alt="Receipt pipeline" /></p>

More diagrams: [High-Level Design](docs/design/HLD.md) · [Low-Level Design (10 sequence diagrams)](docs/design/LLD.md)

</details>

<details>
<summary><b>🧠 Key engineering decisions</b></summary>
<br>

| Decision | Why |
|---|---|
| On-device OCR + Gemini | Free, offline-capable reading; the AI sees the text and the photo for accuracy |
| AI behind a token-checked proxy | No API keys ship inside the app |
| Firestore + offline cache | Real-time sync between phones on the free plan |
| Status derived from payments | Status can never drift out of sync |
| UPI intents, not a gateway | Zero fees, and Billy never touches money |
| Join by invite code, not phone number | The link plus sign-in proves who you are |

</details>

<details>
<summary><b>🧰 Tech stack</b></summary>
<br>

- **App:** React Native · Expo · Expo Router · TypeScript · Kotlin (UPI native module)
- **AI:** Google Gemini · ML Kit text recognition · document scanner
- **Backend:** Vercel serverless · Firebase Auth · Cloud Firestore · Firebase Hosting
- **Quality & release:** Jest (346 tests) · Firestore emulator tests · R8 · EAS over-the-air updates

</details>

<details>
<summary><b>👩‍💻 My contributions</b></summary>
<br>

Solo project, end to end: the idea, UX and branding, every screen, the AI pipeline, the backend proxy, the Firestore data model and security rules, the Kotlin native module, 346 tests, and release builds.

</details>

<details>
<summary><b>🗺️ Roadmap</b></summary>
<br>

- **Done:** AI reading with fallbacks · item-wise splits · live sync · bill links · auto UPI confirmation · secure AI proxy · OTA updates
- **Next:** push notifications · Play Store · iOS (TestFlight) · e-bill import from email

</details>

## 📬 Contact

**Bineta Saju** · [LinkedIn](https://www.linkedin.com/in/bineta-saju/) · [GitHub](https://github.com/binetasaju) · [Website](https://billy-ed9eb.web.app) · [☕ Buy me a coffee](https://buymeacoffee.com/bineta)

<div align="center"><sub>© 2026 Bineta Saju. All rights reserved. The Billy name, design and demo video may not be reused without permission.</sub></div>
