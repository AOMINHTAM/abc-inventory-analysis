# 👥 Customer Profitability Segmentation via Pareto ABC Analysis

An end-to-end customer analytics project utilizing an e-commerce transactions dataset (**51,290 records across 17,415 customers**) to perform **Pareto ABC Segmentation** based on cumulative net profit contribution. The analysis identifies core VIP accounts, audits a 500-gift corporate loyalty budget constraint, builds demographic personas, and delivers data-driven retention strategies.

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

### Customer Tiering Summary

| Customer Tier | Profit Cumulative Threshold | Customer Count | Customer Share (%) | Cumulative Profit Contribution | Strategic Designation |
| :---: | :---: | :---: | :---: | :---: | :--- |
| **Group A** | $\le 80\%$ | **2,254** | **12.94%** | **80.0%** | **Core VIP Accounts** |
| **Group B** | $80\% - 95\%$ | 3,842 | 22.06% | 15.0% | Potential High-Value |
| **Group C** | $> 95\%$ | 11,319 | 65.00% | 5.0% | Long-tail / Low-Margin |
| **Total** | — | **17,415** | **100.0%** | **100.0%** | Entire Platform Base |

> **Hyper-Concentrated Pareto Effect:** Only **12.94% of customers generate 80% of total profit**, proving higher value concentration than the theoretical 80/20 benchmark.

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

## 💡 5. Technical Review & Code Refactoring

During code audits and peer review iterations, several implementation details were refactored to align with production data standards:

* **File Portability & Cross-Platform Execution:** Replaced machine-specific absolute drive paths with decoupled relative paths (`os.path.join("data", ...)`) for seamless reproduction across operating systems.
* **Dynamic Temporal Calculation:** Refactored fixed-year arithmetic (`2026 - dt.year`) into dynamic timestamp retrieval (`pd.Timestamp.now().year`), ensuring calculations remain accurate across runtime years.
* **Modular Configuration Constants:** Parameterized hardcoded magic numbers into global constants (`ABC_THRESHOLD_A = 80`, `ABC_THRESHOLD_B = 95`, `GIFT_BUDGET_LIMIT = 500`), improving code readability and parameter tuning.
* **Object-Oriented Plotting Pipeline:** Refactored visualizations into explicit axis handling (`fig, ax = plt.subplots()`), resolving legend missing artist warnings and replacing manual pixel padding with dynamic margin computations.
* **Data Integrity Preservation:** Added `.copy()` within the IQR outlier utility to prevent side-effect schema mutations on raw DataFrames.

---

## 🚀 6. Strategic Recommendations

1. **Priority Concierge Service:** Route inquiries from Group A accounts directly to senior account representatives instead of automated self-service queues.
2. **Early Product Access:** Grant 12–24 hour advance access to limited-edition drops and major commercial sales events (e.g., Black Friday, Mid-Year Mega Sale).
3. **Category-Tailored Loyalty Gifting:** Align secondary reward packages with preferred categories (`Body care` and `Make up`) rather than generic store discounts.
4. **Targeted Lookalike Acquisition:** Allocate prospecting ad spend targeting 35–50 year-old professionals in key metropolitan regions (Los Angeles, San Francisco, New York).