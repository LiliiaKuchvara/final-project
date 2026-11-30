# Food Delivery Analytics

## Project Overview

This project analyzes food delivery operations, customer behavior, restaurant performance, marketing effectiveness, and delivery time prediction.

The main goal is to transform operational data into actionable business insights and develop a machine learning model that predicts delivery time more accurately than the existing promised delivery time.

## Project Objectives

- Analyze food delivery orders, customers, restaurants, and courier performance.
- Identify factors affecting delivery time and customer satisfaction.
- Evaluate marketing channels and promotional campaigns.
- Perform statistical analysis and A/B testing.
- Build interactive Tableau dashboards.
- Develop machine learning models for delivery time prediction.
- Generate predictions for new orders.

## Repository Structure

```text
final-project/
│
├── README.md
├── data/
├── docs/
│   ├── data_dictionary.md
│   ├── ER-diagram.jpeg
│   └── data_quality_issues.md
├── sql/
│   ├── 01_load.sql
│   ├── 02_quality_checks.sql
│   └── 03_key_questions.sql
├── tableau/
│   ├── dashboard.twbx
│   └── screenshots/
├── presentation/
│   ├── presentation.pptx
│   └── presentation.pdf
├── spreadsheets/
└── notebooks/
    ├── 01_eda_tests.ipynb
    ├── 02_model.ipynb
    ├── predictions.csv
    └── requirements.txt
```

## Tools and Technologies

- **Google Sheets** — initial data exploration and preparation.
- **Google BigQuery / SQL** — data loading, quality checks, and analytical queries.
- **Python** — exploratory data analysis, statistical testing, and machine learning.
- **Pandas and NumPy** — data manipulation and analysis.
- **SciPy and Scikit-learn** — statistical tests, preprocessing, and regression models.
- **XGBoost** — delivery time prediction.
- **Matplotlib and Seaborn** — data visualization.
- **Tableau** — interactive dashboards and business insights.

## Key Business Questions and Findings

### 1. Monthly Order Trends

December 2025 had the highest number of orders (**4,069**), while January 2024 had the lowest (**1,292**).

### 2. Revenue by City

Kyiv generated the largest share of service revenue (**40.89%**) while accounting for **37.63%** of all restaurants.

### 3. Factors Affecting Delivery Time

Snowy weather combined with bicycle delivery had the highest late delivery rate (**71.76%**), while orders over 6 km had an average delivery time of **53.80 minutes**.

### 4. Delivery Delays, Customer Ratings and Cancellations

Average customer ratings decreased from **4.51** for on-time deliveries to **2.62** for deliveries delayed by more than 20 minutes; the cancellation rate was highest in snowy weather (**6.48%**).

### 5. Marketing Channel Effectiveness

Referral had the lowest customer acquisition cost (CAC) at **83.77 UAH per customer**, approximately four times lower than Instagram (**306.08 UAH**).

### 6. A/B Test Results

The treatment group increased conversion from **11.20% to 12.42%** (+1.22 percentage points) and reduced median checkout time by **13 seconds** (from 83 to 70 seconds).

### 7. Promotional Code Performance

FREEDEL generated the highest service revenue among promotional codes (**388,719.44 UAH**), while WELCOME20 had the highest number of delivered orders (**3,476**).

## Project Workflow

### 1. Data Preparation

- Loaded and explored the provided datasets.
- Checked data quality and relationships between tables.
- Prepared data for analysis.

### 2. SQL Analysis

- Loaded datasets into BigQuery.
- Performed data quality checks.
- Created analytical queries to investigate business performance and answer seven key business questions.

### 3. Tableau Dashboards

Created interactive dashboards covering:

- Business Overview
- Delivery Performance
- Customers and Marketing

### 4. Python Exploratory Data Analysis

- Analyzed delivery times, order values, distances, and customer behavior.
- Investigated delivery performance across cities, weather conditions, and time periods.
- Performed statistical tests and A/B test evaluation.

### 5. Machine Learning — Delivery Time Prediction

- Developed and compared Linear Regression, Ridge, LASSO, and XGBoost models.
- Used chronological train-test splitting.
- Evaluated models using MAE, RMSE, and R².
- Analyzed feature importance and prediction errors.
- Generated delivery time predictions for 300 new orders from January 2026.

## Machine Learning Results

The XGBoost model achieved a test MAE of **5.21 minutes**, compared with **8.53 minutes** for the existing promised-time baseline, reducing prediction error by approximately **38.9%**.

The most important model features included delivery distance, average restaurant preparation time, promised delivery time, and weather conditions.

## Prediction Output

The file `notebooks/predictions.csv` contains predictions for 300 new orders from January 2026.

It includes:

- `order_id`
- `predicted_time_min`

The model predicted that **89 out of 300 orders (29.67%)** may arrive later than the promised delivery time.

## Tableau Public

Tableau Public dashboard: **[[Add Tableau Public link here](https://public.tableau.com:9443/views/dashboard_17957846029140/DeliveryPerformance?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)]**

## Project Documentation

- Data dictionary: `docs/data_dictionary.md`
- Entity Relationship Diagram: `docs/ER-diagram.jpeg`
- Data quality issues and solutions: `docs/data_quality_issues.md`
- SQL queries: `sql/`
- Python notebooks: `notebooks/`

## How to Run the Python Analysis

1. Open the notebooks in Google Colab or Jupyter Notebook.
2. Install the required dependencies from `notebooks/requirements.txt`.
3. Run the notebook cells in order.

## Project Status

SQL analysis, exploratory data analysis, statistical testing, Tableau dashboards, and machine learning experiments have been completed.

The project presentation and its PDF version will be added to the `presentation/` folder.
