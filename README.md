# ⚡ E-commerce Customer Churn Analysis with PySpark

A big data analysis project using **Apache Spark (PySpark)** to explore behavioural, demographic, and transactional data for 50,000 customers across a global e-commerce subscription platform — identifying churn patterns, high-risk segments, and value lost to churn.

> 🔗 Designed to run on **Google Colab** with Apache Spark 3.3.0

---

## 📁 Repository Structure

```
├── PySpark.ipynb   # Main Colab notebook
├── .gitignore
└── README.md
```

> **Note:** The dataset (`ecommerce_customer_churn_dataset.csv`) is not included in this repository as it was provided via Google Drive for the course. See the How to Run section below.

---

## 📌 Project Overview

This project analyses customer churn using distributed data processing with PySpark. The dataset contains 50,000 anonymous customer records with fields covering purchase behaviour, membership tenure, location, lifetime value (LTV), and churn status.

**Key questions explored:**
- What do churned vs retained customers look like in terms of LTV, recency, and purchase volume?
- Which countries and cities have the highest churn rates?
- How does churn vary across signup cohorts and membership tenure?
- Which cities churn significantly more than their country average?
- How much lifetime value is lost to churn per signup quarter?

---

## 🔥 Exercises

### Exercise 1 — KPI Table by Churn Class
Grouped by `Churned` status to produce a Key Performance Indicator summary table showing:
- Number of customers
- Mean Lifetime Value (LTV)
- Mean recency (days since last purchase)
- Mean total purchases

---

### Exercise 2 — Countries with Highest Churn
Grouped by `Country` to compute churn rate and average LTV. Filtered to countries with at least 200 customers and sorted by churn rate descending — highlighting the highest-risk markets.

---

### Exercise 3 — Cohort Analysis by Signup Quarter & Tenure
**Feature engineering:** Created a `tenure_bin` column bucketing membership years into:
- `<1y` — less than 1 year
- `1–3y` — 1 to 3 years
- `3–5y` — 3 to 5 years
- `5y+` — 5 or more years

**Cohort table:** For each `(Signup_Quarter, tenure_bin)` pair, computed number of customers, average churn rate, and mean LTV — enabling segment-level retention analysis.

---

### Exercise 4 — City vs Country Churn Comparison
Joined city-level and country-level churn rates to compute `churn_delta` (how much a city's churn exceeds its country average). Filtered to cities with 200+ customers and ranked by highest churn delta — pinpointing unusually high-risk locations.

---

### Exercise 5 — Value Lost to Churn by Signup Quarter
Built a value-loss table grouped by `Signup_Quarter` showing:
- Total customers and churn rate
- Total LTV vs churned LTV
- Fraction of revenue lost to churn

This goes beyond simple churn rate to quantify actual financial impact per cohort.

---

## 🛠️ Technologies Used

- **PySpark (Apache Spark 3.3.0)** — distributed data processing
- **Google Colab** — cloud execution environment
- **Python 3** — scripting
- **pyspark.sql.functions** — aggregations, joins, feature engineering
- **findspark** — PySpark initialisation in Colab

---

## ▶️ How to Run

This notebook is designed to run on **Google Colab** with Spark installed at runtime.

1. **Open the notebook in Google Colab**

2. **Upload the dataset to your Google Drive**
   ```
   ecommerce_customer_churn_dataset.csv
   ```

3. **Upload Spark to your Google Drive**
   ```
   spark-3.3.0-bin-hadoop3.tgz
   ```

4. **Mount your Drive and run all cells**  
   The notebook will install Java, unpack Spark, initialise a SparkSession, and run all five exercises automatically.

---

## 👤 Author

**Israel Ajayi**  

