# 👥 Customer Profitability Segmentation via Pareto ABC Analysis

> 🌐 **Portfolio Case Study:** [View full Case Study & Profit Metric Definition →](https://aominhtam-portfolio.vercel.app/projects/abc-inventory.html)

> ℹ️ *Note on naming:* The repository slug (`abc-inventory-analysis`) is preserved to keep existing backlinks intact; the analysis covers **Customer Profitability ABC Segmentation**.


A customer analytics case study analyzing **51,290 transaction line-items across 25,728 unique orders and 17,415 customers** (Jan 2020 – Dec 2023, simulated USD) to perform **Pareto ABC Segmentation**. The analysis identifies VIP accounts, audits a 500-gift appreciation budget constraint, builds demographic personas, and proposes a testable tiered retention pilot.

---

## 📦 Dataset & Profit Metric Definition

* **Project Type:** Personal Project / Simulated Business Case
* **Dataset Source:** Simulated E-Commerce CSVs (`EcomSales`, `Customer`, `Product`, `Region`)
* **Scale & Range:** `51,290` line-items &bull; `25,728` unique orders &bull; `17,415` customer accounts (Jan 2020 – Dec 2023, simulated USD)
* **Profit Metric Formula (Verified in Code):** Rankings aggregate the pre-computed line-item `Profit` column supplied in `EcomSales.csv` (distinct from gross `Sales`). Because the simulated schema lacks marketing/CAC, fulfillment shipping, and corporate SG&amp;A tables, this reflects transaction-level gross dataset profit rather than full bottom-line customer net profit.

---

## 🎯 1. Business Context & Strategic Objectives

* **Business Scenario:** The business planned an exclusive year-end customer appreciation campaign with a fixed budget cap of **500 physical luxury gift sets**.
* **Analytical Objectives:**
  * Aggregate customer-level profitability and quantify Pareto concentration (Top 80% vs. remaining profit tiers).
  * Classify the customer base into **Group A (0–80%)**, **Group B (80–95%)**, and **Group C (>95%)**.
  * Evaluate whether the 500-gift quota covers Group A and propose a tiered execution roadmap.
  * Profile Group A demographics (Income, Age, Occupation) and purchasing preferences (Categories, Cities) to optimize future acquisition and retention campaigns.

---

## 🛠️ 2. Tech Stack & Methodology

* **Language:** Python 3.x
* **Core Libraries:**
  * `pandas` / `numpy`: Multi-table relational joins, data aggregation, cumulative percentage calculations (`cumsum`).
  * `matplotlib` / `seaborn`: Visualization (Multi-tier Pareto curve with annotated budget thresholds, horizontal demographic bar charts).
* **Statistical Auditing:** Custom IQR (Interquartile Range) scanning to flag distribution anomalies across sales and discount variables before aggregation.

---

## 📈 3. Key Findings & Pareto Classification

![Pareto ABC Customer Profitability tier distribution showing 2,254 Group A VIPs driving 80% of profit](images/abc_profitability.png)


### Customer Tiering Summary

| Customer Tier | Profit Cumulative Threshold | Customer Count | Customer Share (%) | Cumulative Profit Contribution | Strategic Designation |
| :---: | :---: | :---: | :---: | :---: | :--- |
| **Group A** | $\le 80\%$ | **2,254** | **12.94%** | **80.0%** | **Core VIP Accounts** |
| **Group B** | $80\% - 95\%$ | 3,842 | 22.06% | 15.0% | Potential High-Value |
| **Group C** | $> 95\%$ | 11,319 | 65.00% | 5.0% | Long-tail / Low-Margin |
| **Total** | — | **17,415** | **100.0%** | **100.0%** | Entire Platform Base |

> **Pareto Concentration Finding:** **12.94% of customers generate 80% of cumulative dataset profit**, stronger concentration than the canonical 80/20 benchmark.

---

## 🔍 4. Executive Answers to Core Business Questions

### 1. Pareto 80/20 Validation
Group A represents **12.94%** of the platform's customer base. This deviates from the classic 20% benchmark, demonstrating that high-margin cash flow is concentrated in a more exclusive group of accounts.

### 2. Gift Budget Audit (500 Luxury Gift Limit)
* **Status:** **Exceeded**. Group A contains **2,254 VIP customers**, surpassing the 500-unit physical gift allocation by **1,754 accounts**.
* **Tiered Rollout Recommendation:**
  * **Top 1–500 VIPs (Ranked by Profit):** Direct delivery of the high-touch physical luxury gift package.
  * **Remaining Group A (Rank 501–2,254):** Premium digital loyalty reward (VVIP discount voucher code + Tier-Upgrade bonus loyalty points).

### 3. Persona Profile of Group A (VIP Cohort)
* **Income Profile:** Mean annual income of **$56,681.46** (Median: **$60,000.00**).
* **Age Distribution:** Average age of **46.0 years**.
* **Leading Occupations:** *Professional* (29.64%) and *Skilled Manual* (24.98%), followed by *Clerical* (16.19%) and *Management* (16.02%).
* **Top Profit-Generating Categories:**
  * `Body care`: **$446,768.07**
  * `Make up`: **$121,098.25**
  * `Home and Accessories`: **$118,818.21**
* **Top Geographic Hubs:** Los Angeles (95 VIPs), San Francisco (74 VIPs), and New York City (72 VIPs).

---

## 💡 5. Methodology & Code Refactoring

During code audits, implementation details were standardized for portability and reproducibility:

* **File Portability & Cross-Platform Execution:** Replaced machine-specific absolute drive paths with decoupled relative paths (`os.path.join("data", ...)`) for seamless reproduction across operating systems.
* **Dynamic Temporal Calculation:** Refactored fixed-year arithmetic (`2026 - dt.year`) into dynamic timestamp retrieval (`pd.Timestamp.now().year`), ensuring calculations remain accurate across runtime years.
* **Modular Configuration Constants:** Parameterized hardcoded magic numbers into global constants (`ABC_THRESHOLD_A = 80`, `ABC_THRESHOLD_B = 95`, `GIFT_BUDGET_LIMIT = 500`), improving code readability and parameter tuning.
* **Object-Oriented Plotting Pipeline:** Refactored visualizations into explicit axis handling (`fig, ax = plt.subplots()`), resolving legend missing artist warnings and replacing manual pixel padding with dynamic margin computations.
* **Data Integrity Preservation:** Added `.copy()` within the IQR outlier utility to prevent side-effect schema mutations on raw DataFrames.

---

## 🚀 6. Proposed Loyalty Experiments & Validation

> **Validation Caveat:** Historical spend alone does not guarantee future gift responsiveness. Evaluate physical gifting (Top 1–500) vs. digital VIP perks (Ranks 501–2,254) against a randomized holdout control group tracking **90-Day VIP Repeat Rate** and **Incremental Profit vs. Reward Cost**.

1. **Priority Concierge Service:** Route inquiries from Group A accounts directly to senior account representatives instead of automated self-service queues.
2. **Early Product Access:** Grant 12–24 hour advance access to limited-edition drops and major commercial sales events (e.g., Black Friday, Mid-Year Mega Sale).
3. **Category-Tailored Loyalty Gifting:** Align secondary reward packages with preferred categories (`Body care` and `Make up`) rather than generic store discounts.
4. **Targeted Lookalike Acquisition:** Allocate prospecting ad spend targeting 35–50 year-old professionals in key metropolitan regions (Los Angeles, San Francisco, New York).
