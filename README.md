# OPCH Pro — Releases (v2.1.0)

Standalone Android APK, Excel dashboard, and Python/Web package for Indian F&O option chain analysis, live INDmoney data, and automatic daily **Recommendation Portfolio** tracking (profit vs loss per lot).

## What's New in v2.1.0 (01 Jan 2027)
- **Live On-Device Recommendation Scanner (`LiveScanner`):** Runs directly on your Android phone using live INDmoney 5m candles + live option chains (quality-filtered: `MACD + ADX momentum`, `EMA pullback`, `Opening-range breakout`). Automatically scans on launch each trading day and via the **Scan Today** / **Scan** button.
- **Live Index Sparklines:** Overview sparkline curves (including `MIDCPNIFTY` and `INDIA VIX`) now refresh directly from live 5m INDmoney candles.
- **Clear Recommendation Portfolio Profit vs Loss UI:** Hero card, visual Profit/Loss scorecard bar, and **Profit / Loss** filter chips explicitly track the app's recommendations (not manual broker trades).
- **Upgrade Merge:** Upgrading from v2.0.0 merges the `2027-01-01` recommendations into your existing history without losing any saved/manual trades.
- **Default Light Theme:** Crisp light background with 4 switchable themes (`Light`, `Paper`, `Slate`, `Dark`).
- **One-Time Auto Daily Token (TOTP):** Configure Client ID, MPIN, and Base32 TOTP secret once inside the **More** tab to auto-renew daily after `07:00 IST` (65s cooldown respected).

## Snapshot Scorecard (`2026-12-28` to `2027-01-01`)
| Date | Trades | Profit | Loss | Net P&L (per lot) |
| --- | ---: | ---: | ---: | ---: |
| 2026-12-28 | 18 | 13 | 5 | +₹55,292.65 |
| 2026-12-29 | 18 | 5 | 13 | +₹879.40 |
| 2026-12-30 | 18 | 6 | 12 | -₹3,724.40 |
| 2026-12-31 | 18 | 6 | 12 | -₹16,890.40 |
| **2027-01-01** | **20** | **9** | **11** | **+₹22,765.70** |
| **Overall** | **92** | **39** | **53** | **+₹58,322.95** |

## Files
- `OPCH_Pro.apk` — Standalone Android release APK (v2.1.0+2, no secret tokens bundled)
- `OPCH_Live.xlsx` — Excel dashboard with colorful `TradeHistory` sheet and all 232 live F&O lot sizes
- `OPCH_Live_Pro_Package.zip` — Complete Python/FastAPI + web PWA desktop/local package (no `.env` included)

> Disclaimer: For personal market research and strategy tracking only — not SEBI-registered investment advice.
