# What's New in RADCounter v7.0.0

## Security & Encryption
- **Encrypted local database (SQLCipher AES-256):** Your local `rvu_records.db` (and any legacy plaintext sibling backups in your data folder) are automatically migrated to AES-256 SQLCipher encryption at startup, using a per-user key protected by Windows DPAPI in `settings/security.json`.
- **Encrypted OneDrive backups (AES-256-GCM):** Every OneDrive backup is now encrypted client-side (`.db.enc`) before writing to OneDrive, using a key derived from your local HIPAA salt (which is never uploaded to OneDrive).
- **Automatic first-run OneDrive migration:** On first run, RADCounter automatically encrypts every existing unencrypted `.db` backup in your OneDrive backup folder to `.db.enc`, verifies SHA-256 integrity, and deletes the local plaintext copy. *(Tip: Empty your OneDrive cloud Recycle Bin after upgrading to purge older plaintext versions from cloud retention.)*
- **Portable settings recovery (`Tools → Export Settings` & `Import Settings`):** Export your portable recovery key (warned before writing and blocked from saving inside OneDrive) and import it on a new PC to decrypt OneDrive backups and match accession hashes.
- **Downgrade protection:** Prevents downgrading to older pre-encryption builds via a monotonic version floor in `settings/security.json` and fail-closed version verification in the updater.

## Removed
- **Dropbox sync removed:** All Dropbox backup code, settings, and authorization dialogs have been removed.
- **Team Dashboard (`jsonblob.com`) removed:** Removed third-party team telemetry and UI.
- **Mosaic CDP setup removed:** Removed obsolete Mosaic CDP configuration (Clario CDP remains active).

## Fixes & Clinical Safety
- **Draft cut analysis on Clario Compare:** Measures the direct draft cut (Clario drafted vs. undrafted value for the same exam, patient class, and month) without requiring payroll sheets.
- **Verified "Open in Clario" row matching:** Verifies the Clario search-result row matches the exact requested accession before clicking, preventing wrong-study opens if search lags.
- **Hardened log redaction & exports:** Removed the raw accession log entry in `OpenInClario`, gated developer study logging behind DEBUG builds only, dropped the 3-character accession prefix from log tokens, added numeric ID/MRN scrubbing, and made raw accessions opt-in (default hashed-only) with a Limited Data Set notice on Excel exports.
- **Updated Privacy & Non-Medical-Device disclosures:** Settings → About now accurately describes local SQLCipher + OneDrive AES-256-GCM encryption and states that RADCounter is an administrative productivity tool, not an FDA-cleared medical device.
