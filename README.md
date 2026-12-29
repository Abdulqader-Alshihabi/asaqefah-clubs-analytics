# Asaqefah Youth Clubs — Financial & Administrative Analytics Platform

**Unified club management, financial intelligence, custody accounting, and daily evaluation analytics replacing fragmented paper records and scattered Excel spreadsheets with a real-time PostgreSQL & Recharts Progressive Web Application.**

> **Showcase Repository Notice:** This public repository contains architectural documentation, data pipeline specifications, and sanitized visual evidence only. Source code and production database credentials are maintained privately to protect organizational operations and minors' privacy.
>
> **Data Privacy & Illustrative Figures Notice:** Every financial figure, chart series, student name, and record shown in the screenshots below is **100% synthetic/illustrative demo data** generated inside an isolated test database for automated auditing. Phone-number fields are additionally blurred, and zero real organizational, financial, or personal records are exposed anywhere in this repository.

---

![React 19](https://img.shields.io/badge/React-19.2-0B1120?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-6.0_Strict-0B1120?style=flat-square&logo=typescript&logoColor=3178C6)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Supabase_RLS-0B1120?style=flat-square&logo=postgresql&logoColor=3FCF8E)
![Recharts](https://img.shields.io/badge/Visual_BI-Recharts_3.10-0B1120?style=flat-square&logo=chartdotjs&logoColor=F59E0B)
![ExcelJS](https://img.shields.io/badge/Reporting-ExcelJS_12--Sheet-0B1120?style=flat-square&logo=microsoftexcel&logoColor=34D399)
![Vitest](https://img.shields.io/badge/Tests-352_Passing_(20_Suites)-0B1120?style=flat-square&logo=vitest&logoColor=6E9F18)
![Lighthouse](https://img.shields.io/badge/Lighthouse_Mobile-98_Perf_|_100_A11y-0B1120?style=flat-square&logo=lighthouse&logoColor=FBBF24)

---

## Table of Contents

1. [Executive Summary & Business Problem](#1-executive-summary--business-problem)
2. [Operational Transformation: Before vs. After](#2-operational-transformation-before-vs-after)
3. [Administrative & Financial Analytics Engine](#3-administrative--financial-analytics-engine)
4. [From Raw Scattered Data to Charts & 12-Sheet Executive Workbooks](#4-from-raw-scattered-data-to-charts--12-sheet-executive-workbooks)
5. [Sanitized Platform Interface Showcase (Illustrative Demo Data)](#5-sanitized-platform-interface-showcase-illustrative-demo-data)
6. [Conflict-Aware Attendance & Daily Student Evaluations](#6-conflict-aware-attendance--daily-student-evaluations)
7. [Multi-Season Governance, Security & Audit Verification](#7-multi-season-governance-security--audit-verification)
8. [System Scale & Technology Stack](#8-system-scale--technology-stack)
9. [Author & Contact](#9-author--contact)

---

## 1. Executive Summary & Business Problem

Running multi-season youth clubs across dozens of students, field trips, supervisors, cash/card tuition collections, and staff petty-cash custodies requires tight administrative and financial visibility. Before this platform was engineered, Asaqefah club operations relied on disconnected manual workflows:

- **Scattered Paper Enrollment & Evaluation Sheets:** Student registrations were collected on paper and re-typed manually into spreadsheets, introducing duplicate profiles, inconsistent Arabic name spellings, and unlinked tuition payments. Daily student evaluations lived on paper forms that could not be aggregated across weeks or seasons.
- **Fragmented, Unstructured Excel Files:** Cash tuition, bank/network card transfers, one-day visitor passes, trip fees, discounts, and staff custodies were tracked across ad-hoc spreadsheets with no unified reconciliation. Calculating net surplus, uncollected receivables, or remaining custody balances required manual cross-checking prone to rounding drift and silent overwrites.
- **Memory-Based Attendance Tracking:** Roll call relied on informal supervisor recall or uncoordinated checklists, causing silent attendance discrepancies and preventing leadership from identifying chronic absenteeism or recording conflicts.
- **Delayed Administrative Decisions:** Without live dashboards or break-even modeling, management lacked real-time visibility into cash flow, missing expense receipts, or whether club and trip pricing covered fixed and variable costs.

**The Solution:** I architected and delivered an end-to-end **Arabic RTL Progressive Web Application (PWA)** backed by **PostgreSQL (Supabase)** with strict Row-Level Security (RLS). The platform converts raw, scattered operational inputs into a single relational source of truth—powering **22 Administrative screens**, **6 Supervisor screens**, interactive **Recharts** financial dashboards, an **interactive Break-Even Budget Simulator**, **diff-preview Excel ingestion**, and **12-sheet auditable ExcelJS executive workbooks** with embedded 2x Retina charts.

---

## 2. Operational Transformation: Before vs. After

![Operational Transformation: Before vs. After](assets/diagrams/diagram-1-paper-to-analytics.png)

| Operational Dimension | Legacy Manual Process | Asaqefah Analytics Platform |
|---|---|---|
| **Enrollment & Fees** | Paper forms re-typed into ad-hoc Excel files with duplicate names and missing fees | Mobile-first public dynamic forms (`/forms/:id`) + **diff-preview Excel ingestion** (`summarizeImport`) showing exact before/after collection deltas prior to saving |
| **Financial Visibility** | Fragmented spreadsheets reconciled manually at end of season | Real-time **Financial & Analytical Center** with 6 KPI scorecards, daily/cumulative Recharts cashflow curves, and exact **integer-halala** (`1/100 SAR`) accounting |
| **Expenses & Custodies** | Unlinked receipts and informal petty-cash handoffs | Dedicated Custodies & Expenses module with **Arabic-normalized entity deduplication**, per-person financial statements, missing-invoice queues, and private signed-URL receipt previews |
| **Attendance & Evaluations** | Memory-based roll calls and paper scoring sheets | Dual-source **conflict-aware attendance engine** (`Admin` vs. `Supervisor`) + offline-resilient daily evaluation drafts (`evaluationDrafts.ts`) + longitudinal score trend charts |
| **Pricing & Budgeting** | Rough mental estimates for seasonal clubs and field trips | Interactive **Break-Even & Pricing Simulator** modeling fixed overheads vs. per-student variable costs across clubs and daily trips |
| **Executive Reporting** | Hours of manual copy-paste formatting per report | One-click **12-sheet styled RTL ExcelJS workbook** with **embedded 2x Retina Canvas charts**, formula-injection sanitization, Word exports, and print-ready PDF summaries |

---

## 3. Administrative & Financial Analytics Engine

The core engineering emphasis of the platform is transforming fragmented administrative and financial records into clear, decision-ready telemetry for leadership.

![Administrative & Financial Analytics Engine](assets/diagrams/diagram-2-financial-admin-analytics.png)

### Key Financial & Analytical Capabilities

1. **Six Real-Time Executive Financial KPIs (`FinancialKpis`)**
   - **Net Actual Surplus & Profit Margin (%):** Total collected revenue minus total expenses across clubs, one-day passes, and trips.
   - **Total Collected Revenue:** Unified top-line collections segmented cleanly into seasonal club subscriptions vs. trip revenues.
   - **Total Expenses & Cost Ratio:** Aggregated club and trip expenditures alongside total invoice count and expense-to-income percentage.
   - **Payment Channel Mix (Cash vs. Network Card):** Exact percentage split and riyal totals across physical cash vs. point-of-sale/bank card payments to verify cash-on-hand (`netCashOnHand = grandTotalCash - cashRevenueSpentTotal`).
   - **Uncollected Receivables & Collection Rate (%):** Real-time aging of unpaid balances and partial payments (`registrationDue`), ensuring free/waived students stay accurately at `0` without distorting expected receivables.
   - **Custodies & Discounts Ledger:** Tracks remaining custody balances (`custodiesTotal - custodySpent`) alongside fixed and percentage tuition waivers.

2. **Interactive Recharts Telemetry (`CashFlowCard`, `DonutCards`, `StageRevenueCard`, `TripsRevenueCard`)**
   - **Unified Cashflow Timeline:** Toggle instantaneously between **Daily** and **Cumulative** views and filter by **Combined**, **Revenue Only**, or **Expenses Only** to spot cash inflows, peak collection days, and spending spikes at a glance.
   - **Distribution & Segmentation Charts:** Donut breakdowns of revenue sources and expense categories, plus per-stage revenue/headcount analytics and per-trip profit-and-loss cards.
   - **Longitudinal Student Analytics (`StudentEvaluationChart`):** Converts daily supervisor evaluations into multi-week trajectory charts per student and cohort.

3. **Custody Controls & Arabic-Normalized Entity Deduplication (`expensesAnalytics.ts`)**
   - Staff names entered with inconsistent spacing or Arabic alef orthographic variants (bare alef, hamza-above/below, and madda) are automatically unified via `normalizeArabicText` and `personMatchKey`, consolidating scattered custody disbursements and expense claims into a single auditable **Per-Person Financial Statement** (`PersonStatementModal`).
   - Automatically flags open vs. settled custodies, unlinked expenses, mismatches, and missing receipt photos (`?invoice=missing`).

4. **Program Break-Even & Budget Simulator (`BudgetSimulatorPage`)**
   - Enables administrators to model fixed operational costs (venue, equipment, staff) and variable per-student costs (meals, materials, transport) before launching a club season or trip, computing break-even headcount and target margins immediately.

5. **Proactive Administrative Attention Queue (`useAttention` + `AttentionCard`)**
   - Surfaces unresolved operational bottlenecks automatically on the `/admin` dashboard: unpaid registrations, pending public form submissions, expenses lacking receipt images, and admin-vs-supervisor attendance conflicts.

---

## 4. From Raw Scattered Data to Charts & 12-Sheet Executive Workbooks

One of the hardest problems in transitioning an organization off legacy spreadsheets is preventing bad raw rows from silently corrupting financial dashboards—and giving leadership board-ready outputs they can archive and audit offline.

![Raw Data Transformation & 12-Sheet Executive Reporting Pipeline](assets/diagrams/diagram-3-raw-data-to-charts-pipeline.png)

### Four-Stage Data Transformation Pipeline

1. **Validated Ingestion with Diff-Preview (`registrationExcel.ts`, `registrationMoney.ts`, `tripExcelImport.ts`)**
   - Before committing any legacy Excel upload, `summarizeImport()` computes and displays an exact pre-write diff: rows added, rows updated, `collectedBefore` vs. `collectedAfter`, individual payment deltas (`moneyChanges`), and tuition price changes (`priceChanges`).
   - `validateRegistrationMoney()` rejects negative values, blocks discounts exceeding 100% or base tuition, and preserves existing Cash vs. Network payment splits without silent overwrites.

2. **Exact Integer-Halala Accounting & Undated-Record Reconciliation (`tripFinance.ts`, `financialsExport.ts`)**
   - All financial summations convert riyal amounts into **integer halalas (`amount * 100`)** via `toHalalas()` before aggregating and converting back via `toMoney()`, eliminating IEEE-754 floating-point drift across thousands of rows.
   - `buildFinancialExportModel()` explicitly calculates `undatedIncome`, `undatedCash`, `undatedCard`, and `undatedExpenses` so dated timeline charts and grand executive totals always reconcile to **0.00 SAR variance**.

3. **2x Retina HTML5 Canvas Chart Rendering (`excelCharts.ts`)**
   - Generates crisp, high-DPI (`2x` Retina) RTL PNG charts in the browser (`renderDonutChartPng`, `renderDailyBarChartPng`, `renderHorizontalBarChartPng`) and embeds them directly into a dedicated **Charts Dashboard** sheet inside the exported Excel workbook.

4. **12-Sheet Styled Executive ExcelJS Workbook & Security Sanitization (`styledExcel.ts`, `safeExport.ts`)**
   - Dynamically code-split (`exceljs`, `docx`, `file-saver` load strictly on demand so initial page loads stay fast).
   - Exports **12 reconciled worksheets**: Charts Dashboard (embedded PNGs), "Where Is the Money?" Liquidity Audit, Executive P&L Summary, Daily & Cumulative Cashflow, Paid Students Ledger, Receivables Aging, Stage Revenue Split, Trips P&L Summary, Trip Participants, Itemized Expense Ledger, Expense Categories, and Per-Person Custody Statements.
   - Every exported cell passes through `sanitizeSpreadsheetRows()` to neutralize spreadsheet formula injection (`=`, `+`, `-`, `@`), and every print-ready PDF/HTML report escapes all dynamic values via `escapeHtml()`.

---

## 5. Sanitized Platform Interface Showcase (Illustrative Demo Data)

> **Reminder:** All monetary figures, student names, and statistics visible below are **synthetic test records** from an isolated audit environment (`Test Admin`). Phone-number fields have been masked with Gaussian blur. Zero real organizational or personal data is shown.

### Financial & Analytical Center (Desktop Executive View)

Unified command center displaying the 6 real-time financial KPI scorecards (Net Surplus & Margin %, Collected Revenue, Total Expenses & Invoice Count, Cash vs. Network Channel Split, Uncollected Receivables & Collection Rate, Custody & Discounts Balance) directly above the interactive Recharts Daily/Cumulative Cashflow curve.

![Financial & Analytical Center — Illustrative Demo Data](assets/screenshots/01-financial-analytics-center.png)

### Operational, Budgeting & Field Workflows (Mobile-First PWA Views)

<table>
  <tr>
    <td align="center" width="25%">
      <strong>Break-Even Budget Simulator</strong><br><br>
      <img src="assets/screenshots/02-budget-breakeven-simulator.png" alt="Break-Even Budget Simulator" width="210" /><br>
      <sub>Interactive fixed &amp; per-student cost calculator for seasonal clubs and field trips.</sub>
    </td>
    <td align="center" width="25%">
      <strong>Daily Evaluation Workspace</strong><br><br>
      <img src="assets/screenshots/03-daily-evaluations-workspace.png" alt="Daily Evaluation Workspace" width="210" /><br>
      <sub>Replaces paper sheets &amp; memory-based tracking with draft-safe daily scoring.</sub>
    </td>
    <td align="center" width="25%">
      <strong>Unified Student Registry</strong><br><br>
      <img src="assets/screenshots/04-student-registry-filters.png" alt="Unified Student Registry" width="210" /><br>
      <sub>Multi-criteria filters (stage, payment, supervisor, allergies) linked directly to financial ledgers.</sub>
    </td>
    <td align="center" width="25%">
      <strong>Public Registration Form</strong><br><br>
      <img src="assets/screenshots/05-public-registration-form.png" alt="Public Registration Form" width="210" /><br>
      <sub>Mobile-optimized public enrollment form feeding directly into the admin approval queue.</sub>
    </td>
  </tr>
</table>

---

## 6. Conflict-Aware Attendance & Daily Student Evaluations

Replacing memory-based attendance and paper evaluation sheets required strict deterministic rules enforced by automated unit tests (`attendanceInsights.test.ts`):

- **Dual-Source Attendance Resolution:** Attendance can be entered centrally by Administration (`eval_attendance`) and indirectly inside a Supervisor's daily evaluation (`eval_student_evaluations.attendance`). Administration records always take precedence; supervisor evaluations automatically fill unrecorded gaps.
- **Explicit Conflict Flagging:** Whenever Administration and a Supervisor disagree on the same student and date, the engine flags an explicit `conflict` indicator rather than silently overwriting either record.
- **No False Absences:** A student with no mark recorded by either role on a given day is strictly classified as `unrecorded`—never inflated into an absence count—preserving accurate attendance KPIs and absentee rankings.
- **Offline-Resilient Evaluation Drafts (`evaluationDrafts.ts`):** Supervisors scoring cohorts on mobile devices in the field retain conflict-aware local drafts so intermittent connectivity never wipes out daily progress.

---

## 7. Multi-Season Governance, Security & Audit Verification

![Multi-Season Isolation, Hardened RBAC & Verified Audit Proof](assets/diagrams/diagram-4-security-audit-performance.png)

### Architectural Safeguards

- **Automatic Multi-Season Isolation (`seasonScope.ts`):** A custom `seasonScopedFetch` interceptor injects `season_id=eq.<seasonId>` automatically across all **12 season-scoped tables** (`eval_registrations`, `eval_expenses`, `eval_custodies`, `eval_trips`, `eval_attendance`, `eval_student_evaluations`, etc.). Switching to a historical season activates **Read-Only Archive Mode**, blocking every mutating REST, Storage, and non-whitelisted RPC call with HTTP `403 SEASON_READ_ONLY`.
- **Database-Level Security & Migration Discipline:** **12+ ordered SQL migrations** (`00000`–`00012`) with companion `_verify.sql` and `_rollback.sql` scripts enforce PostgreSQL Row-Level Security across `admin` and `supervisor` roles, anonymous public form boundaries, and authenticated `expense_invoices` storage access.
- **Scale & Timezone Invariants:** Deterministic `fetchAllPages()` pagination (ordered by `id`) bypasses PostgREST's default 1,000-row cap across all analytical aggregations, while `getRiyadhDateString()` locks all business dates strictly to `Asia/Riyadh` (`UTC+3`) to eliminate midnight UTC date-shift bugs.
- **Hardened HTTP & Privacy Headers (`vercel.json`):** Strict `Content-Security-Policy` (self-hosted fonts, zero external script origins, `frame-ancestors 'none'`), HSTS, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, and `X-Robots-Tag: noindex, nofollow`.

### Independent Audit & Verified Performance Benchmarks

Verified during a comprehensive security, functional, accessibility, and performance audit (`2026-12-26`):

| Verification Gate | Verified Result |
|---|---|
| **Automated Unit & Invariant Test Suite** | **352 passing Vitest tests** across **20 test files** (domain accounting, attendance conflict resolution, RBAC/RLS invariants, export safety, and accessibility) |
| **Full-Stack Audit Checks** | **105 automated audit checks passed**; **22 confirmed defects resolved** (including 100% of Critical findings and 8/8 critical user journeys) |
| **Mobile Registration Performance (4G)** | Largest Contentful Paint (LCP) cut from **6.0s to 2.2s**; transfer payload reduced **65.5%** (`1.08 MB` to `373 KB`); Lighthouse Performance **76 -> 98** |
| **Accessibility & Mobile Ergonomics** | **100 Lighthouse Accessibility**; **0** serious/critical a11y violations; **0** sub-24px touch targets across **34 routes** (reduced from 149); **0** contrast failures across **3,189 text runs** |

---

## 8. System Scale & Technology Stack

| Layer | Technologies & Implementation Details |
|---|---|
| **Frontend & PWA** | React 19.2, TypeScript 6.0 (strict `tsc -b`), React Router 7.18, Vite 8.3, `vite-plugin-pwa` 2.0 (auto-updating service worker), Self-Hosted IBM Plex Sans Arabic |
| **Visual Analytics & BI** | Recharts 3.10 (Daily/Cumulative Cashflow, Revenue/Expense Donuts, Stage & Trip Analytics, Longitudinal Student Score Trends), HTML5 Canvas 2x Retina Chart Renderer |
| **Data Ingestion & Exports** | `exceljs` 4.4 (12-sheet executive workbooks with embedded PNG charts), `xlsx` 0.20.3, `papaparse` 5.7, `docx` 9.7, Print-Ready RTL HTML/PDF Generator (`staffAttendancePdf.ts`), JSON Backup/Restore |
| **Database & Security** | Supabase PostgreSQL (`@supabase/supabase-js` 2.117), Row-Level Security (RLS), Private Invoice Storage Bucket with Signed/Blob Previews, 12+ Versioned SQL Migrations |
| **Quality & Deployment** | Vitest 5.1 (352 unit & static invariant tests), Oxlint 1.81, Vercel Deployment with strict CSP/HSTS headers |

---

## 9. Author & Contact

**Abdulqader Alshihabi**
B.S. Computer Science (GPA 4.63 / 5.00, Second Class Honors) — Islamic University of Madinah

- **Portfolio:** [abdulqader-alshihabi.github.io](https://abdulqader-alshihabi.github.io/)
- **LinkedIn:** [linkedin.com/in/abdulqader-alshihabi-859b19260](https://www.linkedin.com/in/abdulqader-alshihabi-859b19260/)
- **GitHub:** [github.com/Abdulqader-Alshihabi](https://github.com/Abdulqader-Alshihabi)
- **Email:** [abdulqader.moh.2003@gmail.com](mailto:abdulqader.moh.2003@gmail.com)
