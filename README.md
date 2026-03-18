# 📊 CRM & Sales Pipeline Analysis

> An end-to-end Excel analytics project analyzing a B2B SaaS sales pipeline — covering funnel performance, lead distribution, agent productivity, revenue forecasting, and lost opportunity diagnosis.

---

## 📌 Project Overview

This project analyzes **3,000 B2B sales leads** from a CRM system for a SaaS company operating across multiple European markets. The goal is to provide actionable insights across the full sales lifecycle — from lead acquisition to deal closure — to support data-driven decisions in sales strategy, resource allocation, and revenue planning.

---

## 🗂️ Dataset

| Attribute | Detail |
|---|---|
| **Source** | Simulated CRM export |
| **Records** | 3,000 leads |
| **Fields** | 19 columns |
| **Time Period** | 2024 – 2025 |
| **Product** | SaaS |
| **Markets** | Europe (Netherlands, Germany, Spain, Italy, Belgium, Austria, and more) |

**Key fields include:**
`Organization` · `Country` · `Industry` · `Organization Size` · `Sales Owner` · `Lead Acquisition Date` · `Product` · `Status` · `Stage` · `Deal Value ($)` · `Probability (%)` · `Expected Close Date` · `Actual Close Date`

---

## 🔍 Analysis Modules

The workbook is structured into **5 analytical sheets**, each addressing a distinct business question:

### 1. 🔻 Funnel Analysis
Tracks lead progression through the full sales pipeline.

- **Total Leads:** 3,000 → **Customers:** 348 (conversion rate: **11.6%**)
- Major drop-off occurs at the **Qualified → Sales Accepted** stage (77.2% drop-off)
- Churned customers account for 5.9% of all leads, signaling retention risk

### 2. 🌍 Lead Distribution
Breaks down pipeline performance by **country** and **industry**.

- Identified top-performing markets and industries by lead volume, total deal value, and average deal size
- Supports geographic expansion and industry targeting decisions

### 3. 👤 Agent Performance
Scorecard analysis for each sales agent.

| Metric | Description |
|---|---|
| Win Rate | Deals won vs. total closed deals |
| Conversion Rate | Leads converted to customers |
| Avg Deal Value ($) | Revenue per closed deal |
| Avg Days to Close | Sales cycle efficiency |

### 4. 💰 Revenue Forecast
Weighted pipeline forecast for open opportunities.

| Scenario | Method | Est. Revenue ($) |
|---|---|---|
| **Optimistic** | Total Pipeline Value | $1,911,789 |
| **Weighted** | Probability-adjusted | $873,632 |
| **Conservative** | Win Rate × Pipeline | $503,552 |

- **723 open deals** currently in pipeline
- **Historical Win Rate:** 57.6%

### 5. ❌ Lost Opportunity Analysis
Diagnoses where and why deals are lost across stages and industries.

- Loss patterns analyzed by **stage** (Initial Contact, Nurturing, Proposal Sent, etc.)
- Cross-tabulated by **industry** to identify high-risk segments
- Supports improvements to follow-up strategy and proposal quality

---

## 🛠️ Tools & Techniques

- **Microsoft Excel** — core analytics platform
- **Pivot Tables** — multi-dimensional aggregation by country, industry, agent, and stage
- **Formulas** — `COUNTIFS`, `SUMIFS`, `AVERAGEIFS`, `IF`, conversion and drop-off rate calculations
- **Weighted Forecasting** — probability-adjusted revenue projections with conservative/optimistic scenarios
- **Data Dictionary** — all 19 fields documented for clarity and reproducibility

---

## 💡 Key Insights

1. **Funnel bottleneck** at Qualification stage — only 22.8% of leads advance, suggesting a need to tighten lead scoring criteria.
2. **Pipeline health** looks strong on paper ($1.9M), but probability-weighted forecast cuts this to ~$873K — a meaningful gap for planning.
3. **Agent performance** varies significantly in win rate and cycle time, indicating opportunities for coaching and workload rebalancing.
4. **Lost deals concentrate** in the early stages (Initial Contact & Nurturing), pointing to weak outreach or poor lead-fit at entry.
5. **Churn rate (5.9%)** is worth monitoring as a proxy for post-sale satisfaction and product-market fit.

---

## 📁 File Structure

```
CRM_and_Sales_Pipelines.xlsx
│
├── CRM_data             ← Raw dataset (3,000 rows × 19 columns)
├── Dictionary           ← Field definitions and data dictionary
├── 1. Funnel Analysis   ← Stage-by-stage conversion and drop-off rates
├── 2. Lead Distribution ← Breakdown by country and industry
├── 3. Agent Performance ← Sales team scorecard
├── 4. Revenue Forecast  ← Weighted pipeline forecast (3 scenarios)
└── 5. Lost Opportunity  ← Lost deal diagnosis by stage and industry
```

---

## 🚀 How to Use

1. Download `CRM_and_Sales_Pipelines.xlsx`
2. Enable editing in Excel (macros not required)
3. Navigate each sheet using the tabs at the bottom
4. Pivot tables can be refreshed if the `CRM_data` sheet is updated with new records

---

## 👤 Author

**Vo Quang Khai**
Data Analyst | Finance & Data Science Background
[LinkedIn](https://www.linkedin.com/in/voquangkhaikg2003/) · [GitHub](https://github.com/voquangkhai2003)
