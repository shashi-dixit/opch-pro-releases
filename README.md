# OPCH Pro — Releases (v2.3.0)

Standalone Android APK, Excel dashboard, and Python/Web package for Indian F&O option chain analysis, live INDmoney data, and **fund-aware** daily **Recommendation Portfolio** tracking.

## What's New in v2.3.0 (01 Jan 2027)
- **Trading Fund Limit (`₹20,000` Default, Editable):** Shows only affordable 1-lot trades where `Entry × Lot Size <= ₹20,000` (`10/20` on `2027-01-01`, `53/92` across Dec 28–Jan 1). Quick presets (`₹10k`, `₹20k`, `₹35k`, `₹50k`, `₹1L`) + custom amount dialog + toggle in both **History** and **More**.
- **Fund-Aware Live Scanner:** When live-scanning on your phone, automatically picks ATM or up to 3 slightly-OTM strikes fitting inside your fund limit — and honestly skips contracts that exceed budget.
- **Capital & Risk Tags on Every Card:** Shows exact `Cap ₹X (% of fund)`, `Risk ₹Y (% of fund)`, and green **`FITS FUND`** / red **`OVER FUND`** badge.
- **CSV Export Enhanced:** Includes `CapitalRequired`, `RiskPerLot`, and `FitsFund` columns.
- **Everything from v2.2.0 included:** Recommendation Date & Time, `INTRADAY` / `CARRY FORWARD`, Closing Date, `Live Trades` / `Closed Trades` switcher, `PARTIAL PROFIT` reversal handling, Native Android notifications + Alerts bell, Day-wise History cards, and direct `Downloads/` CSV saving.

## ₹20,000 Fund Scorecard (`2026-12-28` to `2027-01-01`)
| Date | Trades Fitting `<= ₹20k` | Profit | Loss | Net P&L (1 lot) |
| --- | ---: | ---: | ---: | ---: |
| 2026-12-28 | 11 | 7 | 4 | +₹14,117.60 |
| 2026-12-29 | 12 | 4 | 8 | +₹8,333.95 |
| 2026-12-30 | 8 | 3 | 5 | +₹711.50 |
| 2026-12-31 | 12 | 4 | 8 | -₹8,147.50 |
| **2027-01-01** | **10** | **5** | **5** | **+₹15,970.70** |
| **Total Fitting `<= ₹20k`** | **53** | **23** | **30** | **+₹30,986.25** |

*(All 92 trades total remain available anytime by toggling **Fund Limit** OFF inside History or More.)*

## Permanent Direct Downloads
- **Android APK (`OPCH_Pro.apk` v2.3.0):** https://raw.githubusercontent.com/shashi-dixit/opch-pro-releases/main/OPCH_Pro.apk
- **Excel Dashboard (`OPCH_Live.xlsx`):** https://raw.githubusercontent.com/shashi-dixit/opch-pro-releases/main/OPCH_Live.xlsx
- **Python / Web Package (`OPCH_Live_Pro_Package.zip`):** https://raw.githubusercontent.com/shashi-dixit/opch-pro-releases/main/OPCH_Live_Pro_Package.zip

> Disclaimer: For personal market research and strategy tracking only — not SEBI-registered investment advice. All options trading carries substantial risk of loss.
