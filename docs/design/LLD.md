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

<p align="center"><img src="../diagrams/lld-01-sign-in-and-cloud-sync-start.png" alt="sign in and cloud sync start" /></p>

When the user signs out, the listeners stop and cloud copies are removed from the phone. Bills that were never uploaded stay.

---

## 2. Scanning and reading a receipt

<p align="center"><img src="../diagrams/lld-02-scanning-and-reading-a-receipt.png" alt="scanning and reading a receipt" /></p>

---

## 3. Gemini proxy

<p align="center"><img src="../diagrams/lld-03-gemini-proxy.png" alt="gemini proxy" /></p>

The app gets back the raw response, so its own retry logic still sees `429` and `503`.

---

## 4. Splitting and saving a bill

<p align="center"><img src="../diagrams/lld-04-splitting-and-saving-a-bill.png" alt="splitting and saving a bill" /></p>

---

## 5. Sharing and joining a bill

<p align="center"><img src="../diagrams/lld-05-sharing-and-joining-a-bill.png" alt="sharing and joining a bill" /></p>

---

## 6. Paying by UPI (Android)

The local `UpiIntent` native module opens the UPI app **for a result**, so a successful payment is marked automatically.

<p align="center"><img src="../diagrams/lld-06-paying-by-upi-android.png" alt="paying by upi android" /></p>

---

## 7. Paying by UPI (iOS / fallback)

iOS has no chooser for `upi://` and returns no result, so Billy finds the installed apps itself and asks the payer afterwards.

<p align="center"><img src="../diagrams/lld-07-paying-by-upi-ios-fallback.png" alt="paying by upi ios fallback" /></p>

`LSApplicationQueriesSchemes` in `app.json` must list every scheme checked here (`upi`, `gpay`, `tez`, `phonepe`, `paytmmp`).

---

## 8. Live payment updates between phones

<p align="center"><img src="../diagrams/lld-08-live-payment-updates-between-phones.png" alt="live payment updates between phones" /></p>

If the friend is offline, Firestore queues the write and sends it on reconnect. Their own screen shows "paid" immediately.

---

## 9. Editing, closing and deleting a bill

<p align="center"><img src="../diagrams/lld-09-editing-closing-and-deleting-a-bill.png" alt="editing closing and deleting a bill" /></p>

---

## 10. Over-the-air updates

<p align="center"><img src="../diagrams/lld-10-over-the-air-updates.png" alt="over the air updates" /></p>

When a release changes native code, `runtimeVersion` is raised, so older APKs never receive a bundle they can't run.

