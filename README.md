# 🏦 Digilians Bank — Management System

> A full-cycle bank data analytics project covering database design, SQL analysis, data cleaning, exploratory data analysis (EDA), interactive dashboards, and a web application.

---

## 📌 Project Overview

**Digilians Bank Management System** is an end-to-end data analytics project that simulates a real banking environment. It covers everything from relational database design to business intelligence dashboards and interactive data exploration — demonstrating practical skills in SQL, Power BI, Python, and data storytelling.

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|------|---------|
| **SQL (MySQL / SQL Server)** | Database creation, data insertion, business queries & views |
| **Power BI** | Interactive dashboard & KPI reporting |
| **Python / Orange** | Exploratory Data Analysis (EDA) & data cleaning |
| **Excel** | Cleaned dataset storage |
| **HTML / CSS / JS** | Web application interface |
| **PowerPoint** | Project presentation |

---

## 📁 Project Structure

```
Digilians-Bank-Project/
│
├── 📄 Database creation.sql       # Full schema: tables, constraints, relationships
├── 📄 Insertion codes.sql         # Sample data insertion scripts
├── 📄 Question codes.sql          # Business queries & SQL views
│
├── 📊 Dashboardd.pbix             # Power BI interactive dashboard
├── 🖼️ Dashboard.png               # Dashboard preview screenshot
│
├── 🖼️ ERD.png                     # Entity-Relationship Diagram
├── 🖼️ Schema.png                  # Database schema visualization
│
├── 📈 EDA1_Bank.pdf               # Exploratory Data Analysis — Part 1
├── 📈 EDA1_Report.pdf             # EDA Report
├── 📈 EDA2_report.pdf             # Exploratory Data Analysis — Part 2
├── 📈 Digilians_Bank_Charts_orange.pdf  # Orange ML charts
│
├── 📦 dataclean bank.xlsx         # Cleaned & processed dataset
├── 🌐 digilians_bank_app.html     # Web application (main)
├── 🌐 digilians_bank_app (1).html # Web application (version 2)
│
├── 📑 Digilians-Bank-Project.pptx # Full project presentation
├── 📑 Digilians_Slides.pptx       # Summary slides
└── 📄 SQL_Questions.pdf           # SQL business questions document
```

---

## 🗄️ Database Design

The database `Digilians_Bank` includes the following core entities:

- **Branches** — Bank branches with location and manager info
- **Employees** — Staff linked to branches with roles and hire dates
- **Customers** — Customer profiles with credit scores and activity status
- **Accounts** — Savings, current, and loan accounts with balances
- **Transactions** — Full credit/debit transaction history

### Key SQL Features
- Relational schema with Foreign Key constraints
- Business Views (`vw_CustomerMaster`, `vw_AccountPortfolio`)
- Monthly transaction summaries & KPI queries
- Soft deletes on customer records (`deleted_at`, `is_active`)

---

## 📊 Dashboard Highlights

The Power BI dashboard covers:

- Total customers, accounts & transaction volume
- Monthly credit vs. debit net flow
- Branch performance comparison
- Customer credit score distribution
- Account type breakdown

> 📸 Preview:
> ![Dashboard Preview](Dashboard.png)

---

## 🔍 EDA Summary

Exploratory Data Analysis was performed using **Python** and **Orange**, covering:

- Data cleaning & handling missing values
- Distribution analysis of balances and credit scores
- Transaction pattern detection
- Outlier identification

---

## 👩‍💻 Author

**Aya Shaaban Gameel**
Junior Data Analyst | Chemistry Background → Data Analytics
Specializing in SQL, Power BI, Python & Applied AI in Healthcare

[![Portfolio](https://img.shields.io/badge/Portfolio-Visit-blue?style=flat-square)](https://preview--chem-to-code-folio.lovable.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=flat-square&logo=linkedin)](https://linkedin.com)

---

## 📃 License

This project was built as part of the **Digilians Data Analytics Program**.
For educational and portfolio purposes only.
