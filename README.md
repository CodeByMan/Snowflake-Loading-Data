# ❄️ Snowflake Loading Data

<div align="center">

<h1>❄️ Snowflake Loading Data</h1>

<img src="img/flow.png" alt="Snowflake Data Loading Flow" width="900"/>

<p>
<img src="https://img.shields.io/badge/Snowflake-Data%20Warehouse-blue">
<img src="https://img.shields.io/badge/AWS%20S3-Cloud%20Storage-orange">
<img src="https://img.shields.io/badge/SQL-Data%20Loading-green">
<img src="https://img.shields.io/badge/SnowSQL-CLI-purple">
<img src="https://img.shields.io/badge/Data%20Engineering-ETL-red">
</p>

</div>

## 📌 Project Overview

This project demonstrates how to load data into **Snowflake** using cloud storage and SQL-based data loading steps. It covers the basic workflow of preparing CSV files, using AWS S3 policies/trust policies, writing Snowflake SQL scripts, and loading structured data into Snowflake tables.

The project is part of my Cloud Data Engineering learning journey and focuses on practical Snowflake data loading concepts.

## 🎯 Objective

The main objective of this project is to understand and implement the process of loading CSV data into Snowflake.

This project covers:

- Creating and using Snowflake SQL objects
- Loading CSV files into Snowflake tables
- Understanding Snowflake stages and data loading workflow
- Using AWS S3-related policies for cloud data access
- Practicing SnowSQL and SQL scripts

## 🧰 Project Workflow

1. **Prepare Data Files**
   - CSV files are stored inside the `data/` folder.

2. **Configure Cloud Access**
   - AWS S3 policy and trust policy files are included for access configuration reference.

3. **Write Snowflake SQL**
   - SQL commands are written in `snowflake intro.sql`.

4. **Load Data into Snowflake**
   - Data is loaded from source files/cloud storage into Snowflake tables.

5. **Validate Data**
   - SQL queries are used to check and verify loaded data.

## 🖼️ Project Screenshots

### Data Loading Flow

<img src="img/flow.png" alt="Snowflake Loading Flow" width="900"/>

### SnowSQL

<img src="img/snowsql.png" alt="SnowSQL Screenshot" width="900"/>

## 🛠️ Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| Snowflake | Cloud data warehouse |
| SnowSQL | Snowflake command-line usage |
| SQL | Data loading and querying |
| AWS S3 | Cloud storage integration |
| CSV | Source data format |
| IAM Policies | Access control reference |

## 📁 Project Structure

```text
Snowflake-Loading-Data/
│
├── data/
│   ├── customer_detail.csv
│   ├── TSLA.csv
│   └── TSLAmodified.csv
│
├── img/
│   ├── flow.png
│   └── snowsql.png
│
├── snowflake intro.sql
├── s3 policy.txt
├── trust-policy.txt
│
├── README.md
├── LICENSE
└── .gitignore
```

## 📄 Files Included

- **SQL Script:** `snowflake intro.sql`
- **AWS S3 Policy:** `s3 policy.txt`
- **Trust Policy:** `trust-policy.txt`
- **Datasets:** `customer_detail.csv`, `TSLA.csv`, `TSLAmodified.csv`
- **Images:** `flow.png`, `snowsql.png`
- **Documentation:** `README.md`
- **License:** `LICENSE`
- **Git Ignore:** `.gitignore`

## 🚀 How to Use This Project

### 1. Clone the repository

```bash
git clone https://github.com/CodeByMan/Snowflake-Loading-Data.git
```

### 2. Open the project folder

```bash
cd Snowflake-Loading-Data
```

### 3. Review the SQL script

Open:

```text
snowflake intro.sql
```

### 4. Review sample data

CSV files are available inside:

```text
data/
```

### 5. Review cloud access policy examples

Policy reference files:

```text
s3 policy.txt
trust-policy.txt
```

## ⚠️ Important Note

Before running the SQL script in your own Snowflake account, update database names, schema names, stage names, file paths, credentials, and integration settings according to your environment.

Do not upload real secrets, passwords, access keys, or private credentials to GitHub.

## ✅ Final Conclusion

This project provides a practical introduction to loading data into Snowflake using SQL and cloud data engineering concepts. It is useful for learning Snowflake stages, CSV loading, cloud storage integration, and basic data warehouse workflows.

## 👤 Author

**Muhammad Ali Nawaz**  
Cloud Data Engineer

---

## 📄 License

This project is licensed under the [MIT license](LICENSE).

---

<p align="center">
  <b>⭐ If you like this project, consider starring the repository!</b>
</p>
