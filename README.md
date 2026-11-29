# MSNS LMS — Native Android ERP App (`LMS-android`)

[![CI](https://github.com/H410M-H/LMS-android/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/H410M-H/LMS-android/actions/workflows/ci.yml) [![Release](https://img.shields.io/github/v/release/H410M-H/LMS-android?include_prereleases&style=flat-square)](https://github.com/H410M-H/LMS-android/releases) [![Discussions](https://img.shields.io/github/discussions/H410M-H/LMS-android?style=flat-square)](https://github.com/H410M-H/LMS-android/discussions)
[![Android SDK](https://img.shields.io/badge/Android-SDK%2035%2F36-3DDC84?style=flat-square&logo=android&logoColor=white)](android/)
[![Capacitor](https://img.shields.io/badge/Capacitor-8-119EFF?style=flat-square&logo=capacitor&logoColor=white)](capacitor.config.ts)

Native Android mobile application (`com.msns.lms`) for the **M. S. Naz High School ERP & LMS** ([lms.msns.edu.pk](https://lms.msns.edu.pk)). Built with **Capacitor 8**, encrypted offline SQLite storage, biometric authentication, MLKit barcode scanning, and push notifications.

## 📸 Mobile App Preview

| Mobile Portal View | App Icon |
| :---: | :---: |
| <img src="docs/screenshots/lms-mobile-signin.png" width="320" alt="MSNS LMS Mobile Portal" /> | <img src="public/app-icon.png" width="140" alt="MSNS LMS Icon" /> |

## ✨ Native Capabilities

- **Encrypted Offline Cache**: `@capacitor-community/sqlite` with Android hardware-backed encryption and biometric prompt unlock (`MSNS Secure Cache Unlock`).
- **Barcode & QR Scanning**: `@capacitor-mlkit/barcode-scanning` + `@capacitor/camera` for scanning student ID cards and monthly fee challan QR codes.
- **Notifications & Connectivity**: `@capacitor/push-notifications`, `@capacitor/local-notifications`, and `@capacitor/network` for offline-aware sync.
- **Google Play Ready**: Android SDK 35/36 compliance, edge-peek mobile sidebar, adaptive splash screen, and automated release keystore script (`generate-release-keystore.sh`).

## 🛠️ Tech Stack

| Layer | Technology |
| :--- | :--- |
| Native Runtime | Capacitor 8 (`com.msns.lms`), Android Gradle |
| Offline Storage | `@capacitor-community/sqlite` (Encrypted + Biometrics) |
| Hardware Plugins | Camera, MLKit Barcode Scanning, Push/Local Notifications, Network |
| Web Core | Next.js, TypeScript, tRPC, Prisma, Tailwind CSS |

## 🚀 Getting Started

### Prerequisites
- Node.js 20+ & npm
- Android SDK (`./setup-android-sdk.sh`) & JDK 17+

```bash
git clone https://github.com/H410M-H/LMS-android.git
cd LMS-android
npm ci
cp .env.example .env
npx cap sync android
```

### Build Android APK / AAB

```bash
npm run cap:sync
npm run android:keystore   # Generate release signing keystore
npm run android:build      # Build Android package
```
