# 📊 RelayFlow B2B Sales Funnel & CRM Pipeline Analytics

**Author:** Md Ubed Ur Rahman  
**Tools & Technologies:** Microsoft SQL Server (T-SQL) • Power BI Desktop (DAX & Star Schema) • Microsoft Excel  

![RelayFlow B2B Sales CRM Analytics Dashboard](01_Executive%20overview%20screenshot.png)

---

## 🏢 About RelayFlow & Business Objective
**RelayFlow** is a B2B workflow automation and enterprise SaaS company selling mid-market software subscriptions (`$15K–$88K` annual contract value) across **UAE / GCC, India, and Europe** to clients in **FinTech, Healthcare, Logistics, E-Commerce, and Manufacturing**.

### The Business Challenge
Sales leadership lacked visibility into three critical revenue questions:
1. **Funnel Bottlenecks:** At which stage do high-value enterprise deals stall or drop off?
2. **Channel ROI:** Which lead acquisition channels generate closed-won revenue versus wasted SDR outbound effort?
3. **Forecast Accuracy:** Does the active open pipeline provide enough weighted coverage to meet regional sales quotas?

This end-to-end solution transforms raw CRM opportunity logs into a normalized **SQL Server star-schema data warehouse** and an **interactive Power BI executive dashboard** built for Sales VPs and Revenue Operations teams.

---

## 📌 Executive KPI Snapshot

| Metric | Result | Business Context |
| :--- | :--- | :--- |
| **Total Won Revenue** | **$2,479,000** | Generated across **47** closed-won enterprise deals |
| **Overall Win Rate** | **67.1%** | `47 Won` out of `70 Closed` deals (`38` active deals excluded) |
| **Open / Weighted Pipeline** | **$1,884,000 / $761,750** | Probability-weighted revenue forecast across 5 active stages |
| **Lead-to-Won Conversion** | **43.5%** | `47` of `108` total leads won; steepest drop at **Proposal → Negotiation** |
| **Average Sales Cycle** | **49.7 Days** | **FinTech** drives highest revenue; **Healthcare** takes longest due to compliance |

---

## 🔍 Key Analytical Findings

* **Strong Commercial Baseline:** Closed deals achieved a **67.1% overall win rate** (`47 Won` vs. `23 Lost`), generating **$2,479,000** with a **49.7-day** average sales cycle.
* **Healthy Active Pipeline Coverage:** **38 open deals** represent **$1,884,000** in raw pipeline and **$761,750** in probability-weighted forecast revenue.
* **Funnel Drop-Off Bottlenecks:** Out of **108 total leads**, **43.5% (`47 deals`)** converted to `Won`, with the sharpest stage-to-stage drop occurring between **Proposal (`82 deals`)** and **Negotiation (`52 deals`)**.
* **Channel ROI Disparity:** **Inbound Website** and **Partner Referrals** generated over **$1.0M+ each** with superior win rates, whereas **Cold Email** produced the lowest conversion rates and highest ghosting volume.
* **Top Performers & Vertical Drivers:** **FinTech** led all industries in total revenue, while **Aarav Mehta (`152.0%` quota)**, **Zoya Khan (`149.0%` quota, UAE/GCC)**, and **Neha Verma (`137.1%` quota, Europe)** significantly exceeded targets.
* **Primary Loss Driver:** **`No Decision / Ghosted` (`34.78%` of lost deals)** was the #1 deal killer, followed by **Competitor Chosen (`26.09%`)** and **Price / Budget (`26.09%`)**.

---

## 💡 Strategic Business Recommendations

1. **Reallocate SDR Outbound Spend:** Shift outbound sales resources away from low-converting **Cold Email** campaigns toward **Partner Referral** incentives and high-intent **Inbound** lead capture.
2. **Enforce Proposal Stage-Gate Criteria:** Require documented economic buyer sign-off before advancing deals from `Proposal` to `Negotiation` to cut **`No Decision / Ghosted` (`34.8%`)** losses in half.
3. **Replicate Top-Rep Playbooks:** Pair **Rohan Desai (`21.3%` quota attainment)** with top performers **Zoya Khan** and **Aarav Mehta** for deal-qualification coaching and objection handling.

---

## 🛠️ Technical Architecture & Implementation

1. **Relational Data Modeling (`SQL Server`):**
   * Standardized **108 B2B CRM deals** (`Fact_Deals`) with strict `INT`, `DATE`, and `VARCHAR` data types.
   * Enforced referential integrity using **Primary and Foreign Keys** linking `Fact_Deals` to `Dim_Salespeople` (5 account executives across **UAE / GCC, India, and Europe**) and `Dim_FunnelStages` (7 ordered stages from `Lead` to `Won`/`Lost`).
2. **Advanced T-SQL Analysis (`RelayFlow_B2B_Sales_CRM_Analytics_sql_query.sql`):**
   * Engineered Common Table Expressions (`CTE`) and Window Functions (`FIRST_VALUE`, `LAG`, `RANK`) to calculate cumulative funnel progression, stage-to-stage conversion rates, weighted pipeline forecasts, and rep quota attainment.
3. **Interactive Power BI & DAX (`RelayFlow_B2B_Sales_CRM_Analytics_PowerBI.pbix`):**
   * Built a dedicated `_Measures` table (`CALCULATE`, `SUMX`, `SWITCH`, `DATEDIFF`, `REMOVEFILTERS`) with dynamic **Industry**, **Region**, and **Lead Source** slicers on a single executive view.

---

## 🗂️ Repository Files & How to Reproduce

| File Name | Description |
| :--- | :--- |
| `01_Executive overview screenshot.png` | High-resolution preview of the Executive Overview Power BI dashboard |
| `Pdf_RelayFlow_B2B_Sales_CRM_Analytics_PowerBI.pdf` | Exported PDF version of the report for quick recruiter viewing |
| `RelayFlow_B2B_Sales_CRM_Analytics_PowerBI.pbix` | Interactive Power BI Desktop file with custom DAX measures & star schema |
| `RelayFlow_B2B_Sales_CRM_Analytics_sql_query.sql` | Complete T-SQL script covering funnel conversion, pipeline valuation, rep ranking & loss analysis |
| `RelayFlow_B2B_Sales_CRM_Analytics_Excel.xlsx` | Source B2B CRM dataset (108 deals, 5 sales reps, 7 ordered funnel stages) |

### Quick Reproduction Steps
1. Import `RelayFlow_B2B_Sales_CRM_Analytics_Excel.xlsx` into **SQL Server Management Studio (SSMS)**.
2. Run `RelayFlow_B2B_Sales_CRM_Analytics_sql_query.sql` to reproduce all funnel conversion, pipeline valuation, rep ranking, and loss root-cause queries.
3. Open `RelayFlow_B2B_Sales_CRM_Analytics_PowerBI.pbix` in **Power BI Desktop** (or view `Pdf_RelayFlow_B2B_Sales_CRM_Analytics_PowerBI.pdf` directly in GitHub).

---

## 📜 License & Usage
© 2026 **Md Ubed Ur Rahman**. All rights reserved. Shared for portfolio and recruiter evaluation purposes.


