# End-to-End Business Analysis Portfolio (Excel, BI Reporting)

An end-to-end **Business Analysis & Business Intelligence portfolio** built with **Microsoft Excel**, **Power BI** to audit operational and HRIS records, build scalable reporting models, and translate raw workforce and commercial datasets into executive decisions.

<p align="center">
  <img src="excel_hr_case/ss_hr_dashboard.png" alt="Zenco Corp HR & Workplace Analytics Dashboard" width="850">
</p>

<p align="center">
  👉 <a href="https://andreibat97.github.io/Excel-PowerBI-BusinessDashboards/excel_hr_case/hr_dashboard.html" target="_blank"><strong>Interactive Dashboard (HR - html dashboard)</strong></a>
</p>

<p align="center">
  <img src="excel_files/excel_dashboard3.png" alt="Zenco Corp HR & Workplace Analytics Dashboard" width="850">
</p>

<p align="center">
  👉 <a href="https://onedrive.live.com/personal/a21b75b214ad0a8c/_layouts/15/Doc.aspx?sourcedoc=%7BD8DA0CB5-A018-4ABB-9A29-00A8C157CD72%7D&file=BusinessDashboard3.xlsx&action=default&mobileredirect=true" target="_blank"><strong>Interactive Excel Dashboard </strong></a>
</p>

</p>

## Business Problem
Organizations frequently depend on fragmented spreadsheets containing hidden data-entry anomalies, truncated fields, and static reporting tables that obscure operational and people-related risks. Across four progressive business deliverables, this portfolio answers three core business questions:
1. **HRIS Data Integrity & Audit Readiness:** How can messy employee directories (`Zenco Corp`, 205 records) be systematically cleaned, deduplicated, and standardized before executive aggregation?
2. **Workforce Structure & Succession Risk:** Where do contract imbalances (`Full-Time` vs. `Part-Time`), long-tenure concentration, and physical office occupancy (`Floor × Wing`) create operational bottlenecks for HR and Facilities?
3. **Commercial & Operational BI Reporting:** How can recurring business performance metrics be modeled across **Excel** and **Power BI** to replace manual reporting with interactive, decision-ready dashboards?

## Repository Structure
- `excel_files/`: Multi-domain business analysis and reporting workbooks (`BusinessDashboard1.xlsx`, `BusinessDashboard2.xlsx`, `BusinessDashboard3.xlsx`).
- `excel_hr_case/`: Flagship HR data cleaning workbook (`hr_dataset.xlsx`) and zero-backend interactive People Analytics dashboard (`hr_dashboard.html`).
- `powerbi_files/`: Enterprise Business Intelligence report featuring Power Query ETL, relational data modeling, and DAX measures (`BusinessDashboard4.pbix`).
- `LICENSE`: Repository usage license.
- `README.md`: Project documentation and analytical methodology.

---

## Tech Stack & Skills Demonstrated
- **Data Cleaning & HRIS Auditing (Excel):** Whitespace trimming, delimiter string parsing, truncated extension recovery, primary key (`Emp ID`) validation, duplicate email collision detection, and decimal tenure standardization.
- **Business Analysis & Modeling (Excel):** Structured tables, dynamic lookup formulas, multi-sheet aggregation, variance/trend analysis, pivot architecture, and executive KPI summary design (`BusinessDashboard1.xlsx` – `BusinessDashboard3.xlsx`).
- **Enterprise BI & Data Modeling (Power BI):** Power Query transformations, star-schema relationships, DAX calculated measures, and interactive cross-filtering visuals (`BusinessDashboard4.pbix`).
- **People Analytics & Statistical Validation (HTML / JS / Chart.js):** Two-proportion $z$-tests (95% confidence threshold), cohort segmentation, interactive `Floor × Wing` heatmaps, and dynamic executive storytelling (`hr_dashboard.html`).

---

## Data Pipeline & Methodology

1. **Multi-Domain Business Reporting (`excel_files/BusinessDashboard1.xlsx` – `BusinessDashboard3.xlsx`):**
   - Built progressive Excel analytical models covering core KPI tracking, period-over-period trend and variance analysis, and executive summary dashboards with dynamic slicers and conditional formatting.
2. **Enterprise Power BI Architecture (`powerbi_files/BusinessDashboard4.pbix`):**
   - Transformed raw business tables via Power Query, modeled relational dimensions and facts, and engineered DAX measures to deliver interactive executive filtering across key business drivers.
3. **HRIS Data Cleaning & Quality Audit (`excel_hr_case/hr_dataset.xlsx`):**
   - Parsed composite location strings (e.g., `02-NorthEast-2349  `) into clean **Floor**, **Wing** (`NorthEast` standardized to `North`), and **4-Digit Extension** columns.
   - Flagged and recovered source extensions silently truncated to 2–3 digits (e.g., `49` $\rightarrow$ `2349`) by cross-referencing location codes.
   - Verified `Emp ID` uniqueness while flagging shared/duplicate email addresses posing security and communication risks for HR and IT, and computed exact decimal tenure ($\text{Days} / 365.25$) from `Date of Hire`.

---

## Key Insights & Recommendations
- **Succession & Knowledge-Retention Risk:** Over half of Zenco Corp's active workforce sits in the **10+ years** tenure bracket compared to recent hires (<2 years), signaling that HR leadership should prioritize **succession planning, leadership bench strength, and structured knowledge transfer** alongside routine onboarding.
- **Contract Mix & Service-Critical Coverage:** Evaluating **Full-Time (`F`) vs. Part-Time (`P`)** ratios across departments—validated with two-proportion $z$-tests ($n \ge 8$)—highlights where part-time concentration in operational teams (such as **Customer Service** and **IT**) requires shift-coverage monitoring.
- **Physical Workspace & HRIS Governance:** Occupancy density varies significantly across floors (with highest concentration on **Floor 2**), providing Facilities and HR with concrete headcount baselines to align desk capacity, while resolving flagged shared emails strengthens internal HRIS data hygiene.

---

## How to Reproduce
1. Open the workbooks in `excel_files/` (`BusinessDashboard1.xlsx`, `BusinessDashboard2.xlsx`, `BusinessDashboard3.xlsx`) in Microsoft Excel or via the link in description to review the structured tables, formulas, and KPI dashboards.
2. Open `powerbi_files/BusinessDashboard4.pbix` in **Power BI Desktop** to inspect the Power Query ETL steps, relational data model, DAX measures, and report visuals.
3. Open `excel_hr_case/hr_dataset.xlsx` in Excel to review the raw and cleaned HRIS records, and open `excel_hr_case/hr_dashboard.html` directly in any web browser (or via GitHub Pages) to interact with the live People Analytics dashboard.
