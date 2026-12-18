# Privacy Policy — CloudWorkdax (Workdax)

**Effective Date:** December 18, 2026  
**Publisher:** taitien / Workdax ([https://workdax.com/](https://workdax.com/))  
**Product:** CloudWorkdax (`taitien.CloudWorkdax` · Store ID `9P16LCC30FS1`)

CloudWorkdax ("the Application") is a local-first desktop utility developed by **Workdax**. Your files, credentials, and file index run directly on your computer. We do **not** operate central file relays, advertising SDKs, crash telemetry servers, or data brokers.

---

## 1. Local-First Processing & Anonymous First-Setup Counter (Opt-Out)

- **Zero File or Behavioral Tracking:** CloudWorkdax never inspects, logs, or transmits your file names, directory trees, file contents, or behavioral usage analytics.
- **Anonymous First-Setup Counter (Optional / Opt-Out):** To count aggregate desktop installations across platforms, CloudWorkdax offers an opt-out checkbox in the initial Policy Consent dialog (and in **Settings → App Information**). When enabled, after you accept the Policy, the Application sends **one single HTTPS request** to our Cloudflare Worker counter endpoint containing only:
  - A randomly generated `installId` (UUID v4 — used solely to prevent duplicate counting),
  - `appVersion`, operating system (`os`), CPU architecture (`arch`), and UI language (`en` or `vi`).
- **No IP or Personal Identifiers Stored:** Our counter service stores **no IP addresses**, email addresses, hardware serial numbers, or personal data. Unchecking the option disables this one-time ping completely.

---

## 2. Google Account & Drive OAuth Data

When you optionally connect a Google Account (via built-in or user-supplied BYOK OAuth 2.0 Loopback PKCE credentials), CloudWorkdax requests only the minimum required scopes:

- **`https://www.googleapis.com/auth/drive.file`**: Grants per-file access exclusively to files and folders created or opened by CloudWorkdax (specifically the `CloudPool_Vault` folder, files you upload/sync, and the optional `cloudpool_index.db.zst` backup). CloudWorkdax has **no access** to other unrelated files in your Google Drive.
- **`https://www.googleapis.com/auth/userinfo.email`**: Used solely to display the connected Google account email address in your local UI and label its keychain entry.

### Google API Services User Data Policy (Limited Use)

CloudWorkdax's use and transfer of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the **Limited Use** requirements. Google user data is never sold, shared with third parties, used for advertising, or used to train AI/ML models.

---

## 3. Telegram Vault Data & Optional AES-256-GCM Encryption

When you optionally connect a Private Telegram Channel vault (`grammers` MTProto):

- **Credentials Provided by You:** Your Telegram `API ID`, `API Hash`, `Channel ID`, and bot tokens remain strictly on your device inside your OS native credential vault and are transmitted only to Telegram's official MTProto servers when uploading or retrieving file parts.
- **Client-Side Encryption:** When **AES-256-GCM** encryption is enabled, file chunks (`512 MiB` max per part) are encrypted locally on your computer before leaving your device. Only you hold the recovery key inside your OS keychain; Workdax has no access to your keys or encrypted content.

---

## 4. Credential Storage, Local Index & Preview Cache

- **OS Native Keychain Vault (`__cloudpool_vault_v1__`):** OAuth refresh tokens, Telegram `API Hash`, bot tokens, and AES-256-GCM encryption keys are stored exclusively in your operating system's native secret manager (**Windows Credential Manager**, **macOS Keychain**, or **Linux Secret Service**). Secrets are never written to plain SQLite tables or log files.
- **Local SQLite Catalog (`index.db`):** File names, virtual folder paths, file sizes, lowercase MD5 checksums, sync folder preferences, and resumable upload offsets are stored locally in your application data directory (`WAL` mode).
- **Preview Cache:** When you preview a cloud-only file in-app, a temporary copy may be cached locally in your OS app cache directory (auto-evicted cleanly).
- **Disaster Recovery Backup (`cloudpool_index.db.zst`):** When triggered automatically or manually, CloudWorkdax compresses your local SQLite index with `zstd` (excluding OS Keychain secrets) and stores it in your own `CloudPool_Vault` folder or Telegram vault.

---

## 5. Application Updates & Voluntary Donations

- **GitHub / Standalone Win32 Builds:** If installed outside Microsoft Store MSIX packaging, CloudWorkdax performs read-only version checks against `https://github.com/taitien206/cloudpool-releases/releases/latest/download/latest.json` (and GitHub Releases API fallback) without sending personal identifiers. Updates download only when signed with the publisher's Ed25519 key and initiated by you.
- **Microsoft Store (MSIX) Builds:** When running inside a Microsoft Store MSIX package (`C:\Program Files\WindowsApps\...`), in-app self-updating is automatically disabled and updates are delivered exclusively through the Microsoft Store.
- **Voluntary Donations:** CloudWorkdax is 100% free and non-commercial with no locked features. Optional support links open in your external web browser, and optional VietQR transfers use a random anonymous `CWX` installation reference code (`SEVQR CWX...`) derived from `installId` solely to count aggregate conversions and display a thank-you confirmation. No donor name, bank account number, or IP address is ever stored in our database. All voluntary donations are processed externally by Workdax or third-party payment platforms, never through Microsoft.

---

## 6. Data Retention, Revocation & Deletion

You remain in full control of all data at all times:

- **Disconnect Accounts:** Removing an account in **Accounts Pool** deletes its local metadata and scrubs its secrets from your OS Credential Manager / Keychain.
- **Revoke Google Access:** You can revoke OAuth permissions at any time from [Google Account Permissions](https://myaccount.google.com/permissions).
- **Delete Local Data:** Uninstalling CloudWorkdax (or clearing the app data folder) removes the local SQLite database and preview cache.

---

## 7. Contact & Support

For privacy questions, security disclosures, or product support regarding CloudWorkdax:

- **Publisher Website:** [https://workdax.com/](https://workdax.com/)
- **Release & Support Tracker:** [https://github.com/taitien206/cloudpool-releases/issues](https://github.com/taitien206/cloudpool-releases/issues)
