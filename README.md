# OPCH Pro — Releases (v2.2.0)

Standalone Android APK, Excel dashboard, and Python/Web package for Indian F&O option chain analysis, live INDmoney data, and automatic daily **Recommendation Portfolio** tracking (profit vs loss per lot).

## What's New in v2.2.0 (01 Jan 2027)
- **Recommendation Date & Time + Closing Date:** Every card displays exact `Rec: YYYY-MM-DD · HH:MM IST` and `Closed: YYYY-MM-DD HH:MM IST` (or `Live (Open)`).
- **Trade Type (`INTRADAY` / `CARRY FORWARD`):** Auto-classified on every signal, editable in the Trade Editor, shown as colored badges, and filterable.
- **Live Trades & Closed Trades Switcher:** Prominent top segmented tabs (`All Trades`, `Live Trades`, `Closed Trades`) with live counts.
- **Partial Profit on Market Reversal:** Automatically triggers `PARTIAL PROFIT` if a trade reaches `>= 75%` of T1 then reverses back `<= 28%` (plus a one-tap **Partial** quick button on live trades).
- **Native Android Notifications & In-App Alerts Bell:** Real Android status-bar notifications + AppBar bell icon with unread count for **new recommendations, Targets hit, SL hit, and Partial Profit reversals** (with toggle + Test Notification in **More**).
- **Day-wise Recommendations History:** Per-day structured summary cards showing Total, Profit, Loss, Partial, Live, Intraday/Carry Forward, Win Rate %, and Net P&L/lot (tap any day to filter).
- **Download History CSV:** Saves full trade history (including `RecDate`, `RecTime`, `TradeType`, `ClosingDate`, `ClosingTime`, `Status`, `Entry`, `Exit`, `SL`, `T1–T3`, `LotSize`, `PnLPerLot`) directly into Android `Downloads/` folder.

## Snapshot Scorecard (`2026-12-28` to `2027-01-01`)
| Date | Trades | Profit | Loss | Net P&L (per lot) |
| --- | ---: | ---: | ---: | ---: |
| 2026-12-28 | 18 | 13 | 5 | +₹55,292.65 |
| 2026-12-29 | 18 | 5 | 13 | +₹879.40 |
| 2026-12-30 | 18 | 6 | 12 | -₹3,724.40 |
| 2026-12-31 | 18 | 6 | 12 | -₹16,890.40 |
| **2027-01-01** | **20** | **9** | **11** | **+₹22,765.70** |
| **Overall** | **92** | **39** | **53** | **+₹58,322.95** |

*Includes 1 live Carry Forward trade (`2026-12-31 MCX 3850 CE`, entry ₹177.37, current ₹188.05) and 91 closed trades.*

## Files
- `OPCH_Pro.apk` — Standalone Android release APK (v2.2.0+3, no secret tokens bundled)
- `OPCH_Live.xlsx` — Excel dashboard with colorful `TradeHistory` sheet and all 232 live F&O lot sizes
- `OPCH_Live_Pro_Package.zip` — Complete Python/FastAPI + web PWA desktop/local package (no `.env` included)

> Disclaimer: For personal market research and strategy tracking only — not SEBI-registered investment advice.
