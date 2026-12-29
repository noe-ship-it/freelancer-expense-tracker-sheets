# Freelancer Expense Tracker & Finance Dashboard (Free Google Sheets Template)

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Google Sheets](https://img.shields.io/badge/Google%20Sheets-Free%20Template-0F9D58.svg)](https://sheets.new)

A clean, zero-cost **Google Sheets template for tracking business expenses, tax-deductible costs, and freelance cashflow**—with zero monthly SaaS fees.

## What's Included (Free Lite Starter)
- [`lite-expense-tracker.csv`](./lite-expense-tracker.csv) — Ready to import into Google Sheets (`File → Import → Upload`) or Excel.
- **Instant KPI Formulas** (paste into row 2 of a `Summary` tab):
  - Total Expenses: `=SUM(Expenses!E2:E)`
  - Tax-Deductible Total: `=SUMIF(Expenses!F2:F, "YES", Expenses!E2:E)`
  - Software Spend: `=SUMIF(Expenses!B2:B, "Software", Expenses!E2:E)`

## Need 1-Click PDF Invoicing & Automatic Overdue Reminders?

This free CSV is the lite companion to **[Freelancer & Agency Finance OS](https://sefirah-digital-studio.noe-am.workers.dev)** (`$29` one-time), which installs via a single Google Apps Script and adds:
- 5 auto-styled tabs (`Dashboard`, `Clients`, `Invoices`, `Expenses`, `Insights_Log`)
- Live Net Profit, Recommended Tax/GST Reserve, and Safe-to-Spend Take-Home KPIs
- **1-Click Google Drive PDF Invoice Generator** from any invoice row
- **Automated Daily 8 AM Closed-Loop Monitor** that flags overdue invoices and logs monthly profit margins automatically

**[Get Freelancer & Agency Finance OS →](https://sefirah-digital-studio.noe-am.workers.dev)**

## FAQ
**Does this work with a free Gmail / Google Sheets account?**
Yes—both the free CSV and the Pro Apps Script run 100% inside a free Google account with zero paid plugins.

**Can I change the currency symbol (USD, INR, EUR, GBP)?**
Yes—format column E in Sheets (or update `CURRENCY_SYMBOL` in the Pro Apps Script config).
