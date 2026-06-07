# Privacy Policy 🔒

<div align="center">
  <h3>OneVault — Encrypted Document Vault</h3>
  <p><strong>Last Updated: June 1, 2025</strong></p>
  <p><strong>Effective Date: June 1, 2025</strong></p>
</div>

---

## Overview

This Privacy Policy describes how **OneVault** ("the App", "we", "us", or "our") handles your information. OneVault is developed and maintained by a single independent developer.

> **Short version:** OneVault stores your documents encrypted on your device. We cannot read them. No one can — not even us. The only optional external service is Google Drive backup, and even then only encrypted ciphertext ever leaves your device.

---

## 1. Our Core Privacy Principle: Zero Knowledge

OneVault is built on a **zero-knowledge architecture**. This means:

- All documents are encrypted **on your device** before being stored or backed up
- Encryption keys are generated locally and stored in the **Android KeyStore** — they never leave your device
- OneVault has **no servers**, no user accounts, and no backend infrastructure
- Even in the event of a Google Drive backup, **only opaque, encrypted ciphertext** is uploaded — the cloud provider receives nothing readable
- The developer of this app has **no ability** to access, view, or recover your documents under any circumstances

---

## 2. Information We Collect

### 2.1 Data We Do NOT Collect

OneVault does **not** collect, transmit, or store any of the following on any external server:

- Personal identification information (name, email address, phone number, etc.)
- The contents of your documents, photos, or files
- Device identifiers (IMEI, advertising ID, Android ID, etc.)
- Location data
- Browsing or app usage history
- Contacts or messages
- Crash reports or diagnostic logs
- Analytics or behavioural data
- Biometric data of any kind

### 2.2 Data Stored Locally on Your Device

OneVault stores the following data **exclusively on your device**, in encrypted form, within the app's sandboxed private storage:

| Data Stored | Form | Purpose |
|-------------|------|---------|
| Document files (images, PDFs) | AES-256-GCM encrypted blobs | Core vault storage |
| Document metadata (filename, category, date added) | Encrypted via Room database | Organisation and search |
| Category definitions | Plaintext (non-sensitive) | Document classification |
| App lock PIN hash | Salted hash, never plaintext | Authentication |
| Auto-lock and display preferences | Plaintext (non-sensitive) | User settings |

**No document content or metadata is ever transmitted to external servers unless you explicitly initiate a Google Drive backup.**

---

## 3. Google Drive Backup (Optional)

Google Drive backup is a strictly **opt-in** feature. The app functions completely without it.

### What happens during a Google Drive backup

1. Each document is already encrypted on-device with a key stored in Android KeyStore.
2. When you initiate a backup, you are asked to provide a **backup password**.
3. Your backup password is used to derive a second encryption key via **PBKDF2-SHA256 with 310,000 iterations**. This key is never stored — it exists only in memory during the backup operation.
4. The already-encrypted documents are wrapped in a second layer of encryption using this derived key.
5. The resulting `.dvb` file (double-encrypted) is uploaded to Google Drive.

### What Google Drive receives

Google Drive receives only an **opaque, double-encrypted binary file**. It contains no readable filenames, no document content, and no metadata that identifies you or your documents.

### Google Drive scope used

OneVault requests only the `drive.appdata` OAuth scope. This grants access to a **private, app-specific folder** that:

- Is **not visible** in your Google Drive file browser
- Is **not accessible** by other apps
- Is **automatically deleted** if OneVault is uninstalled from your device

OneVault does **not** request access to your personal Google Drive files, Google account profile, or any other Google services.

### Google's Privacy Policy

When you sign in with Google, Google's own privacy practices apply to the authentication process. Please review [Google's Privacy Policy](https://policies.google.com/privacy) for more information.

---

## 4. Permissions Explained

OneVault requests the following Android permissions:

### `USE_BIOMETRIC` / `USE_FINGERPRINT`
- **What it does:** Allows the app to use your device's biometric hardware for authentication.
- **Why it's needed:** To unlock the vault with fingerprint or face recognition.
- **How it's used:** Authentication is handled entirely by the Android BiometricPrompt API. OneVault never accesses, stores, or processes raw biometric data.

### `CAMERA`
- **What it does:** Allows the app to access the device camera.
- **Why it's needed:** To capture documents directly within the app.
- **How it's used:** Camera output is immediately encrypted and stored locally. No image is transmitted anywhere.

### `READ_EXTERNAL_STORAGE` / `READ_MEDIA_IMAGES` / `READ_MEDIA_VIDEO`
- **What it does:** Allows the app to read files from device storage.
- **Why it's needed:** To import existing photos, images, and PDF files into the vault.
- **How it's used:** Selected files are read once, encrypted, and stored in the vault. The originals are not modified or deleted unless you choose to do so.

### `WRITE_EXTERNAL_STORAGE` *(Android 9 and below only)*
- **What it does:** Allows the app to write files to device storage.
- **Why it's needed:** To export documents or save local backup files to the Downloads folder.
- **How it's used:** Only used during explicit export or local backup operations.

### `INTERNET`
- **What it does:** Allows the app to make network requests.
- **Why it's needed:** Required for Google Drive backup and sign-in functionality.
- **How it's used:** The app makes **no background network calls**. Network access is used only when you explicitly trigger a Google Drive backup or sign-in. No telemetry, analytics, or silent network requests are made.

### `POST_NOTIFICATIONS` *(Android 13+ only)*
- **What it does:** Allows the app to show local notifications.
- **Why it's needed:** To notify you of backup completion or document expiry reminders.
- **How it's used:** All notifications are generated locally. No notification content is sent to any server.

---

## 5. Data Security

### On-Device Encryption
- Documents are encrypted using **AES-256-GCM**, a widely regarded standard for symmetric encryption.
- Encryption keys are generated at runtime and stored securely in the **Android KeyStore**, which uses hardware-backed secure storage on supported devices.
- Keys are **never hardcoded** in the app's source code and never leave the device.

### Backup Encryption
- Backup files use **PBKDF2-SHA256** with 310,000 iterations to derive an encryption key from your backup password.
- Your backup password is **never stored** anywhere — not on the device, not in the cloud.
- If you forget your backup password, the backup cannot be decrypted and the data cannot be recovered.

### Additional Protections
- **Screen Recording Prevention:** `FLAG_SECURE` is applied to all screens, blocking screenshots and app preview thumbnails.
- **Background Content Protection:** App content is hidden when switching between apps.
- **OS Auto-Backup Disabled:** `data_extraction_rules.xml` explicitly disables Android's automatic backup, preventing unencrypted data from being copied to Google's servers via the system backup mechanism.
- **No Analytics SDK:** No third-party analytics, crash reporting, or monitoring libraries are included in the app.

---

## 6. Third-Party Services

OneVault integrates with the following third-party service, and only when explicitly enabled by you:

| Service | Purpose | Data Shared |
|---------|---------|-------------|
| Google Drive API | Optional encrypted cloud backup | Double-encrypted `.dvb` file only |
| Google Sign-In (OAuth) | Authentication for Drive backup | OAuth token only; no profile data stored |

OneVault does **not** use or integrate:

- Google Analytics / Firebase Analytics
- Firebase Crashlytics or any crash reporting service
- AdMob or any advertising SDK
- Facebook SDK
- Any other third-party data collection or tracking service

---

## 7. Data Retention & Deletion

### Local Data
All encrypted documents and app data are stored in OneVault's private sandboxed storage on your device. This data is:
- Retained until you manually delete documents within the app, or
- Permanently and irrecoverably deleted when you uninstall OneVault

### Google Drive Backup Data
Backup files stored on Google Drive are:
- Retained in your Google account until you manually delete them from Drive, or
- Automatically deleted if you uninstall OneVault from the device that created the backup

You can also delete your Google Drive backup data at any time via **Google Drive → Storage → Manage Storage**, or by revoking OneVault's access in your [Google Account settings](https://myaccount.google.com/permissions).

---

## 8. Children's Privacy

OneVault does not knowingly collect personal data from any user, including children under the age of 13. Since the app transmits no user data to external servers and operates entirely on-device, it poses no data privacy risk to users of any age.

---

## 9. Your Rights

Because OneVault operates without user accounts or external servers, there is no user profile or data held by the developer.

- **Right to Access:** All your data is on your device, visible within the app at all times.
- **Right to Deletion:** Delete individual documents within the app, or uninstall the app to wipe all data.
- **Right to Data Portability:** Use the Export or Local Backup feature to export your documents in original format or as encrypted `.dvb` backup files.
- **Google Drive Data:** Managed directly through your Google Account — see Section 7.

---

## 10. Changes to This Privacy Policy

We may update this Privacy Policy from time to time to reflect changes in the app's features or applicable laws. Any changes will be reflected by updating the **Last Updated** date at the top of this document.

Significant changes will also be noted in the app's release notes on the Google Play Store. Continued use of the app after an update constitutes acceptance of the revised policy.

---

## 11. Contact

If you have any questions, concerns, or requests regarding this Privacy Policy, please reach out:

- **Developer:** Independent Developer (Ayush Aryan)
- **Email:** ayusharyan.online@gmail.com
- **Twitter:** https://x.com/hypfridie

We aim to respond to all privacy-related inquiries within **7 business days**.

---

## 12. Governing Law

This Privacy Policy is governed by the laws of India. By using OneVault, you agree to the jurisdiction of courts located in India for any disputes arising out of or relating to this policy.

---

<div align="center">
  <p>OneVault is built on one principle: your documents belong to you.</p>
  <p><strong>Encrypted on your device. Invisible to everyone else. Always.</strong></p>
</div>
