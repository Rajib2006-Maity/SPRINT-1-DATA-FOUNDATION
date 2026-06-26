# 📊 Sprint 1 – Data Foundation

> **Building the Data Foundation for the Financial Analytics Platform**

Sprint 1 focuses on establishing a reliable and scalable data foundation for the financial analytics platform. The objective is to ingest, validate, clean, and store financial data from multiple sources into a centralized SQLite database that serves as the base for all future analytics and reporting.

---

# 🎯 Sprint Goal

By the end of Sprint 1, the project delivers:

* ✅ Fully populated SQLite database (`nifty100.db`)
* ✅ Data ingestion from all source files
* ✅ ETL (Extract, Transform, Load) pipeline
* ✅ Data validation framework
* ✅ Data quality checks
* ✅ Clean and standardized datasets
* ✅ Foundation for financial ratio calculations

---

# 📌 Features

### 📥 Data Ingestion

* Import financial datasets from multiple files
* Automated data loading pipeline
* Support for historical financial data

### 🔄 ETL Pipeline

* Extract raw financial data
* Transform into standardized format
* Load into SQLite database

### 🗄️ Database Design

* SQLite relational database
* Multiple normalized tables
* Optimized schema for analytics

### ✅ Data Validation

* Missing value detection
* Duplicate record removal
* Data type validation
* Integrity checks
* Constraint validation

### 📈 Data Quality Rules

* Null value validation
* Duplicate detection
* Foreign key verification
* Financial consistency checks
* Critical error reporting

### 📊 Logging & Reporting

* ETL execution logs
* Validation reports
* Data quality summaries

---

# 🛠️ Tech Stack

* Python
* SQLite
* Pandas
* NumPy
* SQL
* CSV Processing
* Git & GitHub

---

# 📂 Project Structure

```text
SPRINT-1-DATA-FOUNDATION/
│
├── data/
│   ├── raw/
│   ├── processed/
│   └── validation/
│
├── database/
│   ├── nifty100.db
│   └── schema.sql
│
├── scripts/
│   ├── data_ingestion.py
│   ├── etl_pipeline.py
│   ├── validation.py
│   ├── data_quality.py
│   └── database_loader.py
│
├── reports/
│   ├── validation_report.csv
│   ├── quality_report.csv
│   └── etl_log.txt
│
├── requirements.txt
├── README.md
└── .gitignore
```

---

# ⚙️ Installation

Clone the repository

```bash
git clone https://github.com/your-username/SPRINT-1-DATA-FOUNDATION.git
```

Navigate into the project

```bash
cd SPRINT-1-DATA-FOUNDATION
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run the ETL pipeline

```bash
python scripts/etl_pipeline.py
```

Run data validation

```bash
python scripts/validation.py
```

---

# 📊 Database Overview

The SQLite database includes:

* Company Information
* Balance Sheet
* Income Statement
* Cash Flow
* Stock Prices
* Financial Metrics
* Historical Records
* Metadata Tables
* Validation Logs
* Audit Tables

---

# ✅ Data Quality Checks

The project performs:

* Missing value checks
* Duplicate record detection
* Schema validation
* Data type verification
* Primary key validation
* Foreign key validation
* Financial consistency checks
* Null percentage analysis

---

# 📈 Deliverables

* Fully functional ETL pipeline
* Centralized SQLite database
* Automated validation scripts
* Data quality reports
* Clean financial datasets
* Reproducible data ingestion workflow

---

# 🚀 Future Work

Sprint 2 will build on this foundation by introducing:

* Financial Ratio Engine
* KPI Calculation
* CAGR Analysis
* Performance Metrics
* Automated Financial Reports

---

# 🤝 Contributing

Contributions are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Commit your changes.
4. Push the branch.
5. Submit a Pull Request.

---

# 📄 License

This project is licensed under the **MIT License**.

---

# 👨‍💻 Author

**Rajib Maity**

B.Tech CSE (AI & ML)

Data Analytics | Python | SQL | Financial Analytics

---

## ⭐ Acknowledgements

This sprint establishes the core data infrastructure required for subsequent financial analytics modules, ensuring reliable, validated, and scalable data processing.
