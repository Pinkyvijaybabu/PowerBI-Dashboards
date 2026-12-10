# ☁️ Cloud Data Pipeline Monitoring & Analytics Dashboard

## 📌 Project Overview

An interactive Power BI dashboard designed to monitor data pipeline performance, track execution status, analyse data quality issues, and evaluate pipeline reliability.

This project transforms pipeline monitoring data and validation results into meaningful visual insights, helping users identify pipeline failures, monitor data completeness, and understand data quality problems.

The dashboard is developed using Microsoft Power BI, with data generated and processed using Python and SQL.

## 🎯 Project Objectives

- Monitor overall pipeline execution performance.
- Track successful, failed, and warning pipeline runs.
- Analyse pipeline success rates.
- Monitor data completeness across pipelines.
- Identify critical, high, and medium severity issues.
- Analyse data quality validation results.
- Provide a consolidated view of pipeline health.

## 🛠️ Tools & Technologies

- **Microsoft Power BI** – Interactive dashboard development
- **Power Query** – Data transformation and preparation
- **DAX** – KPI calculations and analytical measures
- **Python** – Data generation and validation
- **SQL** – Data analysis and reporting
- **CSV** – Processed monitoring and validation datasets

## 📊 Dashboard Overview

The dashboard contains a single-page executive monitoring report.

### 1. Key Performance Indicators (KPIs)

- Total Pipeline Runs
- Successful Runs
- Failed Runs
- Pipeline Success Rate
- Data Completeness
- Average Execution Time

### 2. Pipeline Runs by Pipeline

Compares the total execution runs across different pipelines and helps identify pipeline activity.

### 3. Issue Severity Distribution

Visualizes validation issues by severity:

- Critical
- High
- Medium

### 4. Pipeline Run Status

Displays the distribution of pipeline execution statuses, including successful, failed, and warning runs.

### 5. Data Completeness by Pipeline

Compares expected and actual records to evaluate data completeness across pipelines.

### 6. Pipeline Success Rate

Compares the execution success rate of individual pipelines.

### 7. Issues by Category

Analyses different data quality issues, including missing values, duplicate records, invalid values, pipeline failures, and other validation events.

### 8. Interactive Pipeline Filter

Allows users to filter dashboard visuals by pipeline name.

## 📈 Project Monitoring Results

The dashboard uses monitoring results generated from 400 simulated pipeline runs.

| KPI | Result |
|---|---:|
| Total Pipeline Runs | 400 |
| Successful Runs | 343 |
| Failed Runs | 34 |
| Warning Runs | 23 |
| Pipeline Success Rate | 85.75% |
| Record Completeness | 98.46% |
| Average Execution Time | 471.64 seconds |
| Total Validation Issues | 214 |

### Issue Severity Breakdown

| Severity | Issues |
|---|---:|
| Critical | 36 |
| High | 40 |
| Medium | 138 |
| **Total** | **214** |

## 💡 Business Value

This dashboard demonstrates how business intelligence can improve data pipeline observability and data quality monitoring.

It helps users:

- Identify pipeline execution failures.
- Monitor operational performance.
- Compare pipeline reliability.
- Detect data quality problems.
- Track missing and invalid records.
- Understand issue severity and distribution.
- Support data-driven monitoring decisions.

## 📂 Dashboard Data Sources

The dashboard uses processed datasets from the Cloud Data Pipeline Monitoring project:

- `pipeline_performance.csv`
- `issue_summary.csv`
- `validation_issues.csv`
- `pipeline_logs.csv`

## 🚀 How to Use

1. Download the Power BI `.pbix` report.
2. Open it using Microsoft Power BI Desktop.
3. Connect or refresh the source CSV datasets if prompted.
4. Explore KPI cards and charts.
5. Use the pipeline filter to analyse individual pipelines.

## 📌 Project Information

| Attribute | Details |
|---|---|
| Project Name | Cloud Data Pipeline Monitoring & Data Quality Analytics |
| Project Type | Business Intelligence Dashboard |
| Domain | Data Analytics / Data Engineering |
| Dashboard Tool | Microsoft Power BI |
| Data Processing | Python |
| Query Language | SQL |
| Report Pages | 1 |
| Dataset | Simulated Pipeline Monitoring Data |
| Status | Completed |

---

**Developed as part of my Data Analytics and Business Intelligence portfolio.**
