# Bank Customer Churn & Retention Analytics

An end-to-end data analytics portfolio project identifying why bank customers churn, scoring active customers for proactive retention outreach, and presenting insights in an interactive 2-page Power BI dashboard.

## Tools & Tech Stack
* **MySQL** — Database setup, data loading, and exploratory SQL queries (`sql/churn_analysis.sql`)
* **Python (VS Code / Jupyter)** — EDA, Random Forest churn classifier, and feature importance (`notebooks/churn_modeling.ipynb`)
* **Power BI Desktop** — Interactive 2-page dashboard (`dashboard/bank_churn_dashboard.pbix`)

## Key Analytical Decision
* Excluded the **`Complain`** feature from the Random Forest model to prevent target leakage and ensure proactive risk scoring for currently active customers.

## Key Findings
* **Total Customers:** ~10,000 | **Churned:** ~2,037 (~20.38% churn rate)
* **Highest-Risk Segments:** Germany (32.44% churn), Age 45–59 (49.45% churn), Inactive Members (26.87% vs. 14.27% for active), and customers holding 3–4 products (82.71%–100%).
* **Model Performance:** Random Forest ROC-AUC = `[insert your ROC-AUC score]`
* **Top Churn Drivers:** Age, NumOfProducts, Balance, EstimatedSalary, CreditScore, and Point Earned.

## Dashboard Preview

### Page 1 — Executive Overview
![Executive Overview](dashboard/overview_page.png)

### Page 2 — Retention Action Plan & Churn Drivers
![Retention Action Plan](dashboard/retention_action_page.png)

## Repository Structure
* `dashboard/` — Power BI report (`.pbix`) and page screenshots (`.png`)
* `data/` — Raw dataset, scored customer output, and feature importance CSVs
* `notebooks/` — Python EDA and Random Forest modeling notebook
* `sql/` — MySQL analysis queries
