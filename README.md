# KavachPay — On-Device AI Shield Against UPI QR & Fake-Payment Scams

> **iQOO Builders Cup – India Edition 2026** | **Track:** FinTech and Commerce | **Team:** `Building_Champion_Teams` (SaiRam Reddy)

[![Track](https://img.shields.io/badge/Track-FinTech%20%26%20Commerce-FFB800?style=for-the-badge)](https://iqoobuilderscup.reskilll.com/)
[![Platform](https://img.shields.io/badge/Platform-Android%20%7C%20iQOO%2016-00E676?style=for-the-badge)](#why-mobile--iqoo-16-are-central)
[![AI Mode](https://img.shields.io/badge/AI-100%25%20On--Device%20%26%20Offline-2979FF?style=for-the-badge)](#three-layer-on-device-architecture)

📄 **[View Pitch Deck (PDF — Viewable Directly on GitHub)](./pitch-deck/KavachPay_Pitch_Deck.pdf)**
🌐 **[Interactive Web Pitch Deck](./docs/index.html)**

---

## 1. The Problem Statement

India processes **15+ billion UPI transactions every month**, making digital payments the lifeline of street vendors, kirana shops, auto drivers, and everyday families. Yet this rapid adoption has triggered an explosion of fast, low-tech, high-impact frauds that happen in **under 5 seconds at the shop counter**:

1. **Fake "Payment Successful" Spoof Apps & Edited Screenshots:** Fraudsters use clone apps (e.g., spoofed GPay/PhonePe screens) to flash a realistic green tick with custom amount and merchant name during rush hour, then walk off with goods before the merchant checks their bank statement.
2. **Tampered & Pasted QR Stickers:** Scammers paste their own personal QR stickers over shopkeeper standees or use lookalike merchant names (`Sharma_Kirana_Pay@ybl`) to divert payments silently.
3. **Disguised UPI Collect & Phishing Links:** First-time and elderly UPI users are tricked into scanning or tapping payment links that actually *debit* money instead of crediting it.

### Why Existing Solutions Fall Short
* **Paid Soundboxes (~₹125/month):** Too expensive or inconvenient for millions of micro-vendors, hawkers, and individual sellers.
* **Cloud-Only Fraud Checks:** Fail or lag on weak cellular connections inside crowded markets and add unacceptable 3–8 second delays.
* **Privacy Risks:** Merchants and consumers cannot safely upload sensitive bank SMS messages, UPI notifications, or transaction histories to third-party cloud servers.

---

## 2. Our Solution: KavachPay

**KavachPay** is a **privacy-first, 100% on-device Android AI bodyguard** that protects merchants and everyday UPI users in **under 1.5 seconds — even completely offline**.

Instead of relying on a single fragile signal, KavachPay fuses **three independent phone-native verification layers** into one instant **Green (Verified) / Yellow (Caution) / Red (Scam Alert)** verdict delivered visually, via **regional voice (Hindi, Telugu, Tamil, English)**, and via **distinct haptic vibrations**.

---

## 3. Three-Layer On-Device Architecture

```mermaid
flowchart LR
    A["Phone Camera<br/>(CameraX Live Feed)"] --> B["Layer 1: QR & UPI<br/>Intent Inspector"]
    A --> C["Layer 2: Fake-Receipt<br/>Forensic Scanner"]
    D["Incoming Bank SMS /<br/>UPI Notifications"] --> E["Layer 3: Zero-Cloud<br/>Credit Cross-Check"]

    B --> F["On-Device AI Risk<br/>Fusion Engine<br/>(TFLite + Local LLM)"]
    C --> F
    E --> F
    G["Encrypted Local<br/>UTR & VPA Ledger<br/>(Room / SQLite)"] <--> F

    F --> H["Instant Verdict (<1.5s)<br/>Green / Yellow / Red UI"]
    F --> I["Offline Regional Voice<br/>(Telugu / Hindi / Tamil / EN)"]
    F --> J["Haptic Scam Alert<br/>(Vibration Pattern)"]
```

### Layer 1: Camera QR & UPI Intent Deep-Inspector
* Intercepts and decodes `upi://pay?...` QR payloads **locally before opening any payment app**.
* Detects **Personal vs. Merchant (`mc` code) mismatch**, hidden pre-filled amount/collect traps, suspicious lookalike VPA handles (Levenshtein/homoglyph scoring), and visually checks physical QR standees for pasted/overlaid sticker edges.

### Layer 2: Fake-Screenshot & Spoof-App Forensic Scanner
* Merchant points the camera at a buyer's "Payment Successful" screen.
* **On-device OCR (ML Kit)** extracts Amount, Payee Name, Timestamp, and 12-digit **UTR / Transaction Reference**.
* Local forensic engine checks:
  * **Timestamp drift** (reused older screenshot shown again),
  * **Duplicate UTR detection** against encrypted local Room/SQLite history,
  * **Lightweight on-device vision classifier (TFLite)** flagging inconsistent UI fonts, mismatched green-tick templates, and known spoof-app layouts.

### Layer 3: Zero-Cloud Credit Cross-Check + Regional Voice Alert
* Android `NotificationListenerService` + local regex/NLP parser checks incoming bank/UPI credit alerts **strictly inside device memory** (zero bytes leave the phone).
* Instantly cross-matches the scanned screen's Amount + UTR against verified bank credits.
* Speaks the verdict aloud via **offline Android TTS** in **Telugu, Hindi, Tamil, or English** (e.g., *"₹500 verified in bank"* or *"Warning: Payment not received, possible fake screenshot"*) plus a strong double-pulse haptic warning — replacing ₹125/month soundboxes with the phone already in the merchant's pocket.

---

## 4. Why Mobile & iQOO 16 Are Central

KavachPay is **impossible to build as a web app** — the smartphone hardware is the entire security engine:

| iQOO 16 Capability | Role in KavachPay |
| :--- | :--- |
| **High-Speed Camera + CameraX** | Real-time QR sticker inspection & instant buyer-screen forensic capture in low/harsh market lighting |
| **On-Device NPU / CPU (TFLite + Compact Local LLM)** | Sub-1.5s offline OCR, spoof-screen classification, and plain-language scam explanation with zero cloud latency |
| **Android NotificationListener & Local Storage** | Zero-cloud bank credit verification & encrypted local UTR deduplication ledger |
| **Microphone / Offline TTS Speaker** | Hands-free vernacular voice confirmation & scam alerts in noisy markets |
| **Haptic Motor** | Discreet pocket/hand vibration warning when a fake receipt is detected |
| **Thermal & Battery Efficiency** | Event-driven inference (no continuous cloud polling) — built for clean **HackTracker** performance profiling |

---

## 5. Alignment With Judging Criteria

* **Innovation (25%):** First phone-native UPI guard combining **visual spoof-screen forensics + QR intent inspection + zero-cloud bank credit cross-matching** into a single sub-1.5s on-device trust score.
* **Mobile Relevance (25%):** Deeply uses Android camera, local notifications, on-device AI models, haptics, and regional TTS — offline and privacy-preserving by design.
* **Feasibility (25%):** Requires **zero third-party bank API approvals** and **zero external hardware**. Every core component runs on standard Android APIs and lightweight on-device ML models.
* **Real-World Impact (25%):** Directly protects **60M+ Indian MSMEs/micro-merchants** and **350M+ UPI users**, saving small shopkeepers ₹1,500/year in soundbox fees while preventing devastating daily losses.

---

## 6. Tech Stack & Execution Plan

### Tech Stack
* **Mobile App:** Android (Kotlin + Jetpack Compose) with CameraX
* **On-Device Vision & OCR:** Google ML Kit Text Recognition & Barcode Scanning + TFLite Spoof-UI Classifier
* **On-Device Reasoning:** MediaPipe LLM Inference / ONNX Runtime (compact local model for structured risk explanation)
* **Local Verification & Persistence:** Android `NotificationListenerService`, Room (Encrypted SQLite) for UTR & trusted-VPA cache
* **Voice & Alerts:** Android Offline Text-to-Speech (Hindi, Telugu, Tamil, English) + VibrationEffect API

### Round 2 (4-Day Online Prototype — Dec 16–20, 2026)
* **Day 1:** Android Jetpack Compose shell, CameraX QR/intent parser, and UPI risk rules engine.
* **Day 2:** Fake-screenshot OCR extractor (Amount/UTR/Timestamp) + Room duplicate-UTR ledger + spoof-UI heuristics/TFLite model.
* **Day 3:** `NotificationListenerService` credit cross-matcher + offline multi-language voice alerts + haptic feedback.
* **Day 4:** End-to-end testing with realistic synthetic scam datasets, performance profiling, and 3-minute demo video.

### Grand Finale (30-Hour Build on iQOO 16 — Dec 26–27, 2026)
* Benchmark & optimize TFLite/NPU inference latency (<500ms) and battery/thermal footprint for HackTracker on iQOO 16.
* Add live camera QR sticker-tampering overlay detection + merchant "Quick Counter Mode" + live stage demo with real vs. spoofed UPI screens.

---

## 7. Business Viability & Go-To-Market

| Tier | Target User | Pricing | Value Delivered |
| :--- | :--- | :--- | :--- |
| **KavachPay Free** | Consumers, students, street vendors | **₹0 / forever** | QR scam guard, fake-screenshot check, offline voice alert |
| **KavachPay Shop Pro** | Multi-staff kirana & retail counters | **₹49 / month** | Multi-staff instant credit relay, daily shift audit & fraud log (60% cheaper than ₹125/mo soundboxes) |
| **B2B / OEM SDK** | UPI apps, banks, smartphone OEMs (**iQOO / vivo**) | **Per-device / API license** | Embeddable system-level **"Smart Pay Guard"** built directly into Android camera & OS |

---

## 8. Team

* **Team Name:** `Building_Champion_Teams`
* **Team Lead:** SaiRam Reddy ([github.com/sairam0512](https://github.com/sairam0512))
* **Track:** FinTech and Commerce — iQOO Builders Cup – India Edition 2026
