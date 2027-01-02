# OPCH Pro — Releases (v2.4.0 · Production Polish)

Standalone Android APK, Excel dashboard, and Python/Web package for Indian F&O option chain analysis, live INDmoney data, and **fund-aware** (`₹20,000` default) daily **Recommendation Portfolio** tracking.

## What's New in v2.4.0 (Phase 1 Polish)
- **Compact Split-ABI APKs (~65% Smaller!):** `OPCH_Pro.apk` (`arm64-v8a` for modern phones) drops from `53.3 MB` down to **~18 MB** — zero GitHub LFS warnings, 3× faster downloads! (`OPCH_Pro-armv7.apk` provided for older 32-bit phones.)
- **WCAG AA Accessible Design System (`>= 4.5:1`):** Fixed every low-contrast badge across all 4 themes (`Light`, `Paper`, `Slate`, `Dark Pro`) and removed hardcoded dark-mode-breaking colors. Verified automatically by `test/theme_contrast_test.dart`.
- **Tabular Typography (`11sp` Floor):** Added `OpchType` with `FontFeature.tabularFigures()` so live option prices and P&L never jitter horizontally.
- **Global Status / Error / Offline Banner:** Shown directly under the AppBar across all tabs (`Snapshot Mode`, `Token Expired → Renew`, `Error → Retry`).
- **Real Option Chain Expiry Dropdown:** Switch weekly/monthly expiries directly in the Chain tab, plus Pull-to-Refresh, Live/Snapshot tag, and loading bar.
- **History Above-the-Fold Redesign & 60fps Scrolling:** Collapsed `Day-wise Table & Charts` by default so Trade #1 sits immediately on screen; switched to `CustomScrollView` + `SliverList.builder` + `RepaintBoundary` + haptics.
- **Quick Setup Onboarding Card:** Guides new users on Overview (`1. Connect INDmoney · 2. Fund ₹20k · 3. Alerts`).
- **Security Hardening from v2.3.1 retained:** Android Keystore `AES-256-GCM`, `allowBackup="false"`, HTTPS-only, CSV formula-injection neutralization, path-traversal filename guard, and **Delete All Local Data & Keys**.

## Permanent Direct Downloads
- **Android APK (`arm64-v8a` — modern phones, recommended):** https://raw.githubusercontent.com/shashi-dixit/opch-pro-releases/main/OPCH_Pro.apk
- **Android APK (`armeabi-v7a` — older 32-bit phones):** https://raw.githubusercontent.com/shashi-dixit/opch-pro-releases/main/OPCH_Pro-armv7.apk
- **Excel Dashboard (`OPCH_Live.xlsx`):** https://raw.githubusercontent.com/shashi-dixit/opch-pro-releases/main/OPCH_Live.xlsx
- **Python / Web Package (`OPCH_Live_Pro_Package.zip`):** https://raw.githubusercontent.com/shashi-dixit/opch-pro-releases/main/OPCH_Live_Pro_Package.zip

> Disclaimer: For personal market research and strategy tracking only — not SEBI-registered investment advice.
