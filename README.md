# Maseer (مسير) — Demo Prototype

Interactive demo prototype of **Maseer**, a workforce & payroll management platform for establishments in Saudi Arabia and the Gulf (construction, cleaning, hospitality, retail).

> **Demo only.** All data is fictional demo data. Nothing is saved — edits live only in the browser session. No real integration with Qiwa, Muqeem, GOSI or Mudad; the prototype generates/checks payroll (WPS) files and expiry alerts only.

## Try it

Open the deployed site and log in with password **`1234`** for any demo account:

| Role | Demo user |
|---|---|
| Owner | Ahmed Al-Malki |
| HR Manager | Sara Al-Otaibi |
| Accountant | Khaled Al-Sharif |
| Branch Supervisor | Mohamed Abdelrahman Ali |

Demo company: supermarket chain **أسواق النخبة** (Al-Nakheel Markets) — Al-Narjis, Al-Malaz, Main Branch. The platform itself is for any commercial establishment; the supermarket is only the demo example.

## What's inside

- Dashboard with role-gated KPI cards (workers, expiring documents, fines, November payroll)
- Workers, expiry radar (iqama, passport, health certificate, insurance), payroll + WPS CSV export
- End-of-service calculator, commissions with owner approval, salary editing with history
- Light/dark mode, Arabic RTL, mobile-friendly

## Brand

Identity from `assets/logo/` (MASEER Brand Kit): emerald `#0E7C5B`, navy `#0B2B3A`, gold `#C9A227`. Font: Readex Pro (bundled in the app). See `assets/tokens.json`.

## Files

- `index.html` — the complete self-contained demo app (all assets inlined)
- `assets/logo/` — official logo SVGs from the brand kit
- `assets/tokens.json` — brand colour tokens
