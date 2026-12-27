# User Conversion Funnel & Orders Analytics

## Project Overview

This project presents an end-to-end Exploratory Data Analysis (EDA), funnel conversion analysis, and order-revenue reporting workflow developed using Python in Jupyter Notebook.

The project analyzes user progression across key lifecycle stages (`Browse`, `Sign_Up`, `Add_to_Cart`, `Checkout`, `Review`, `Return/Refund`), monthly order performance, subscription plan revenue, city-wise funnels, and payment mode behavior.

It covers data validation, duplicate-safe table merging, time-bucketed aggregations, funnel stage ordering, conversion rate calculations, and interactive Plotly visualizations.

The objective is to transform raw event, order, and subscription records into clean analytical tables and actionable conversion insights that support growth, retention, and checkout optimization.

## Business Problem

E-commerce and subscription businesses often struggle to pinpoint where users drop off between discovery, cart addition, and final checkout, as well as which payment channels and plans generate sustainable revenue.

Without structured funnel sequencing and deduplicated joins, merged order-event tables can suffer from silent fan-out, collapsed year-over-year trends, or misleading stage durations.

This project addresses that problem by building a reproducible `pandas` and `Plotly` analysis workflow with city-level funnel helpers, assertion checks, and verified revenue metrics.

## Project Objectives

- Validate total order value, order counts, and subscription revenue across Q1–Q9 analyses.
- Prevent fan-out and year-collapsing issues during order-checkout merges and monthly reporting.
- Enforce explicit funnel stage ordering rather than relying on frequency-sorted counts.
- Quantify stage-to-checkout conversion rates (`Browse`, `Sign_Up`, `Add_to_Cart`).
- Inspect signed day differences between lifecycle milestones (such as `Sign_Up` vs. first `Browse`).
- Benchmark payment modes using both order volume, total revenue, and Average Order Value (AOV).
- Package the Python notebook, datasets, and visualizations into a well-organized GitHub repository.

## Dataset Description

This project works with event, order, checkout, and subscription datasets covering **127 completed orders** and multi-stage user activity logs.

| Dataset / Table | Description |
|-----------------|-------------|
| Orders & Checkout Data | Contains 127 order records totaling **₹6,25,194.65**, linked to checkout and payment attributes (`Cust_ID`, order dates, payment modes, order amounts). |
| Funnel Activity Logs | Tracks user events across `Browse` (681), `Sign_Up` (478), `Add_to_Cart` (287), `Checkout` (127), `Review`, and `Return/Refund`. |
| Subscription Plans | Captures recurring/plan revenue totaling **₹1,07,760.00** across 6 plan tiers/buckets. |

### Dataset Files

The project uses five CSV files stored in the `Dataset` folder.

| File Name | Description |
|-----------|-------------|
| `cust_activity.csv` | Contains customer activity records used to analyze user interactions and conversion funnel stages. |
| `cust_bio.csv` | Contains customer demographic information used for customer segmentation and city-wise analysis. |
| `cust_sub.csv` | Contains customer subscription information used for subscription analysis. |
| `orders.csv` | Contains customer order records used for order counts, revenue analysis, and payment-related reporting. |
| `sp.csv` | Contains subscription plan information used to analyze different subscription plans and their revenue contribution. |

### Dataset Schema & Integrity Checks

Before finalizing visualizations, key structural checks were enforced:

- **Merge Cardinality Check:** Deduplication/assertion checks on `Cust_ID` before merging `orders` and `ca_checkout`.
- **Time Granularity:** Using `YYYY-MM` (`Date.dt.to_period('M')`) instead of raw `Month` (`1–12`) so multi-year periods do not collapse together.
- **Stage Transition Audit:** Retaining signed day deltas (`DD_Browse_2_Signup`) instead of blindly taking `abs()` when sign-up precedes the first recorded browse event.

## Tools & Technologies

- **Python:** Core programming language for data wrangling, funnel calculations, and analysis.
- **pandas:** Data cleaning, merging, grouping, aggregation, and time-based analysis using functions such as `groupby()` and `shift()`.
- **Plotly Express (`plotly.express`):** Interactive bar, funnel, and distribution visualizations.
- **Jupyter Notebook:** Interactive execution, QA checks, and documentation.
- **GitHub:** Version control, repository hosting, and portfolio presentation.

## Data Preparation & Transformation

The notebook processes order, subscription, and funnel tables through a structured validation and aggregation sequence.

`pandas` and `Plotly` were used to verify totals, standardize stage ordering, and eliminate reporting traps.

The data preparation process focused on:

- **Order & Revenue Reconciliation:** Confirmed total order value of **₹6,25,194.65** across Q5, Q7, and Q9 summaries.
- **Safe Merging:** Added assertions/dedup checks on `ca_orders` joins to prevent row multiplication.
- **Chronological Bucketing:** Standardized monthly reporting to `YYYY-MM` periods.
- **Funnel Reindexing:** Explicitly ordered stages to `['Browse', 'Sign_Up', 'Add_to_Cart', 'Checkout', 'Review', 'Return/Refund']` inside `city_wise_funnel` and summary slices.
- **Scratch Cleanup:** Removed exploratory/scratch cells (`demo`, `demo1`, `noida`) and stray markdown artifacts prior to release.

## Data Modeling & Analytical Groups

After validation, metrics are organized into four analytical dimensions:

- **Funnel Stages:** `Browse`, `Sign_Up`, `Add_to_Cart`, `Checkout`, `Review`, `Return/Refund`.
- **Revenue & Time Slices:** Monthly order totals, subscription plan revenue, and top-performing segments.
- **Geography:** City-wise funnel comparisons via the `city_wise_funnel` helper.
- **Payment Channels:** `Net Banking`, `Debit Card`, `Credit_Card`, `COD`, and `UPI`.

## Key Metrics & Distributions

### Funnel & Revenue Summary
- **Total Order Value:** ₹6,25,194.65 (127 orders)
- **Subscription Revenue:** ₹1,07,760.00
- **Browse → Checkout Conversion:** 18.65% (127 / 681)
- **Sign_Up → Checkout Conversion:** 26.57% (127 / 478)
- **Add_to_Cart → Checkout Conversion:** 44.25% (127 / 287)

### Payment Mode Performance (Orders, Revenue & AOV)
| Payment Mode | Orders | Total Revenue | Average Order Value (AOV) |
|--------------|-------:|--------------:|--------------------------:|
| `Credit_Card` | 24 | ₹1,27,611.89 | ₹5,317.16 |
| `COD` | 23 | ₹1,15,972.27 | ₹5,042.27 |
| `Debit Card` | 27 | ₹1,33,145.11 | ₹4,931.30 |
| `Net Banking` | 29 | ₹1,37,780.34 | ₹4,751.05 |
| `UPI` | 24 | ₹1,10,685.04 | ₹4,611.88 |

## Notebook Sections Overview

The Jupyter notebook is structured into sequential analysis and visualization blocks:

1. **Setup & Data Loading:** Imports `pandas` and `Plotly`, loads funnel/order/subscription tables, and verifies baseline counts.
2. **Order & Subscription Analysis (Q5–Q7):** Evaluates monthly revenue, subscription plan totals (`₹1,07,760.00`), and top segments.
3. **Funnel & City Comparison:** Computes stage counts, reindexed funnel sequences, and city-wise conversion helpers.
4. **Payment Mode Analysis (Q9):** Compares order counts, revenue totals, and AOV across payment channels.

## Key Business Insights

- **Cart-to-Checkout Strength:** Users who reach `Add_to_Cart` convert to `Checkout` at **44.25%**, compared to **18.65%** from `Browse`.
- **Highest Ticket Size:** `Credit_Card` leads on AOV (**₹5,317.16**), whereas `Net Banking` leads on total collected value (**₹1,37,780.34** across 29 orders).
- **Attribution Edge Cases:** Records like `CUS_121` (where `Sign_Up` precedes first recorded `Browse`) show why raw `abs()` day-diff metrics can distort onboarding timelines.
- **Subscription Contribution:** Plan revenue (**₹1,07,760.00**) provides an additional layer alongside transactional order value (**₹6,25,194.65**).

## How to Run This Project

Follow the steps below to run the Funnel Analysis project locally.

### Step 1: Clone the Repository

```bash
git clone https://github.com/Kanishkumar22/user-conversion-funnel-orders-analytics.git
cd user-conversion-funnel-orders-analytics
```

### Step 2: Create a Virtual Environment

```bash
python -m venv .venv
```

### Step 3: Activate the Virtual Environment

**Windows (Command Prompt):**

```cmd
.venv\Scripts\activate
```

**Windows (PowerShell):**

```powershell
.\.venv\Scripts\Activate.ps1
```

**macOS / Linux:**

```bash
source .venv/bin/activate
```

### Step 4: Install Required Dependencies

```bash
python -m pip install -r requirements.txt
```

### Step 5: Launch Jupyter Notebook

```bash
jupyter notebook
```

Open the following notebook:

`Funnel_Analysis_Project.ipynb`

### Step 6: Dataset Configuration

Ensure that the five CSV files are available inside
the `Dataset` folder:

- `cust_activity.csv`
- `cust_bio.csv`
- `cust_sub.csv`
- `orders.csv`
- `sp.csv`

The notebook should load the datasets using relative paths.

Example:

```python
ca = pd.read_csv('Dataset/cust_activity.csv')
```

### Step 7: Run the Analysis

Run the notebook cells sequentially to reproduce
the exploratory analysis, funnel conversion metrics,
revenue calculations, and visualizations.

### Step 8: Deactivate the Virtual Environment

After completing the analysis, run:

```bash
deactivate
```

> **Note:** Python and Git must be installed before
> following these steps.

## Author

**Kanish Kumar**  
Data Analytics Enthusiast | SQL • Python • Power BI • Excel

## Screenshots

### Overall Conversion Funnel
![Overall Conversion Funnel](Screenshots/funnel_overall.png)

### City-Wise Funnel Comparison
![City-Wise Funnel Comparison 1](Screenshots/funnel_city_comparison_1.png)

![City-Wise Funnel Comparison 2](Screenshots/funnel_city_comparison_2.png)

### Monthly Order Revenue
![Monthly Order Revenue Trend](Screenshots/monthly_order_revenue.png)

### Subscription Plan Revenue
![Subscription Plan Revenue](Screenshots/subscription_plan_revenue.png)

### Payment Mode Analysis
![Payment Mode Revenue and AOV](Screenshots/payment_mode_aov.png)


