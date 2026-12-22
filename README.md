<div align="center">

# 🛡️ PhishGuard (v2.2.0)

### A Multi-Format Phishing & Quishing Detection System

*Explainable · Zero-Execution · Zero-Download Gmail OAuth Scanning*

![Platform](https://img.shields.io/badge/Platform-Android%20APK%20%7C%20iOS%20%7C%20Web-183B32?style=for-the-badge)
![Backend](https://img.shields.io/badge/Backend-FastAPI%20%7C%20Python%203.10-2E6B5B?style=for-the-badge)
![Frontend](https://img.shields.io/badge/Frontend-React%20Native%20%7C%20Expo-183B32?style=for-the-badge)
![Tests](https://img.shields.io/badge/Tests-102%2F102%20Unit%20%7C%2022%2F22%20E2E-10B981?style=for-the-badge)

> **Note:** This repository is a **public project showcase** containing documentation, architecture overview, real app screenshots, poster, presentation, and project report. The source code is intentionally kept in a **private repository**.

</div>

---

## 📌 Project Poster

<p align="center">
  <img src="assets/poster.png" alt="PhishGuard v2.2.0 Capstone Project Poster" width="85%" />
</p>

---

## 🎯 Overview

Phishing has evolved beyond spoofed emails into coordinated multi-vector attacks across **URLs, SMS/chat messages (Smishing), QR codes (Quishing), and weaponized documents (PDF, HTML, DOCX, XLSX, EML)**. Single-purpose scanners typically inspect only one format and return opaque binary labels (`Safe` / `Malicious`).

**PhishGuard** unifies **8 specialized detection workflows** inside one calm, high-contrast mobile app powered by a modular **FastAPI** backend. Every scan returns a transparent four-state verdict (`PHISHING`, `REVIEW`, `LOW_RISK`, or `UNKNOWN`), a weighted `0–100` evidence risk score, plain-English indicators, actionable recommendations, and honest limitation disclosures — while **never executing uploaded files or automatically opening decoded links**.

---

## 🔍 Supported Attack Vectors & Detection Pipelines

| Vector | Analysis Pipeline |
|---|---|
| **URL / Links** | Browser-accurate canonicalization, obfuscated IP decoding, Unicode homoglyph & brand-spoof detection, high-abuse TLDs (`.ws`, `.tk`, `.xyz`, etc.), DNS/RDAP age, IP-pinned `HEAD` redirects & threat-intel blocklists |
| **SMS / Smishing** | Calibrated **TF-IDF + Logistic Regression** classifier corroborated by 10 social-engineering scam cue detectors (OTP, KYC, utility, parcel, APK) + embedded URL screening |
| **QR / Quishing** | Live camera (`expo-camera`) & gallery image decoding (**OpenCV `QRCodeDetector`** multi-pass + multi-QR). Routes URLs to the URL engine and explicitly flags **UPI collect scams**, Wi-Fi, crypto & custom schemes |
| **PDF Documents** | Static `pypdf` / `PyMuPDF` object-graph audit (`/Launch`, `/JS`, `/OpenAction`, `/EmbeddedFile`, `/XFA`), display-text vs. URI mismatch + advisory **LightGBM** model |
| **HTML Files** | Non-executing `BeautifulSoup` DOM audit for off-site password forms, brand spoofing, hidden iframes, redirects, HTML smuggling + advisory **Random Forest** model |
| **DOCX / DOCM** | Zip-bomb guard, remote `attachedTemplate` injection, `oletools` VBA macro/AutoExec/DDE detection, hyperlink mismatch + advisory **Random Forest** model |
| **XLSX / XLSM** | Detects `veryHidden` sheets, command/DDE formulas (`=CMD\|`, `=EXEC`), external workbook links, macros + advisory **Extra Trees** model |
| **Email & Gmail** | Direct read-only **Google OAuth 2.0 (PKCE)** Gmail scanning + `Paste / Attach` combined scanning + Android OS Share-In — inspecting emails & attachments **in server memory with zero phone downloads** |

---

## 📱 Live Android Application Showcase

<p align="center">
  <img src="assets/01_home_dashboard.jpg" alt="Home Dashboard" width="19%" />
  <img src="assets/02_url_result.jpg" alt="Analysis Result" width="19%" />
  <img src="assets/03_gmail_oauth.jpg" alt="Direct Gmail OAuth" width="19%" />
  <img src="assets/04_paste_attach.png" alt="Paste and Attach" width="19%" />
  <img src="assets/07_statistics.jpg" alt="Live Statistics" width="19%" />
</p>

<p align="center">
  <img src="assets/05_sms_scanner.jpg" alt="SMS Scanner" width="22%" />
  <img src="assets/06_qr_scanner.jpg" alt="QR Scanner" width="22%" />
  <img src="assets/08_history.jpg" alt="Activity History" width="22%" />
  <img src="assets/09_insights.jpg" alt="Security Insights" width="22%" />
</p>

---

## 🤖 Machine Learning Models (Holdout Metrics)

| Module | Algorithm | Holdout Accuracy | Recall | ROC-AUC | Runtime Role |
|---|---|---:|---:|---:|---|
| **SMS** | Calibrated `LogisticRegression` (Word + Char TF-IDF) | **97.00%** | **90.60%** | Threshold `0.3989` | Corroborated with scam cues / URLs |
| **PDF** | `LGBMClassifier` (400 trees, 10 features) | **99.61%** | **99.26%** | **0.9997** | Advisory (`REVIEW`) |
| **Excel** | `ExtraTreesClassifier` (400 trees, 10 features) | **100.00%** | **100.00%** | **1.0000** | Advisory (`REVIEW`) |
| **Word** | `RandomForestClassifier` (300 trees, 10 features) | **100.00%** | **100.00%** | **1.0000** | Advisory (`REVIEW`) |
| **HTML** | `RandomForestClassifier` (300 trees, 13 features) | **93.75%** | **92.85%** | **0.9818** | Advisory (`REVIEW`) |

> **Why Hybrid?** Document ML models are intentionally kept **advisory** alongside deterministic static evidence so they cannot falsely clear a real exploit or blindly condemn a clean document.

---

## ✅ Verification Summary

- **102 / 102** automated backend unit & integration tests passed
- **22 / 22** live end-to-end HTTP verification checks passed
- **0** TypeScript compiler errors (`tsc --noEmit`)
- **17 / 17** Expo Web routes bundled cleanly
- **Verified live** on physical Android device via standalone EAS Preview APK

---

## 🛠️ Tech Stack

- **Mobile / Web:** React Native `0.86.3` · Expo SDK `57` · TypeScript `6` · Expo Router · `expo-camera` · `expo-document-picker` · `expo-sqlite` · `expo-share-intent`
- **Backend & Security:** Python `3.10` · FastAPI · Uvicorn · Pydantic v2 · SQLite · `dnspython` · `tldextract` · OpenCV · `pypdf` · PyMuPDF · BeautifulSoup4 · `openpyxl` · `oletools` · Google OAuth 2.0 (PKCE)
- **Machine Learning:** `scikit-learn` · LightGBM · Pandas · NumPy · `joblib`

---

## 📄 Project Documents

- 📘 **[Capstone Project Report (PDF, 66 pages)](PhishGuard_Report.pdf)**
- 🖼️ **[Project Poster (PDF)](PhishGuard_Poster.pdf)**
- 📽️ **[Presentation Deck (PPTX, 24 slides)](PhishGuard_Presentation.pptx)**

---

## 👥 Team — MCA Capstone Project (Group 22)

**Thapar Institute of Engineering and Technology, Patiala (CSED)** · *December 2026*

- **Deepkiran Kaur** (`2025010028`)
- **Harsheen Kaur** (`2025010041`)
- **Randeep Kaur** (`2025010081`)
- **Rashmeet Kaur** (`2025010082`)

**Faculty Mentor:** Dr. Gurpal Singh Chhabra, Assistant Professor, CSED
