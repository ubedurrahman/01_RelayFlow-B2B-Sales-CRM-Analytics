# 📊 RelayFlow B2B Sales & CRM Pipeline Analytics

**Author:** Md Ubed Ur Rahman  
**Stack:** SQL Server (T-SQL) • Power BI (DAX & Star Schema) • Excel  

![RelayFlow B2B Sales CRM Analytics Dashboard](01_Executive%20overview%20screenshot.png)

---

## 🎯 Project Overview
**RelayFlow** is a B2B workflow automation and enterprise SaaS provider selling mid-market software subscriptions (`$15K–$88K` ACV) to **FinTech, Healthcare, Logistics, E-Commerce, and Manufacturing** clients across **India, UAE/GCC, and Europe**. 

This end-to-end CRM analytics solution diagnoses **funnel drop-offs**, **lead channel ROI**, and **weighted pipeline coverage** across **108 enterprise deals** and **5 regional account executives**.

---

## 📌 Executive KPI Snapshot

| Metric | Value | Key Takeaway |
| :--- | :--- | :--- |
| **Total Won Revenue** | **$2,479,000** | Generated across **47** closed-won enterprise deals |
| **Overall Win Rate** | **67.1%** | `47 Won` vs. `23 Lost` (excludes `38` active open deals) |
| **Open / Weighted Pipeline** | **$1.88M / $761.8K** | Probability-weighted forecast across 5 active stages |
| **Lead-to-Won Conversion** | **43.5%** | Steepest drop-off occurs from **Proposal (`82`) → Negotiation (`52`)** |
| **Avg. Sales Cycle** | **49.7 Days** | **FinTech** drives highest revenue; **Healthcare** has longest cycles |

---

## 🔍 Key Findings & Business Actions

* **Channel ROI:** **Inbound Website** and **Partner Referrals** each generated **$1.0M+** with top win rates, while **Cold Email** produced the lowest conversions. → *Action: Reallocate SDR effort from cold outreach to partner & inbound programs.*
* **Primary Loss Driver:** **`No Decision / Ghosted` (`34.8%`)** caused over a third of all losses, concentrated after the `Proposal` stage. → *Action: Require economic buyer sign-off before issuing proposals.*
* **Sales Team Performance:** **Aarav Mehta (`152.0%`)**, **Zoya Khan (`149.0%`)**, and **Neha Verma (`137.1%`)** exceeded quota, while **Rohan Desai (`21.3%`)** lagged. → *Action: Pair underperforming reps with top closers for qualification coaching.*

---

## 🛠️ Technical Implementation
1. **SQL Server Star Schema:** Normalized raw CRM logs into `Fact_Deals`, `Dim_Salespeople`, and `Dim_FunnelStages` with strict `INT`/`DATE` casting and Primary/Foreign Keys.
2. **T-SQL Analytics (`RelayFlow_B2B_Sales_CRM_Analytics_sql_query.sql`):** Used CTEs and Window Functions (`FIRST_VALUE`, `LAG`, `RANK`) to calculate cumulative funnel progression, weighted pipeline, and rep rankings.
3. **Power BI & DAX (`RelayFlow_B2B_Sales_CRM_Analytics_PowerBI.pbix`):** Built a dedicated `_Measures` table (`CALCULATE`, `SUMX`, `SWITCH`, `DATEDIFF`, `REMOVEFILTERS`) with interactive **Industry**, **Region**, and **Lead Source** slicers.

---

## 📂 Repository Files
* `01_Executive overview screenshot.png` — Dashboard preview
* `Pdf_RelayFlow_B2B_Sales_CRM_Analytics_PowerBI.pdf` — Exported PDF report
* `RelayFlow_B2B_Sales_CRM_Analytics_PowerBI.pbix` — Interactive Power BI model & visuals
* `RelayFlow_B2B_Sales_CRM_Analytics_sql_query.sql` — Complete T-SQL analysis queries
* `RelayFlow_B2B_Sales_CRM_Analytics_Excel.xlsx` — Source CRM dataset



## 📜 License & Usage
© 2026 **Md Ubed Ur Rahman**. All rights reserved. Shared for portfolio and recruiter evaluation purposes.

