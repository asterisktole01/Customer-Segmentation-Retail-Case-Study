# Customer Segmentation: Case Study

## Executive Summary

This project analyzes two years of household-level retail transaction data to solve a core business problem: **How can the retailer identify its most valuable customers, understand their behaviors, and optimize marketing spend to increase retention and revenue?**

Using an end-to-end data pipeline in Databricks, I ingested over 2.6 million transaction records, engineered features, and built a dynamic RFM (Recency, Frequency, Monetary) Segmentation model. The final output is an interactive dashboard that provides actionable insights for the marketing and sales teams.

## Roadmap: From Case Study to AI-Enabled Analytics Platform

> **Status: planned, not yet built.** Sections below this roadmap describe the completed Databricks/Power BI analysis. See [PLAN.md](PLAN.md) for details and [AGENTS.md](AGENTS.md) for the human-approval working rules used to build it with Antigravity IDE.

| Capability | What it adds | Phase |
|---|---|---|
| **Update the data** | Upload CRM/Airtable (HubSpot Free, Airtable Free) CSV exports → schema mapping → data-quality gate (pass/quarantine) → Bronze→Silver→Gold refresh with run log | 1-2 |
| **Talk to the data** | Gemini-powered text-to-SQL chat in Streamlit over Gold tables, protected by a read-only SQL guard and PII masking | 3-4 |
| **Performance reporting** | Power BI semantic model (DAX) + "Ops & Impact" page using measured metrics: refresh time, DQ issues caught, eval accuracy | 5 |
| **Governance & documentation** | Data dictionary, DQ rules, security, monitoring, runbook, scalability notes, CI | 6 |

```mermaid
flowchart LR
  A[HubSpot / Airtable / dunnhumby CSV] --> B[Upload & Validate]
  B -->|DQ gate| D[Bronze] --> E[Silver] --> F[Gold: RFM + KPIs]
  B -->|fail| Q[Quarantine report]
  F --> G[Power BI]
  F --> H[Guarded text-to-SQL] --> I[Streamlit Chat]
```

**Development principle:** agentic, not vibe-coded. Every phase passes plan, design, diff and exit approval gates, and all reported metrics come from logged runs.

## Business Objectives

* **Segment the Customer Base:** Move beyond basic demographics to behavioral segmentation using RFM analysis.
* **Profile Key Segments:** Understand what categories high-value customers buy and how they interact with the store.
* **Measure Marketing Impact:** Evaluate the effectiveness of direct marketing campaigns and coupon redemptions.
* **Provide Strategic Recommendations:** Suggest targeted marketing strategies for "At Risk" and "Champion" customers.

## Technology Stack

This project simulates a modern production data environment using the Medallion Architecture:

* **Cloud Platform:** Databricks (Unity Catalog)
* **Data Storage:** Delta Lake (Bronze, Silver, Gold layers)
* **Data Processing:** PySpark & Spark SQL
* **Visualization:** Power BI

![Data Flowchart](04_visuals/Flowchart.png)

## Data Pipeline (Medallion Architecture)

![Data Pipeline](04_visuals/pipeline.png)


1. **Bronze Layer (Raw):** Ingested raw CSVs (`transaction_data`, `hh_demographic`, `campaign_table`, etc.) directly into Databricks volumes as Delta tables without transformations.
2. **Silver Layer (Cleaned & Joined):**
   * Casted data types, handled null values, and removed duplicates using PySpark.
   * Joined transaction data with product metadata and household demographics.
   * Calculated actual shelf prices accounting for coupons and loyalty discounts.
3. **Gold Layer (Business Ready):**
   * Aggregated data to the household level.
   * Engineered RFM scores using SQL `NTILE()` window functions.
   * Created final tables for Dashboarding.

## Key Insights & Findings

![Dashboard](/04_visuals/dashboard_overview.png)

### 1. Revenue is Highly Concentrated (The Pareto Principle)
While the retailer serves over 2,500 unique households, the business is heavily reliant on a small fraction of them. The top 20% of customers (Quintile 1) drive **$4.27M (53.05%)** of the total **$8.06M** revenue. Conversely, the bottom 20% of customers contribute less than 2.5% of total revenue. 

### 2. "Loyal" and "Champion" Segments are the Core Engine
My RFM segmentation reveals that the **"Loyal"** segment (59.74% of revenue) and **"Champions"** (24.37%) combine to generate over 84% of total sales. However, the **"At Risk (high value)"** segment—customers who historically spent a lot but haven't shopped recently—still holds 5.42% of revenue ($400K+). 

### 3. Grocery Dominates the Basket
Grocery is the anchor of the business, generating **$4.09M (55.37%)** of total revenue, more than tripling the next highest category (Drug GM at 14.27%). This highlights a highly traditional grocery retail footprint where fresh food and pantry staples drive store traffic.

### 4. Data Quality Constraints Impact Demographics
A data profiling step revealed that **67.96% of households** lack demographic data (age, kids, homeowner status) in the source system. Rather than dropping these high-value customers, I retained them as an "Unknown" cohort. For actionable demographic insights, future analyses should focus on the 32% of customers with complete profiles (e.g., households with 3+ kids have the highest average baskets).

## Recommendations

Based on the data, here are the strategic actions recommended to the business:

### 1. Defend the Core (Retention Strategy)
Since the top 20% of customers drive over half the revenue, protecting this segment is the highest ROI activity. The business should implement a VIP loyalty tier specifically for "Champion" and "Loyal" customers, offering them exclusive early access to products or double-points weekends to prevent them from slipping into the "At Risk" category.

### 2. Launch a "Win-Back" Campaign for At-Risk High-Value Customers
There are 116 customers in the "At Risk" segment who have high historical spend but low recent activity. The marketing team should trigger automated, personalized email/SMS campaigns offering steep discounts on the specific categories they used to buy (e.g., "We miss you! Here is 20% off your favorite Grocery items"). 

### 3. Target Family Demographics for Basket Growth
Because the data shows that households with 3+ kids have the highest average basket values, marketing should create targeted promotions for bulk/family-size packs. In-store displays and mailers should focus on this demographic to maximize basket size.

### 4. Review Coupon Strategy for "Promo-Sensitive" Shoppers
While 74% of households used coupons, the average line value with a coupon ($3.50) was only slightly higher than without ($2.87). The business should re-evaluate broad-scale couponing and shift toward targeted promotions that require a higher minimum spend (e.g., "$5 off when you spend $50") to drive larger baskets rather than just discounting cheap items.
