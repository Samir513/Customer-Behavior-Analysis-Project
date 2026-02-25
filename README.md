# 🛒 Customer Shopping Behavior Analysis

An end-to-end data analytics project using **Python**, **SQL Server**, and **Power BI** to analyze 3,900 consumer transactions. This project uncovers spending patterns, segmentations, and product preferences to drive data-driven business strategies.

## 📌 Project Overview
The goal of this project is to transform raw transactional data into actionable business insights. By analyzing customer demographics, purchase history, and promotional impacts, we identify key drivers of revenue and opportunities for growth in subscription models and loyalty programs.

## 🛠️ Tech Stack
*   **Data Cleaning:** Python (Pandas, NumPy)
*   **Database Management:** Microsoft SQL Server (T-SQL)
*   **Connection Bridge:** SQLAlchemy & PyODBC
*   **Visualization:** Power BI
*   **Documentation:** Jupyter Notebook

## 📊 Dataset Summary
*   **Size:** 3,900 Rows | 18 Columns
*   **Demographics:** Age, Gender, Location, Subscription Status.
*   **Purchase Info:** Item, Category, Amount, Season, Shipping Type.
*   **Behavioral Data:** Review Ratings, Discount Usage, Previous Purchase History.
*   **Data Integrity:** Handled 37 missing values in `Review Rating` using category-specific median imputation.

## 🐍 Phase 1: Exploratory Data Analysis (Python)
Performed detailed data preprocessing in a Jupyter Notebook:
*   **Cleaning:** Imputed missing values and verified data types.
*   **Standardization:** Converted all column names to `snake_case` for SQL compatibility.
*   **Feature Engineering:** 
    *   Binned ages into `age_group` (e.g., 20-29, 30-39).
    *   Calculated `purchase_frequency_days`.
    *   Streamlined promotional data by removing redundant columns.
*   **Automation:** Established a connection to **SQL Server** using SQLAlchemy to automate the data loading process.

## 🔍 Phase 2: SQL Analysis (Business Logic)
Migrated the cleaned data to SQL Server to perform advanced querying and business logic:
*   **Revenue Analysis:** Calculated total revenue split by gender and age demographics.
*   **Customer Segmentation:** Used **CTEs** and **CASE statements** to classify users into *New*, *Returning*, and *Loyal* segments.
*   **Product Performance:** Ranked top-rated products and identified "Discount Dependent" items.
*   **Category Insights:** Used **Window Functions** (`DENSE_RANK`) to find the top 3 most purchased products within every category.
*   **Behavioral Trends:** Analyzed the correlation between high purchase frequency and subscription likelihood.

## 📈 Phase 3: Power BI Dashboard
Developed an interactive dashboard connected directly to the SQL database. 
*   **Executive Summary:** High-level KPIs for Total Revenue, Avg Spend, and Total Customers.
*   **Demographic Slicers:** Ability to filter data by Age Group, Gender, and Location.
*   **Operational Metrics:** Comparison of Shipping Types and Payment Method popularity by State.

## 💡 Business Recommendations
1.  **Gender-Targeted Marketing:** Investigate the revenue gap between Male ($157k) and Female ($75k) customers to create more inclusive marketing campaigns.
2.  **Subscription Conversion:** Since subscribers and non-subscribers have the same average spend ($59), offer "Subscribers-Only" shipping discounts to increase order frequency.
3.  **Loyalty Focus:** Prioritize retention for "Returning" customers to move them into the "Loyal" segment (30+ previous purchases).
4.  **Regional Payments:** Customize checkout experiences by region (e.g., prioritizing PayPal in California and Debit Cards in Alabama).

---
## 📂 Project Structure
```text
├── Data/                   # Original and Cleaned CSV files
├── Notebooks/              # Jupyter Notebook for EDA & SQL Loading
├── SQL_Scripts/            # T-SQL queries for business questions
├── Dashboard/              # Power BI (.pbix) file
└── README.md               # Project documentation
