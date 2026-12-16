# BLE App – Bluetooth Low Energy Scanner & Device Connection Utility

![Flutter](https://img.shields.io/badge/Flutter-Dart-02569B?logo=flutter&logoColor=white)
![State Management](https://img.shields.io/badge/State_Management-Riverpod-00A8E8)
![Connectivity](https://img.shields.io/badge/Connectivity-Bluetooth_Low_Energy-0082FC?logo=bluetooth&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Android_%7C_iOS-3DDC84?logo=android&logoColor=white)

A cross-platform Flutter Bluetooth Low Energy (BLE) utility app for scanning nearby BLE peripherals, where you can view nearby devices and connect with them, along with a prototype workflow for future upgrades to select and share files such as images, audio, and video.

---

## Live Proof (APK & Source)
- **Android Release APK:** [Download Latest APK (GitHub Releases)](https://github.com/Ayushbi/BLE_APP/releases/tag/v1.0.0)
- **Source Code:** [GitHub Repository](https://github.com/Ayushbi/BLE_APP)
<!-- - **20-Second App Walkthrough:** [Watch Video Demo](<video-demo-url>) -->

<!--
## App Screenshots
| Nearby BLE Scanner | Connected Device View | Media & File Share Prototype |
| :---: | :---: | :---: |
| <img src="screenshots/screen1.png" width="220" alt="Nearby BLE Devices" /> | <img src="screenshots/screen2.png" width="220" alt="BLE Device Connection" /> | <img src="screenshots/screen3.png" width="220" alt="File Selection Prototype" /> |
-->

---

## Core Features
- **Nearby BLE Device Scanning:** Scan and view nearby Bluetooth Low Energy peripherals in real time with device names, IDs, and signal strength (`RSSI`) using `flutter_blue_plus`.
- **Device Connection Management:** Connect and disconnect from discovered BLE devices and track live connection states cleanly.
- **Runtime Permission Handling:** Request and validate Android/iOS Bluetooth (`BLUETOOTH_SCAN`, `BLUETOOTH_CONNECT`) and location permissions using `permission_handler`.
- **Media & File Sharing Prototype (Future Upgrade):** Built-in selection flow using `file_picker` and `image_picker` to pick images, audio, and video files as a foundation for future BLE file-sharing upgrades.
- **Reactive State Management:** Managed Bluetooth adapter status, scan results, connection state, and selected media cleanly with Riverpod (`flutter_riverpod`).

## Tech Stack & Keywords
- **Framework & Language:** Flutter, Dart (Cross-Platform Mobile Development)
- **State Management:** Riverpod (`flutter_riverpod`)
- **Bluetooth & Hardware:** `flutter_blue_plus` (BLE Scanning & Device Connections)
- **Permissions & File Selection:** `permission_handler`, `file_picker`, `image_picker`
- **Tooling & Deployment:** Git, Android Studio, GitHub Releases (Android Release APK)

---

## Architecture & Engineering Highlights
- **State & Separation of Concerns:** Kept BLE scanning, connection state, media selection, and UI screens separated using Riverpod providers so device updates stay synchronized across the app.
- **Hardware & Permission Flow:** Handled Android 12+ runtime Bluetooth permissions, adapter power-state checks, and controlled scan start/stop lifecycles so nearby device discovery stays reliable.
- **Extensible Media Prototype:** Structured the file-picking flow for images, audio, and video cleanly so future BLE packet/transfer logic can plug in without rewriting the UI.

## Project Structure
```text
lib/
├── riverpod/       # Riverpod providers for BLE scan results, connection state, and media state
├── screen/         # Nearby devices scanner, device connection, and file-selection prototype screens
├── services/       # flutter_blue_plus BLE service, permission handler, and file/image pickers
└── main.dart       # App entry point and ProviderScope setup
```