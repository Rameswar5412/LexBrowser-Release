# Lex Browser - Installation & Release Guide

Welcome to the **Lex Browser** Installer and Release Repository. This document provides clear, step-by-step instructions on downloading, installing, licensing, and troubleshooting the Lex Browser target binaries on user systems.

---

## 📥 Downloading the Installer

1. Navigate to the **Releases** page of this GitHub repository.
2. Under the latest release, locate the **Assets** section.
3. Download the appropriate package for your system:
   *   **`Lex-Setup-X.Y.Z.exe`**: High-performance, lightweight NSIS installer for 64-bit Windows environments. (Recommended)
   *   **`Lex-X.Y.Z-portable.exe`**: Portable execution package needing no installation footprint.

---

## ⚙️ Installation Walkthrough (Windows)

### Method 1: Using the NSIS Installer (Standard)
1. Double-click the downloaded **`Lex-Setup-X.Y.Z.exe`** file.
2. If Windows SmartScreen displays a warning, click **More info** followed by **Run anyway**.
3. Choose your preferred installation routing:
   *   **Current User**: Installs locally in your user workspace profiles (`AppData`). No administrator permissions required!
   *   **Anyone who uses this computer (All Users)**: Installs directly in system programs folders (Requires elevated Admin credentials).
4. Select your custom target path or accept the default, then click **Install**.
5. Once complete, check **Run Lex** and click **Finish**. A convenient shortcut will be pinned to your Desktop and Start Menu.

### Method 2: Portable Execution
1. Drag the **`Lex-X.Y.Z-portable.exe`** to an accessible directory (e.g., your Desktop or a USB storage drive).
2. Double-click the file to immediately boot the browser shell.

---

## 🔑 License Activation & Setup

Because Lex Browser contains secure enterprise modules and offline recognition matrices, a **verified key file** is requested on initial startup.

### How to Activate:
1. Launch Lex Browser. If no license is detected, the **License Notice** panel will open automatically.
2. Click the 📋 icon adjacent to the **Machine ID** text-block to copy your unique hardware cryptographic signature.
3. Email your copied Machine ID to **`lexasurun@gmail.com`** to obtain your activation key.
4. You will receive a key named strictly **`lexcore.key`**.
5. Locate the designated target installation directory. (The **License Notice** page will list the precise folder path folder location under *License Location*).
   *   *Standard setup local directory format:* `C:\Users\<Your_Name>\AppData\Local\Programs\lex\resources\` (Or your custom install directory).
6. Save or move the **`lexcore.key`** file directly into that folder.
7. Click the **🔄 Restart Lex Browser** button inside the activation view (or close and re-launch the application) to verify signature compliance and activate your browser stream.

---

## 🛠️ Post-Installation Verification & Troubleshooting

### Voice Recognition Fails or Shows Latency
*   **Vosk Local Bundle Missing**: Lex Browser executes voice recognition offline. Verify that the file `models/vosk-model.tar.gz` exists in your browser's installation resource directory.
*   **Audio Routing Issues**: If you plug in a headset or change default audio routing while actively transcribing, Lex Browser will attempt to auto-reorient. If voice input gets stuck, toggle the 🎤 button off and back on to reset local audio contexts.

### SmartScreen Warnings
*   Because the binary executes a native coordinate companion client (`elevator_1.exe`) for stealth mouse tracking during active screen sharing, certain Windows Defender definitions may trigger alerts. Those can safely be bypassed by clicking **More Info** -> **Run anyway**.

---

## 📞 Support & Feedback

If you encounter issues during installation or experience licensing mismatches, contact our engineering team:
*   **Email**: `lexasurun@gmail.com`
*   **Publisher**: Asurun Technologies
