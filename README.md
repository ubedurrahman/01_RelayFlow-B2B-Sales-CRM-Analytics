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
🏗️ Star Schema Data Model & Row-Level Security (RLS)


1. Star Schema Architecture

To ensure fast DAX evaluation and unambiguous filter propagation, the semantic model follows a clean Star Schema design:
• Fact Table (Fact_Deals): Central transaction table capturing deal values, creation/close dates, lead sources, industries, and loss reasons.
• Dimension Tables (Dim_Salespeople, Dim_FunnelStages): Connected via one-to-many (1:*), single-direction relationships (Dim ➔ Fact) to slice pipeline metrics cleanly.
• Dedicated Measures Table (_measures): Centralizes all custom DAX KPIs (Total Won Revenue, Open Pipeline, Weighted Pipeline, Win Rate %, Avg Sales Cycle Days, and Quota Attainment %).

2. Enterprise Data Governance & Row-Level Security (RLS)

To enforce territory-level access control (PL-300 standard) without duplicating reports, Row-Level Security (RLS) was configured on the Dim_Salespeople dimension table so regional managers only access their authorized sales team's data:
• Role Configured: UAE_GCC_Manager
• DAX Security Filter (Dim_Salespeople):dax
[Salesperson_Name] IN { "Zoya Khan", "Rohan Desai" }
Use code with caution.
• Filter Propagation: Securing Dim_Salespeople automatically propagates down the one-to-many relationship to Fact_Deals, dynamically restricting all dashboard visuals and KPIs ($8,26,000 Total Won Revenue, 62.5% Win Rate, 93.9% Quota Attainment) to the UAE/GCC sales team.
• Validation: Tested and verified in Power BI Desktop using Modeling ➔ View as (UAE_GCC_Manager).

---
⚡ Performance Optimization & Incremental Refresh (PL-300 Standard)


1. Partition-Based Incremental Refresh (Fact_Deals)

To scale data ingestion for high-volume CRM pipelines without reloading historical records on every refresh, Incremental Refresh was configured using Power Query RangeStart and RangeEnd (Date/Time) parameters with native SQL Query Folding enabled:
• Historical Archive Partition: Retains 2 Years of historical deal data (1/1/2024 to 11/12/2026).
• Active Incremental Window: Refreshes only the most recent 7 Days of pipeline activity (12/12/2026 to 18/12/2026), significantly cutting refresh duration and database load.

2. Visual & DAX Query Benchmarking (Performance Analyzer)

Report rendering speed and DAX measure efficiency were audited using Power BI’s built-in Performance Analyzer:
• Every dashboard visual—including the Funnel Deals Reached by Stage (337 ms), Total Won Revenue by Industry (335 ms), Lead Source Combo Chart (333 ms), KPI Cards (337 ms), and Salesperson Performance Matrix (395 ms)—renders in under 0.5 seconds (<500 ms).

---

## 📜 License & Usage
© 2026 **Md Ubed Ur Rahman**. All rights reserved. Shared for portfolio and recruiter evaluation purposes.


