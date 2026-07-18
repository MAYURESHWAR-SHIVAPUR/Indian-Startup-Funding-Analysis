# 🛒 Retail Sales Intelligence Pipeline

An end-to-end data analytics project on Indian retail sales (2022–2025) using Python for data cleaning, EDA & SQL pipeline, and Power BI for interactive multi-page dashboard with star schema data modeling.

---

## 📌 Problem Statement

Analyzing 5,000+ retail sales transactions across 5 major Indian cities to uncover insights on:
- Which cities and regions are driving the most revenue and profit?
- How are customers buying — online or in-store
- Which product categories and brands have the highest return rates?
- Is discounting helping sales or hurting profit margins?
- How has revenue and profit trended year over year from 2022 to 2025?

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data Cleaning, EDA & SQL Pipeline |
| Pandas | Data Manipulation & Transformation |
| Matplotlib & Seaborn | Exploratory Data Visualizations |
| SQLite | Database Storage & SQL Querying |
| Power BI | Interactive Multi-Page Dashboard |
| DAX | Custom Measures & KPI Calculations |
| Jupyter Notebook | Development Environment |
| GitHub | Version Control |

---

## 📁 Project Structure

```
retail-sales-intelligence-pipeline/
│
├── Data/
│   ├── retail_store_multiyear_dataset.xlsx   # Original raw dataset
│   └── Cleaned_retail_store.csv              # Cleaned & transformed data
│
├── Database/
│   └── retail_sales.db                       # SQLite database
│
├── Notebooks/
│   ├── cleaning.ipynb                        # Data cleaning & transformation
│   ├── load_to_db.ipynb                      # CSV to SQLite pipeline
│   ├── sql_queries.ipynb                     # Business SQL queries
│   └── eda_graphs.ipynb                      # EDA visualizations
│
├── Dashboard/
│   └── retail_sales_intelligence.pbix        # Power BI dashboard
│
├── Visuals/
│   ├── yearly_revenue.png
│   ├── revenue_by_city.png
│   ├── revenue_by_category.png
│   ├── channel_split.png
│   ├── return_rate.png
│   └── discount_vs_profit.png
│
└── README.md
```

---

## 🔄 Project Pipeline

```
Raw Excel File
      ↓
Python (cleaning.ipynb) — clean, transform, add Revenue & Profit columns
      ↓
CSV Export (Cleaned_retail_store.csv)
      ↓
Python (load_to_db.ipynb) — load into SQLite database
      ↓
SQL Queries (sql_queries.ipynb) — extract business insights
      ↓
EDA Graphs (eda_graphs.ipynb) — visualize with matplotlib & seaborn
      ↓
Power BI Dashboard — interactive star schema dashboard
```

---

## 🗄️ Data Model — Star Schema

The Power BI dashboard uses a **Star Schema** with one fact table and four dimension tables:

| Table | Type | Key Columns |
|---|---|---|
| Fact Table | Fact | order_id, unit_price, discount_price, cost_price, revenue, profit, quantity, return_flag |
| dim_customer | Dimension | customer_id, customer_name, city, region |
| dim_product | Dimension | product_name, category, brand |
| dim_store | Dimension | store_id, store_name, channel, payment_mode |
| dim_date | Dimension | order_date, year, month, month_name, date, day_name |

All dimension tables join to fact table as **1 to many** relationships.

---

## 📊 Dashboard Pages

| Page | Title | Description |
|---|---|---|
| 1 | Business Overview | KPI cards, yearly & monthly revenue trends, YoY growth |
| 2 | City & Region Analysis | Map visual, city-wise revenue, profit, return rate |
| 3 | Channel & Payment Behaviour | Online vs Store split, payment mode preferences by city |
| 4 | Returns & Discount Impact | Return rate by category/brand, discount vs profit analysis |

---

## 🔍 Key Insights

- **Electronics** category generates the highest revenue but also has the highest return rate — suggesting quality or expectation mismatch
- **Online channel** drives higher average order value than in-store purchases
- **Cash** is the most preferred payment mode across all 5 cities
- **Heavy discounts (21%+)** show significantly lower profit margins — discounting strategy needs review
- **Bangalore** leads in revenue while **Chennai** shows the highest return rate
- Revenue has shown consistent YoY growth from 2022 to 2025 with a seasonal spike every Q4

---

## 🧹 Data Cleaning Steps

1. Loaded raw Excel file using pandas
2. Standardized all column names to lowercase with underscores
3. Converted `order_date` to proper datetime format
4. Extracted `year`, `month`, `month_name`, `day`, `date` columns from order date
5. Renamed `discount_pct` to `discount_price` and verified decimal format (0.10 = 10%)
6. Added calculated columns — `Revenue = quantity × unit_price × (1 - discount_price)`
7. Added calculated column — `Profit = revenue - (cost_price × quantity)`
8. Verified zero null values across all 25 columns
9. Exported cleaned data to CSV for SQL pipeline

---

## 🗃️ SQL Queries Covered

| Query | Business Question |
|---|---|
| Total Revenue, Profit, Orders | Overall business health |
| Revenue by City | Which city performs best |
| Revenue by Category | Top performing product categories |
| Online vs Store Channel | Channel performance comparison |
| Yearly Revenue Trend | YoY growth analysis |
| Return Rate by Category | Which categories have most returns |
| Top 5 Brands by Revenue | Brand performance ranking |
| Payment Mode Preference | Most used payment methods |

---

## 📷 EDA Graphs (Python)

> Generated using Matplotlib & Seaborn in `eda_graphs.ipynb`

### Yearly Revenue Trend
![Yearly Revenue](Visuals/yearly_revenue.png)

### Revenue by City
![City Revenue](Visuals/revenue_by_city.png)

### Revenue by Category
![Category Revenue](Visuals/revenue_by_category.png)

### Online vs Store Split
![Channel Split](Visuals/channel_split.png)

### Return Rate by Category
![Return Rate](Visuals/return_rate.png)

### Discount vs Profit
![Discount vs Profit](Visuals/discount_vs_profit.png)

---

## 📷 Power BI Dashboard Screenshots

### Page 1 — Business Overview
![Overview](Visuals/dashboard_overview.png)

### Page 2 — City & Region Analysis
![City Analysis](Visuals/dashboard_city.png)

### Page 3 — Channel & Payment Behaviour
![Channel](Visuals/dashboard_channel.png)

### Page 4 — Returns & Discount Impact
![Returns](Visuals/dashboard_returns.png)

---

## 📂 Dataset

- **Source:** Custom generated Indian retail dataset
- **Records:** 5,000 sales transactions
- **Period:** 2022 – 2025
- **Cities:** Delhi, Mumbai, Chennai, Bangalore, Kolkata
- **Categories:** Electronics, Clothing, Grocery, Beauty, Home
- **Channels:** Online, Store
- **Payment Modes:** UPI, Card, Cash
- **Columns:** 25 columns including OrderID, OrderDate, Customer, Product, Category, Brand, Store, Channel, Payment Mode, Quantity, Price, Discount, Cost, Return Flag

---

## 👨‍💻 Author

**Mayureshwar S**
Data Analyst | Python Developer
📧 mayureshwarshivapur2004@gmail.com
🔗 [LinkedIn](https://www.linkedin.com/in/mayureshwar-shivapur-a34b25313)
🐙 [GitHub](https://github.com/MAYURESHWAR-SHIVAPUR)
