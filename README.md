# OneVault 🔐

<div align="center">
  <h3>🛡️ Encrypt • Store • Trust</h3>
  <p><strong>A zero-knowledge document vault for Android — your files, encrypted, always</strong></p>
</div>

---

## 📱 Overview

OneVault is a comprehensive document management and storage app built for Android that prioritizes absolute security and privacy. Every file — from identity cards to medical records — is encrypted on-device using AES-256-GCM before it ever touches storage or backup. With its clean dark interface and intuitive category system, OneVault makes securing sensitive documents simple.

**Why OneVault?**
- 🔒 **Zero-Knowledge Architecture** — Not even OneVault's developers can read your documents
- 📁 **Everything in One Place** — Cards, identity, medical, finance, and more — all organized
- ☁️ **Encrypted Cloud Backup** — Google Drive backup with PBKDF2 key derivation; only ciphertext ever leaves your device
- 🛡️ **Hardware-Backed Encryption** — Keys stored in Android KeyStore, never exposed in memory

---

## ✨ Features

### 🔐 Security & Authentication
- **AES-256-GCM Encryption** — Military-grade encryption for every stored document
- **Android KeyStore Integration** — Hardware-backed key storage on modern devices; the key never leaves your device
- **Biometric Authentication** — Fingerprint and Face ID support via Android BiometricPrompt
- **6-Digit PIN Fallback** — Custom iOS-style secure PIN pad with haptic feedback
- **Auto-Lock Timer** — Configurable timeout to automatically lock the vault
- **Screen Recording Prevention** — Secure flag prevents screenshots and app previews

### 📂 Document Management
- **Camera Capture** — Scan and store documents directly from your camera
- **Gallery Import** — Import images from your photo library
- **PDF & Image Picker** — Add existing files directly from your device storage
- **Image → PDF Conversion** — Convert any scanned image to a shareable PDF in one tap
- **View & Zoom** — Full-featured document viewer with pinch-to-zoom for images and PDFs
- **Share & Export** — Export in original format or as PDF; save to Downloads or share via any app

### 🗂️ Categories
OneVault organizes your documents into **8 smart default categories**, automatically seeded on first launch:

| Category | Examples |
|----------|---------|
| 🪪 **Identity** | Passport, Aadhaar, PAN card, driving licence |
| 💳 **Cards** | Credit cards, debit cards, loyalty cards |
| 🏠 **Property** | Property deeds, rental agreements, utility bills |
| 🚗 **Vehicle** | RC book, insurance, pollution certificate, driving licence |
| 🏥 **Medical** | Prescriptions, lab reports, vaccination records |
| 🎓 **Education** | Degree certificates, mark sheets, ID cards |
| 💰 **Finance** | Bank statements, tax documents, insurance policies |
| 📦 **Other** | Everything else that matters |

### ☁️ Backup & Recovery
- **Google Drive Backup** — Encrypted backup to a private app folder invisible in your Drive UI
- **Local Encrypted Backup** — Export a `.dvb` backup file to your Downloads folder
- **Double Encryption** — Backup files use PBKDF2-SHA256 (310,000 iterations) on top of existing per-document encryption
- **Password-Derived Keys** — Backup password is never stored; used only at backup/restore time
- **Zero-Knowledge Cloud** — Google Drive receives only opaque ciphertext, never plaintext documents

### 🎨 User Experience
- **Dark Theme** — Deep, elegant dark interface designed for sensitive document handling
- **Bottom Navigation** — Intuitive shell with Home, Documents, Backup, and Settings tabs
- **Category Filtering** — Browse documents by category with document count indicators
- **Recent Documents** — Quick access to your most recently viewed files
- **Search** — Instant full-text search across all document metadata

---

## 🛠️ Technology Stack

| Component | Technology |
|-----------|------------|
| **Language** | Java |
| **UI Framework** | Material Design 3 + Custom Components |
| **Architecture** | MVVM (Model-View-ViewModel) |
| **Database** | SQLite with Room Persistence Library |
| **Encryption** | AES-256-GCM via Android KeyStore |
| **Backup Encryption** | PBKDF2-SHA256 (310,000 iterations) + AES-256-GCM |
| **Biometrics** | Android BiometricPrompt API |
| **Cloud Backup** | Google Drive API (app-private `drive.appdata` scope) |
| **PDF Viewer** | Android `PdfRenderer` |
| **Image Viewer** | PhotoView (pinch-to-zoom) |
| **Min SDK** | Android 8.0 (API 26) |
| **Target SDK** | Android 14 (API 34) |

---

## 📦 Installation

### Prerequisites
- Android Studio Hedgehog (2023.1.1) or later
- JDK 17
- Android SDK 26+

### Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/OneVault.git
   cd OneVault
   ```

2. **Open in Android Studio**
   ```
   File → Open → Select the OneVault root directory
   ```

3. **Let Gradle sync complete** — all dependencies will be downloaded automatically.

4. **Run the app**
   ```
   Run → Run 'app'  (or press Shift + F10)
   ```

---

## ☁️ Google Drive Backup Setup

Google Drive backup is **optional**. The app is fully functional without it — only the Drive backup button will be disabled until configured.


## 📱 Screenshots

<div align="center">

| Lock Screen | Home | Categories |
|-------------|------|------------|
| ![Lock](screenshots/lock_screen.png) | ![Home](screenshots/home.png) | ![Categories](screenshots/categories.png) |

| Document View | Add Document | Backup |
|---------------|--------------|--------|
| ![View](screenshots/document_view.png) | ![Add](screenshots/add_document.png) | ![Backup](screenshots/backup.png) |

</div>

---

## 🏗️ Project Structure

```
OneVault/
├── app/
│   ├── src/main/
│   │   ├── java/com/onevault/app/
│   │   │   ├── OneVaultApp.java              # Application subclass
│   │   │   ├── MainActivity.java             # Bottom-nav shell (NavHostFragment)
│   │   │   ├── SplashActivity.java           # Biometric / PIN lock screen
│   │   │   ├── model/
│   │   │   │   ├── Document.java             # Room entity (metadata only)
│   │   │   │   ├── DocumentCategory.java     # Room entity (8 defaults on first launch)
│   │   │   │   └── CategoryWithCount.java    # POJO for Room JOIN query
│   │   │   ├── database/
│   │   │   │   ├── AppDatabase.java          # Room singleton
│   │   │   │   ├── DocumentDao.java          # CRUD + search queries
│   │   │   │   └── CategoryDao.java          # Category queries with count JOIN
│   │   │   ├── repository/
│   │   │   │   └── DocumentRepository.java   # Single source of truth; encrypt/decrypt
│   │   │   ├── security/
│   │   │   │   ├── CryptoManager.java        # AES-256-GCM via Android KeyStore
│   │   │   │   └── BackupCryptoManager.java  # PBKDF2 + AES-256-GCM for backups
│   │   │   ├── backup/
│   │   │   │   ├── GoogleDriveBackupService.java
│   │   │   │   └── LocalBackupService.java
│   │   │   ├── ui/
│   │   │   │   ├── home/                     # HomeFragment + ViewModel + Adapters
│   │   │   │   ├── documents/                # Documents, Add, View Activities
│   │   │   │   ├── backup/                   # BackupFragment + ViewModel
│   │   │   │   └── settings/                 # PIN, biometric, auto-lock
│   │   │   └── utils/
│   │   │       ├── Constants.java
│   │   │       └── FileUtils.java
│   │   ├── res/
│   │   │   ├── drawable/                     # Vector drawables & shapes
│   │   │   ├── font/                         # Custom fonts
│   │   │   ├── layout/                       # XML layouts
│   │   │   ├── values/                       # Colors, strings, styles
│   │   │   └── xml/                          # Preferences & data extraction rules
│   │   └── AndroidManifest.xml
│   ├── build.gradle
│   └── proguard-rules.pro
├── gradle/
├── screenshots/
├── docs/
├── LICENSE
└── README.md
```

---

## 🔒 Security Deep Dive

### Encryption Architecture

```
OneVault Backup (.dvb)
└── Outer layer: PBKDF2(password, salt=16B, 310k rounds) → AES-256-GCM
    └── Inner ZIP:
        ├── manifest.json           Document metadata
        └── files/
            ├── 1_jpg.enc           Per-document encrypted blob
            ├── 2_pdf.enc
            └── …
```

Each document is encrypted individually with a key from Android KeyStore before storage. When backed up, the entire archive is encrypted a second time using a user-provided password — providing double encryption. Even if the backup password is compromised, the attacker still cannot read documents without the original device key.

### Authentication Flow
1. **First Launch** — Set up a master PIN and optionally enrol biometrics
2. **Subsequent Access** — Biometric prompt with PIN fallback
3. **Auto-Lock** — Vault locks automatically after the configured timeout
4. **Failed Attempts** — Progressive lockout delays on repeated PIN failures

### Data Protection Measures
- **Hardware-Backed Keys** — Android KeyStore uses the device's secure element on supported hardware
- **No Key in Code** — Encryption keys are generated at runtime and stored in KeyStore; never hardcoded
- **Screen Recording Prevention** — `FLAG_SECURE` blocks screenshots and app previews
- **Background Blurring** — App content is hidden when switching apps
- **OS Backup Disabled** — `data_extraction_rules.xml` explicitly prevents Android's automatic backup from leaking unencrypted data

---

## 🚀 Performance

- **Lazy Loading** — Document thumbnails and previews loaded on-demand
- **Database Indexing** — Optimized Room queries for instant search and category filtering
- **Background Threads** — All encryption, decryption, and file I/O on background threads
- **Memory Management** — Lifecycle-aware ViewModels; sensitive data cleared from memory after use
- **Efficient PDF Rendering** — Android's native `PdfRenderer` used for low-memory page rendering

---

## 🗺️ Roadmap

- [ ] OneDrive cloud backup
- [ ] Dropbox backup
- [ ] Self-hosted WebDAV / S3 backup
- [ ] Full-text OCR search (ML Kit)
- [ ] Document expiry reminders (passport, insurance, etc.)
- [ ] Tablet / large-screen two-pane layout
- [ ] Android 15 Credential Manager integration
- [ ] Custom user-defined categories

---

## 🤝 Contributing

Contributions are welcome! Whether it's a security improvement, a new backup provider, or a UI refinement — all pull requests are appreciated.


### Areas for Contribution
- 🐛 Bug reports and fixes
- ☁️ New cloud backup providers (Dropbox, MEGA, WebDAV)
- 🌐 Translations and localization
- 🔒 Security audits and improvements
- 📖 Documentation improvements

---

## 🐛 Known Issues

- Google Drive backup may fail on devices with aggressive background process restrictions (MIUI, ColorOS)
- Biometric authentication requires Android 9.0+ with enrolled biometrics for the best experience
- `PdfRenderer` does not support password-protected PDFs — these must be unlocked before import
- Some third-party file managers may not correctly pass MIME types to the document picker

---

## 🆘 Support & Help

### Getting Help
- 🐛 **Bug Reports:** ayusharyan.online@gmail.com
- 💡 **Feature Requests:** ayusharyan.online@gmail.com
- 💬 **General Questions:** ayusharyan.online@gmail.com

### FAQ

**Q: Can OneVault developers access my documents?**  
A: No. Documents are encrypted on your device before storage using a key held in the Android KeyStore. OneVault's servers do not exist — there are no remote servers at all.

**Q: What happens if I lose my phone?**  
A: Restore from a Google Drive or local backup using your backup password on a new device. Documents cannot be recovered without both the backup file and the correct backup password.

**Q: What is the `.dvb` backup format?**  
A: A double-encrypted archive — per-document device encryption wrapped inside a PBKDF2-derived AES-256-GCM layer. Even if someone obtains the file, it is unreadable without the correct backup password and the original device key.

**Q: Does OneVault use the internet?**  
A: Only when you explicitly trigger a Google Drive backup. The app makes no background network requests, telemetry calls, or analytics pings.

**Q: Is my Google Drive data safe?**  
A: OneVault only requests the `drive.appdata` scope — a private folder invisible in your Drive UI that is deleted if OneVault is uninstalled. Google only ever receives encrypted ciphertext.

---

## 🌟 Show Your Support

If OneVault has been useful to you, please consider:

- ⭐ **Star this repository** to help others discover it
- 🍴 **Fork the project** to contribute improvements
- 📢 **Share with friends** who need to store sensitive documents securely
- 💝 **Sponsor the project** to support ongoing development

---

---

## 📞 Contact

- **Developer:** Designed, developed, and maintained by a single independent developer.
- **Email:** ayusharyan.online@gmail.com
- **X:** https://x.com/hypfridie

---

<div align="center">
  <p>Made with ❤️ for Android</p>
  <p><strong>OneVault</strong> — Your documents, encrypted. Always.</p>
</div>
