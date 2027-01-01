# OPCH Pro — Releases (v2.3.1 · Security Hardened)

Standalone Android APK, Excel dashboard, and Python/Web package for Indian F&O option chain analysis, live INDmoney data, and **fund-aware** (`₹20,000` default) daily **Recommendation Portfolio** tracking.

## What's New in v2.3.1 (5-Step Security Audit)
- **Android Keystore `AES-256-GCM` Encryption:** Stored INDmoney token, Client ID, MPIN, and TOTP secret are now encrypted at rest using Android's hardware-backed Keystore (legacy plaintext values auto-migrate on upgrade).
- **Backup & Cleartext Disabled:** `android:allowBackup="false"`, `android:fullBackupContent="false"`, and `android:usesCleartextTraffic="false"` block unencrypted cloud/ADB backups and plaintext HTTP.
- **Data Deletion:** Added **Delete All Local Data & Keys** option in the **More** tab (wipes all credentials, trade history, and alerts).
- **Error & Log Sanitization:** Removed raw upstream HTTP response bodies and exception text from token error messages (returns clean generic messages with correlation IDs on the Python backend).
- **CSV Formula Injection & Path Traversal Guards:** Neutralized `=`, `+`, `-`, `@`, tab, CR prefixes in both Python and Dart CSV exports; sanitized Downloads CSV filenames in `MainActivity.kt`.
- **FastAPI Backend Hardening:** Security headers (`X-Content-Type-Options`, `X-Frame-Options: DENY`, `Referrer-Policy`, `Permissions-Policy`, `Content-Security-Policy`), restricted CORS (localhost/env), 5/min per-IP rate limiting on `/api/token*`, strict Pydantic input bounds, `/docs`/`/redoc`/`/openapi.json` disabled unless `OPCH_DEBUG=1`, and `.gitignore` protecting `.env`.
- **Web XSS Hardening:** Added `safeUrl()` allowing only `http:` / `https:` links + `rel="noopener noreferrer"` on RSS news items.

> **Credential Rotation Notice:** No secrets or `.env` files exist in this repository or its git history. However, if you ever pasted an INDmoney access token into chat, logs, or screenshots, treat it as rotated/expired (`07:00 IST`) and generate a fresh one via INDstocks or TOTP auto-renew.

## Permanent Direct Downloads
- **Android APK (`OPCH_Pro.apk` v2.3.1):** https://raw.githubusercontent.com/shashi-dixit/opch-pro-releases/main/OPCH_Pro.apk
- **Excel Dashboard (`OPCH_Live.xlsx`):** https://raw.githubusercontent.com/shashi-dixit/opch-pro-releases/main/OPCH_Live.xlsx
- **Python / Web Package (`OPCH_Live_Pro_Package.zip`):** https://raw.githubusercontent.com/shashi-dixit/opch-pro-releases/main/OPCH_Live_Pro_Package.zip

> Disclaimer: For personal market research and strategy tracking only — not SEBI-registered investment advice. Pair automated security checks with a professional security review before deploying any app handling real money at scale.
