# 🛍️ Nova Retail – End-to-End Data Analytics Project

## 📌 Project Overview

Nova Retail is an end-to-end data analytics project focused on analyzing retail business operations, sales performance, customer behavior, product performance, payments, and returns.

The project uses a relational retail dataset consisting of seven interconnected tables. It demonstrates how raw business data can be transformed into meaningful insights using SQL, Python, data cleaning, exploratory data analysis, and Power BI.

The objective is to understand retail performance, identify important business patterns, and present actionable insights that can support data-driven decision-making.

## 🎯 Project Objectives

- Analyze overall retail sales and revenue performance.
- Understand customer and product-related trends.
- Evaluate discount strategies and their impact on sales.
- Analyze order fulfillment and payment statuses.
- Examine product returns and operational performance.
- Estimate gross profit and identify business opportunities.
- Build an interactive Power BI dashboard for business reporting.

## 🗂️ Dataset Overview

**Dataset:** Nova Retail Dataset  
**Source:** Synthetically generated using Python.

The dataset consists of seven interconnected tables:

| Table | Description |
|---|---|
| Cities | City-level information |
| Customers | Customer details |
| Products | Product information |
| Orders | Order transaction records |
| Order Items | Individual products within orders |
| Payments | Payment transaction details |
| Returns | Product return records |

### Dataset Size

| Table | Records |
|---|---:|
| Cities | 12 |
| Customers | 4,999 |
| Products | 497 |
| Orders | 24,988 |
| Order Items | 49,646 |
| Payments | 24,987 |
| Returns | 2,470 |

## 🛠️ Tools & Technologies

- **Python** – Database generation and data analysis
- **Pandas** – Data cleaning and manipulation
- **NumPy** – Numerical operations
- **Jupyter Notebook** – Interactive analysis environment
- **MySQL** – Database management and SQL analysis
- **Power BI** – Interactive dashboard and visualization
- **DAX** – Measures and business calculations
- **Git & GitHub** – Version control and project documentation

## 🔄 Project Workflow

### 1. Database Generation

- Generated a synthetic retail dataset using Python.
- Created seven interconnected tables.
- Introduced data anomalies to simulate real-world data quality challenges.
- Prepared the datasets for SQL-based exploration and analysis.

### 2. SQL Data Exploration

Used SQL to:
- Explore table structures and records.
- Examine relationships between datasets.
- Identify missing values and data inconsistencies.
- Understand the overall structure of the retail database.

### 3. Data Cleaning & Processing

- Identified and handled data quality issues.
- Cleaned the original datasets.
- Prepared separate cleaned CSV files.
- Organized the processed data into analysis-ready tables.

### 4. Exploratory Data Analysis (EDA)

Used Python and Pandas to explore different aspects of the retail business:

- Sales performance
- Customer distribution
- Product categories
- Order statuses
- Payment statuses
- Returns and inventory-related information

### 5. Sales & Business Analysis

Performed analytical calculations to understand:

- Gross sales
- Discount amounts
- Net sales
- Estimated gross profit
- Order distribution
- Payment performance

### 6. Power BI Dashboard

Developing an interactive retail sales dashboard using Power BI.

The dashboard focuses on:
- Key Performance Indicators (KPIs)
- Sales overview
- Revenue performance
- Business performance monitoring
- Data-driven visual reporting

## 🚀 Getting Started & Data Import Guide

Follow these steps to set up the project and import the datasets correctly.

### Step 1: Clone the Repository

```bash
git clone https://github.com/NandiniPandey20/nova-retail-data-analytics.git

cd nova-retail-data-analytics
```

### Step 2: Understand the Dataset Folders

The repository contains two versions of the datasets:

| Folder | Purpose |
|---|---|
| `TABLES/` | Original datasets generated using Python |
| `Cleaned_Tables/` | Cleaned datasets prepared for analysis |

**Important:** Both folders contain CSV files with identical names but different data states.

- Use `TABLES/` when you want to explore the original data or reproduce the cleaning process.
- Use `Cleaned_Tables/` when you want to work with the processed datasets for Python analysis and Power BI.

Do not import both versions into the same database tables.

### Step 3: Set Up the Database

1. Open MySQL Workbench.
2. Connect to your MySQL server.
3. Create a new database/schema for the project.

```sql
CREATE DATABASE nova_retail;
USE nova_retail;
```

4. Create the required table structures using the project's database schema or table-creation scripts.
5. Make sure the column names and data types match the CSV files.

### Step 4: Import the CSV Files

Use MySQL Workbench's **Table Data Import Wizard** to import the CSV files.

Recommended import order:

| Order | Table | File Path |
|---:|---|---|
| 1 | Cities | `TABLES/cities.csv` |
| 2 | Customers | `TABLES/customers.csv` |
| 3 | Products | `TABLES/products.csv` |
| 4 | Orders | `TABLES/orders.csv` |
| 5 | Order Items | `TABLES/order_items.csv` |
| 6 | Payments | `TABLES/payments.csv` |
| 7 | Returns | `TABLES/returns.csv` |

This order is intended to load the referenced parent records before dependent transaction records, assuming the database schema uses the corresponding foreign-key relationships.

**For cleaned data:** Follow the same order, but replace `TABLES/` with `Cleaned_Tables/`.

During import:
- Select the correct database.
- Select the corresponding CSV file.
- Match CSV columns with database table columns.
- Ensure the first row is treated as column headers.
- Verify data types and date formats.
- Complete the import and check the imported record counts.

### Step 5: Run SQL Queries

Navigate to the `SQL/` directory.

Execute the SQL scripts in their intended sequence to explore, clean, and analyze the retail data.

You can use the SQL queries to investigate data quality, product performance, sales trends, and other business questions.

### Step 6: Perform Python Analysis

Navigate to:

`Python_Analysis/01_exploratory_data_analysis.ipynb`

1. Open the notebook using Jupyter Notebook or JupyterLab.
2. Install the required Python libraries if needed.

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

3. Update dataset paths if your local directory differs.
4. Run the notebook cells sequentially.
5. Explore the analysis, calculations, and visualizations.

Use the cleaned datasets as the primary input for analysis.

### Step 7: Explore the Power BI Dashboard

Navigate to the `PowerBI_Dashboard/` folder.

1. Open the `.pbix` file using Power BI Desktop.
2. If prompted, update the data source paths to your local `Cleaned_Tables/` directory.
3. Refresh the data.
4. Explore the dashboard, KPIs, and visualizations.

## 📊 Key Analytical Findings

Some results obtained during the analysis:

| Metric | Result |
|---|---:|
| Net Sales | ₹109.81 Crore |
| Estimated Gross Profit | ₹24.11 Crore |
| Delivered Orders | 14,910 |
| Shipped Orders | 4,608 |
| Processing Orders | 2,938 |
| Cancelled Orders | 2,532 |
| Paid Payments | 20,536 |
| Pending Payments | 2,467 |
| Failed Payments | 1,984 |

*Figures are based on the project's analytical calculations.*

## 📁 Project Structure

```text
nova-retail-data-analytics/
│
├── SQL/
│   └── SQL query files
│
├── TABLES/
│   ├── cities.csv
│   ├── customers.csv
│   ├── products.csv
│   ├── orders.csv
│   ├── order_items.csv
│   ├── payments.csv
│   └── returns.csv
│
├── Cleaned_Tables/
│   ├── cities.csv
│   ├── customers.csv
│   ├── products.csv
│   ├── orders.csv
│   ├── order_items.csv
│   ├── payments.csv
│   └── returns.csv
│
├── database_generation/
│   ├── Python database generation scripts
│   └── .gitignore
│
├── Python_Analysis/
│   └── 01_exploratory_data_analysis.ipynb
│
├── PowerBI_Dashboard/
│   ├── Nova_Retail_Dashboard.pbix
│   └── Screenshots/
│       └── sales_overview.png
│
└── README.md
```

## 💡 Business Value

This project demonstrates how data analytics can help retail businesses:

- Monitor sales and profitability.
- Understand customer and product performance.
- Evaluate discounting strategies.
- Track order fulfillment and payment issues.
- Identify operational patterns.
- Make informed business decisions through dashboards.


## 🚀 Skills Demonstrated

Python | Pandas | NumPy | SQL | MySQL | Power BI | DAX | Data Cleaning | Exploratory Data Analysis | Business Analytics | Data Visualization

## 👩‍💻 Author

**Nandini Pandey**

B.Tech Computer Science – Data Science Specialization

[LinkedIn](https://www.linkedin.com/in/nandini-pandey-306511421/) | [GitHub](https://github.com/NandiniPandey20)

---

*This project was developed for learning and portfolio demonstration purposes. The dataset is synthetically generated.*
