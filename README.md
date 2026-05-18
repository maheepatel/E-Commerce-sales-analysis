# 🛒 E-Commerce Marketing & Sales Analysis

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOURUSERNAME/ecommerce-sales-analysis/blob/main/ecommerce_sales_analysis.ipynb)
[![nbviewer](https://img.shields.io/badge/render-nbviewer-orange?logo=jupyter)](https://nbviewer.org/github/YOURUSERNAME/ecommerce-sales-analysis/blob/main/ecommerce_sales_analysis.ipynb)
![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-2.x-150458?logo=pandas&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-0.12%2B-4C72B0)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

> End-to-end customer analytics case study on 52,924 e-commerce transactions — covering acquisition trends, retention analysis, RFM segmentation, cohort analysis, product performance, and lifetime value.

---

## 📌 Project Overview

This case study performs a comprehensive analysis of **52,924 transactions from 1,468 unique customers** across the full year of 2019. It answers 10 real business questions using data — from identifying the best acquisition months to segmenting customers by value and forecasting which cohorts retain the longest.

**Every question ends with concrete, data-backed business recommendations.**

---

## 🎯 Business Problem

> How can an e-commerce company maximize revenue by understanding its customers — identifying who to retain, who to acquire, what to stock, and when to sell?

---

## 📂 Dataset

| Field | Detail |
|-------|--------|
| File | `data/Online_Sales.csv` |
| Transactions | 52,924 rows |
| Customers | 1,468 unique |
| Period | January 2019 – December 2019 |
| Key columns | `CustomerID`, `Transaction_Date`, `Product_SKU`, `Product_Category`, `Product_Description`, `Quantity`, `Avg_Price`, `Coupon_Status` |
| Derived column | `Revenue = Quantity × Avg_Price` |

**Top 5 Categories by Revenue:**

| Category | Revenue | Share |
|----------|---------|-------|
| Nest-USA | $2,554,202 | 54% |
| Apparel | $591,146 | 12% |
| Nest | $518,194 | 11% |
| Office | $276,794 | 6% |
| Drinkware | $200,708 | 4% |

---

## 📋 Questions Answered

| # | Question | Technique |
|---|----------|-----------|
| Q1 | Which months had highest/lowest customer acquisition? | Time-series groupby |
| Q2 | What behaviors drive high-retention months? | Month-over-month retention rate |
| Q3 | New vs. existing customer revenue comparison | Customer classification + pivot |
| Q4 | Top-performing products and categories | Revenue aggregation |
| Q5 | Customer segmentation — Premium, Gold, Silver, Standard | RFM Segmentation |
| Q6 | Revenue contribution by segment | Pie chart + strategy |
| Q7 | Cohort retention rates over time | Cohort Analysis |
| Q8 | Lifetime value by acquisition cohort | LTV Analysis |
| Q9 | Seasonal trends by category | Monthly revenue heatmap |
| Q10 | Best and worst performing days of the week | Daily aggregation |

---

## 🔍 Key Findings & Visualizations

### Q1 — Customer Acquisition Trends

Monthly new customer count across 2019:

| Month | New Customers |
|-------|--------------|
| Jan 2019 | **215** (highest) |
| Feb 2019 | 96 |
| Mar 2019 | 177 |
| Nov 2019 | **68** (lowest) |

**Strategy:** Run referral programs and targeted campaigns in Q4 (Oct–Dec) to combat seasonal acquisition dip.

---

### Q2 — High-Retention Month Behavior

Top 3 months by month-over-month retention rate:

![Retention Heatmap](images/retention_heatmap.png)

| Month | Retention Rate |
|-------|---------------|
| July 2019 | **27.5%** |
| June 2019 | 22.4% |
| May 2019 | 18.5% |

High-retention months share common traits:
- Top category: **Apparel** in all 3 months
- Coupon usage: ~33% consistently
- Repeat customer rate: ~99%

**12-Month Replication Roadmap:**
1. Double Apparel inventory in low-retention months (Sep–Dec)
2. Maintain ~33% coupon usage rate year-round
3. Run May–July style campaigns in off-peak months
4. Loyalty points program to drive repeat purchases

---

### Q3 — New vs. Existing Customer Revenue

![New vs Existing Revenue](images/new_vs_existing_revenue.png)

| Customer Type | Total Revenue | Share |
|---------------|--------------|-------|
| Existing customers | **$2,456,815** | **53%** |
| New customers | $2,213,980 | 47% |

Revenue shifts from new-customer-led (Jan–Mar) to existing-customer-led (Apr–Dec).

**Recommended budget split: 70% retention, 30% acquisition**

---

### Q4 — Top-Performing Products

![Top Categories Revenue](images/top_categories_revenue.png)

**Top 5 Products by Revenue:**

| Product | Revenue | Qty Sold | Unique Customers |
|---------|---------|----------|-----------------|
| Nest Learning Thermostat 3rd Gen | $688,916 | 4,570 | 952 |
| Nest Cam Outdoor Security Camera | $629,977 | 5,206 | 950 |
| Nest Cam Indoor Security Camera | $528,613 | 4,402 | 953 |
| Nest Protect Smoke Alarm (Battery) | $213,819 | 2,683 | 642 |
| Nest Protect Smoke Alarm (Wired) | $212,496 | 2,670 | 567 |

**Inventory & Promotion Strategies:**
- Never stock out Top 5 Nest SKUs — priority replenishment
- Bundle Thermostat + Indoor Cam (complementary products)
- Feature Top 10 SKUs in monthly deals

---

### Q5 — RFM Customer Segmentation

Customers scored on **Recency, Frequency, Monetary** value (quartile-based, 1–4 scale):

![Revenue by Segment](images/revenue_by_segment.png)

| Segment | Customers | Total Revenue | Avg Revenue/Customer |
|---------|-----------|--------------|----------------------|
| 👑 Premium | 115 | $741,831 | $6,451 |
| 🥇 Gold | 161 | $1,013,759 | $6,297 |
| 🥈 Silver | 646 | $2,553,043 | $3,952 |
| 🥉 Standard | 546 | $362,169 | $663 |

**Targeted Strategies:**

| Segment | Strategy |
|---------|----------|
| Premium | VIP discounts, exclusive product access, dedicated support |
| Gold | Loyalty points, free shipping, early product launches |
| Silver | 10% coupon emails, wishlist reminders, upgrade incentives |
| Standard | First repeat-purchase discount, welcome nurture sequence |

---

### Q6 — Revenue Contribution by Segment

Premium customers (8% of base) generate $6,451 average — nearly 10× the Standard segment.

Silver is the largest group by count and absolute revenue — making it the best tier to target for upgrade (Silver → Gold).

**Focus:** 80% of retention budget on Premium + Gold; upgrade campaigns for Silver.

---

### Q7 — Cohort Retention Analysis

![Cohort Retention](images/cohort_retention.png)

**Best cohorts (avg 3-month retention):**

| Cohort | Retention |
|--------|----------|
| March 2019 | **14.7%** |
| June 2019 | 13.1% |
| April 2019 | 12.7% |

**Worst cohorts:**

| Cohort | Retention |
|--------|----------|
| November 2019 | 3.4% |
| October 2019 | 3.8% |

**Win-back strategy for weak cohorts:**
- 20% off win-back email at 30-day inactivity mark
- Reactivation coupon codes at 60 days
- Loyalty points reset bonus at 90 days

---

### Q8 — Customer Lifetime Value by Acquisition Cohort

![LTV by Cohort](images/ltv_by_cohort.png)

| Cohort | Avg LTV | Rank |
|--------|---------|------|
| Feb 2019 | **$5,628** | #1 |
| Jan 2019 | $4,825 | #2 |
| Mar 2019 | $3,779 | #3 |
| Aug 2019 | $1,919 | #12 (lowest) |

Feb cohort customers are worth **3× more** than Aug cohort customers over their lifetime.

**Strategy:**
- Replicate Feb 2019 acquisition channels and campaigns
- Set Customer Acquisition Cost (CAC) limit = 30% of cohort LTV
- Fix Aug–Sep retention with immediate engagement sequences

---

### Q9 — Seasonal Trends by Category

**Peak months by category:**

| Category | Peak Month | Revenue at Peak |
|----------|-----------|----------------|
| Nest-USA | January 2019 | $284,362 |
| Apparel | April 2019 | $88,138 |
| Nest (smart home) | November 2019 | $174,745 |
| Office | April 2019 | $36,507 |
| Drinkware | April 2019 | $27,090 |

**Preparation strategy:**
- Peak seasons: +50% inventory, increase ad spend, push bundles
- Off-peak: discount campaigns, cross-category bundles, reactivation emails

---

### Q10 — Daily Sales Trends

**Average revenue and transaction count by day:**

| Day | Avg Revenue | Transactions |
|-----|-------------|-------------|
| Friday | **$94** (best) | 9,266 |
| Wednesday | $93 | 8,887 |
| Thursday | $93 | 9,000 |
| Saturday | $82 | 8,177 |
| Monday | **$82** (lowest) | 4,464 |

**Strategies to boost Monday & Tuesday:**
- 24-hour flash sales on Mondays
- Free shipping threshold on Tuesdays
- Push SMS/email "Today only" deals on slow days
- Schedule major campaign launches on Fridays (peak engagement)

---

## 🗂️ Project Structure

```
ecommerce-sales-analysis/
│
├── ecommerce_sales_analysis.ipynb   ← Main notebook (code + outputs)
├── README.md                        ← This file
├── requirements.txt                 ← Python dependencies
├── LICENSE                          ← MIT License
├── .gitignore
│
├── data/
│   └── Online_Sales.csv             ← Transaction dataset
│
└── images/
    ├── retention_heatmap.png
    ├── new_vs_existing_revenue.png
    ├── top_categories_revenue.png
    ├── revenue_by_segment.png
    ├── cohort_retention.png
    └── ltv_by_cohort.png
```

---

## ⚙️ Setup & Run Locally

```bash
# Clone the repo
git clone https://github.com/YOURUSERNAME/ecommerce-sales-analysis.git
cd ecommerce-sales-analysis

# Install dependencies
pip install -r requirements.txt

# Launch notebook
jupyter notebook ecommerce_sales_analysis.ipynb
```

Or click **Open in Colab** at the top of this page to run it in the browser — no setup needed.

---

## 📦 Dependencies

```
pandas>=2.0
numpy>=1.24
matplotlib>=3.7
seaborn>=0.12
jupyter>=1.0
```

---

## 💡 Summary of Recommendations

| Area | Recommendation |
|------|---------------|
| Acquisition | Focus on Jan–Mar channels; replicate Feb 2019 campaigns |
| Retention | 70% of budget; target Silver → Gold upgrades |
| Product | Never stock out Nest Top 5 SKUs; bundle complementary products |
| Seasonal | Pre-stock April (Apparel/Office peak) and November (Nest peak) |
| Daily | Monday/Tuesday flash sales; launch campaigns on Fridays |
| LTV | Set CAC ≤ 30% of cohort LTV; fix Aug–Sep with engagement sequences |

---

## 🔗 Related Projects

- [CO₂ Emission Analysis & Prediction](https://github.com/YOURUSERNAME/co2-emission-analysis) — Ridge Regression model with R²=0.99

---

## 📜 License

MIT License — see [LICENSE](LICENSE) for details.

---

*Replace `YOURUSERNAME` in the badge links above with your actual GitHub username after uploading.*
