# Marketly v1.4

![Marketly logo](brand-logo.png)

**Marketing Intelligence & Business Decision Platform**  
Turn data into better decisions.

Marketly is a local-first, bilingual marketing planning and analytics application, built as an incremental upgrade of the supplied Marketly v1.3 source. Indonesian is the default for new users; existing language preferences are preserved. No account, backend, paid API, advertising API connection or generative AI model is required.

## Live demo

[Open Marketly on GitHub Pages](https://dawgselmo651.github.io/marketly/)

Portfolio project by Ryan Surya Saputra (Dawgs.elmo).

## Start here / Mulai

1. Extract the ZIP and open `index.html` in Chrome or Edge. Choose demo data or create a separate business workspace. Demo figures are simulated, not actual business performance.
2. Use **Mode Pemula / Ubah ke Pro** to switch between simplified and advanced navigation. Ctrl/Cmd + K opens search. Settings controls sidebar density, text size, language, and dashboard widget order/visibility.
3. Log daily campaign records; use the same campaign ID for each date. Link campaigns to a marketing plan to evaluate actual results. Use the data health center to investigate incomplete or suspicious records.
4. Reports: export CSV or an XLSX report, print/save a PDF, download the Excel input template, or back up all workspaces in JSON. The template must be saved as CSV UTF-8 before import. XLSX exports are calculated snapshots, not a live spreadsheet model.
5. Before upgrading an existing installation, export a JSON backup from v1.3. The new version migrates earlier data on the same origin when possible; cross-origin/local-file migration requires an explicit backup/restore.

## Deploy to GitHub Pages / Publikasikan

- Create a repository and upload all the **extracted files** to the root, not the ZIP itself. Keep `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`, and `marketly-template.xlsx` together. Include all brand and favicon assets as well.
- Settings > Pages > Deploy from a branch > `main` > `/(root)` > Save. Open the resulting HTTPS Pages address.
- The PWA is designed to cache the shell after the first successful load; offline and installation require a supported browser, HTTPS or localhost, and completed service-worker registration. Direct `file://` use does not enable PWA installation.
- Do not upload business data, actual customer information, downloaded backups, or private reports to a public repository. Check code provenance before choosing a public license; this package does not change third-party rights.

## What's new in 1.4

- Unit economics calculator: discount, HPP, marketplace percentage and fixed fees, shipping subsidy, packaging, expected returns, advertising and other variable costs. Contribution and break-even CPA/ROAS are estimates based on entered costs; they are not net business profit.
- Marketing plan builder with segmentation, positioning, SMART objective, strategy, period, linked campaign IDs, optional budget/revenue/profit/ROAS/customer targets and plan-versus-actual review. Plans use only linked records for their own period; unrecorded data is not zero.
- Data health center: incomplete costs/funnel/outcomes, migrated records, future/undated records, duplicate IDs/dates, suspicious equal attributed revenue across channels, zero spend with ad revenue, and manual attribution reconciliation. Flags are heuristics, not proof of duplication or accuracy.
- Activity history and undo/recovery: up to 12 local activity entries with bounded workspace snapshots (900k serialized characters per snapshot, 1.8m overall history). Restoring a snapshot replaces all workspaces and is itself logged. History is not a permanent audit log; large snapshots may be discarded. JSON backup is recommended.
- Rule-based executive summary, six independent learning scenarios, constrained allocation with min/max channel shares and ROAS/margin stress testing, A/B sample-size estimate and Wilson confidence interval.
- Preset CSV mapping for common English Meta Ads, Google Ads and TikTok Ads daily report headers; channel/goal defaults are explicit and adjustable. Export daily data in IDR, verify attribution and conversion definitions; missing revenue is not automatically set to zero. Presets do not directly fetch reports, support every header/localized format, or parse XLSX. Mapping remains editable.
- Historical targets are retained per daily record. A period with mixed target values does not get a single pass/fail result. Existing v1.3 historical targets already overwritten cannot be reconstructed automatically. The budget forecast is withheld when elapsed-day coverage is incomplete.
- Improved dashboard customization (order and show/hide), focus panel, compact desktop sidebar, keyboard skip link, text-size control, reduced-motion CSS, responsive layouts, and editable table rendering capped at 250 visible records (filter or export all).
- New 18-column Excel template, workbook export (Summary, Campaign data, Plans) and enriched printable reports. XLSX export stores values, not formulas. PDF uses browser print / Save as PDF. Plan reports use each plan's dates.
- IndexedDB compare-and-set revision guard; localStorage fallback with Web Locks when available and stale-revision checks. If conflict is detected, persistence stops and a banner offers backup and reload. Unsaved changes are not automatically merged. Simultaneous fallback writes without Web Locks cannot be guaranteed atomic. Local storage may be cleared by the browser and is not cloud backup.
- Scoped service-worker cache, offline shell fallback, manifest and icons. Real PWA install/offline operation requires browser/hosting validation.

## Retained from 1.3

Daily campaign tracking, separate workspaces, period filters/comparison, channel/funnel analytics, customer acquisition (CAC, AOV, assumption-based CLV), Action Center, monthly budgets, allocation, sensitivity simulator, eight KPI calculator, A/B experiments, content calendar, UTM builder, CSV import/export, backup/restore, theme, learning guide and command search. The interface has 20 main routes in professional mode.

## Data and formulas

Amounts are IDR. Enter unique attributed revenue and unique customer counts; attributed revenue may overlap across sources. Blank optional fields mean unknown, not zero. ROAS = attributed revenue / ad spend. Estimated campaign result = attributed revenue − ad spend − complete non-ad costs. ROI = estimated result / recorded costs. CAC requires complete acquisition cost and new-customer counts. CLV assumes order frequency, lifespan and margin. Break-even ROAS = net revenue / contribution before ads, only for positive contribution. A/B estimates assume independent randomized observations, prespecified metrics and suitable sample size; sample-size calculator assumes equal groups and a two-sided normal approximation; Wilson interval estimates a single proportion. Budget allocation uses bounded proportional redistribution, not a globally optimal or causal forecast.

## QA and limitations

See `TESTING.md`. Local HTTP navigation and real IndexedDB access were blocked by the test environment. Main application interactions were exercised in Chromium using loaded HTML and simulated localStorage. Service-worker logic was simulated; real installed PWA, offline browser behavior, and actual multi-tab IndexedDB transactions remain unverified. GitHub Pages deployment is configured. A formal accessibility/security audit, external ad API integration and real user study have not been performed.
