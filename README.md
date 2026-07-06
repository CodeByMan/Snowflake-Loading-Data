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

---

## 📌 Project Overview

This project demonstrates how to load structured CSV data into **Snowflake** using **AWS S3** and **SnowSQL**. It covers the complete workflow of configuring cloud storage access, creating Snowflake objects, loading datasets, and validating the imported data using SQL.

The project is part of my **Cloud Data Engineering** learning journey and focuses on practical Snowflake data loading techniques.

---

## 🎯 Objectives

- Learn Snowflake fundamentals
- Configure AWS S3 integration
- Load CSV data into Snowflake tables
- Execute SQL scripts for data loading
- Validate imported data
- Understand cloud-based data warehouse workflows

---

## ⚙️ Architecture

The data loading pipeline follows this workflow:

```text
CSV Files
     │
     ▼
 AWS S3 Bucket
     │
     ▼
 Snowflake Stage
     │
     ▼
 Snowflake Tables
     │
     ▼
 SQL Queries & Validation
```

---

## 📂 Project Structure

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

---

## 🔄 Workflow

1. Prepare the CSV datasets.
2. Configure AWS IAM policies and trust policy.
3. Create Snowflake database objects.
4. Upload data to AWS S3.
5. Create Snowflake stages.
6. Load data into Snowflake tables.
7. Verify loaded data using SQL queries.

---

## 🖼️ Screenshot

### SnowSQL

<img src="img/snowsql.png" alt="SnowSQL" width="900"/>

---

## 🛠️ Technologies Used

| Technology | Purpose |
|------------|---------|
| Snowflake | Cloud Data Warehouse |
| SnowSQL | Snowflake CLI |
| SQL | Data Loading & Querying |
| AWS S3 | Cloud Storage |
| CSV | Source Data |
| AWS IAM | Access Management |

---

## 🚀 Getting Started

Clone the repository:

```bash
git clone https://github.com/CodeByMan/Snowflake-Loading-Data.git
```

Move into the project directory:

```bash
cd Snowflake-Loading-Data
```

Open the SQL script:

```text
snowflake intro.sql
```

Review the datasets inside:

```text
data/
```

Review the AWS configuration files:

```text
s3 policy.txt
trust-policy.txt
```

Execute the SQL script in your own Snowflake environment.

---

## ⚠️ Important

Before running the SQL script, update the following according to your Snowflake account:

- Database name
- Schema name
- Warehouse name
- Stage name
- AWS S3 bucket
- Storage integration
- Credentials

**Never upload passwords, private keys, or access credentials to GitHub.**

---

## ✅ Learning Outcomes

Through this project, I learned how to:

- Work with Snowflake
- Configure AWS S3 access
- Load CSV data into a cloud data warehouse
- Create and use Snowflake stages
- Execute SQL scripts for ETL
- Validate imported datasets

---

## 👤 Author

**Muhammad Ali Nawaz**  
Cloud Data Engineer

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---

<p align="center">
<b>⭐ If you found this project helpful, consider giving it a star!</b>
</p>