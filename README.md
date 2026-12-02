# Manufacturing Production & Quality Analytics

## End-to-End Data Engineering Project

An end-to-end Manufacturing Data Engineering project built using **Databricks, PySpark, Delta Lake, and Medallion Architecture** to process manufacturing operational data and generate meaningful production, machine performance, quality, and downtime insights.

The project implements automated data ingestion, data cleansing, validation, transformation, orchestration, and business reporting using Databricks.

## Project Overview

A manufacturing company operates multiple factories and production lines. Operational information about machines, production activities, quality inspections, and machine downtime is maintained in four separate CSV files.

This project integrates these datasets into a structured data engineering pipeline to improve data reliability and support manufacturing analytics.

## Technology Stack

- Databricks
- PySpark
- Python
- SQL
- Delta Lake
- Lakeflow Spark Declarative Pipelines (SDP)
- Auto Loader
- Medallion Architecture (Bronze, Silver, Gold)
- Databricks Workflows
- Databricks AI/BI Dashboard

## Source Datasets

The project uses four CSV datasets:

| Dataset | Description |
|---|---|
| machines.csv | Machine and factory information |
| production.csv | Production activities and output |
| quality_inspections.csv | Product quality inspection records |
| machine_downtime.csv | Machine downtime and maintenance information |

## Project Architecture

The project follows Medallion Architecture with three data processing layers.

### 1. Bronze Layer – Raw Data Ingestion

- Ingested four CSV files using Databricks Auto Loader.
- Used cloudFiles for incremental file ingestion.
- Preserved original source data without applying transformations.
- Added ingestion_timestamp and source_file_name metadata.
- Stored raw data as Delta streaming tables.

**Bronze Tables:**
- bronze_machines
- bronze_production
- bronze_quality_inspections
- bronze_machine_downtime

### 2. Silver Layer – Data Cleaning & Validation

- Trimmed and standardized text columns.
- Converted strings into appropriate data types.
- Validated dates, timestamps, numerical values, and business rules.
- Identified duplicate records using business keys.
- Implemented record-level data quality checks.
- Separated valid and rejected records.
- Captured validation reasons for rejected records.

**Silver Tables:**

Valid tables:
- silver_machines
- silver_production
- silver_quality_inspections
- silver_machine_downtime

Rejected records are maintained in separate Silver rejected tables for data quality analysis.

### 3. Gold Layer – Manufacturing Analytics

Created four business-ready analytical tables:

- gold_daily_production
- gold_machine_performance
- gold_quality_analysis
- gold_downtime_analysis

These tables support production, machine efficiency, product quality, and downtime reporting.

## Pipeline Implementation

Implemented the data pipeline using **Lakeflow Spark Declarative Pipelines (SDP)**.

- Defined Bronze, Silver, and Gold transformations.
- Used streaming tables for raw ingestion.
- Used materialized views for Silver and Gold transformations.
- Managed dependencies between pipeline datasets.
- Executed the pipeline through Databricks.

## Orchestration

Used **Databricks Workflows** to orchestrate pipeline execution and post-pipeline validation tasks.

## Manufacturing Analytics Dashboard

Built a three-page Databricks AI/BI Dashboard using Gold analytical tables.

### Page 1 – Production Overview

KPIs:
- Total Units Produced
- Total Ideal Units
- Output vs Ideal %
- Total Production Runs

Visualizations:
- Daily Production Trend
- Factory-wise Production
- Product-wise Production
- Product Category Production

### Page 2 – Machine Performance

KPIs:
- Total Machines
- Total Units Produced
- Total Run Minutes
- Total Downtime Minutes

Visualizations:
- Machine-wise Production
- Machine Performance Percentage
- Production Line Performance
- Machine-wise Downtime

### Page 3 – Quality & Downtime

KPIs:
- Total Inspected Units
- Total Defective Units
- Total Good Units
- Defect Rate %

Visualizations:
- Defects by Product
- Defect Type Distribution
- Downtime by Reason
- Machine-wise Downtime

## Key Business Questions Answered

1. How many units were produced?
2. What is the actual output compared with ideal production?
3. Which factory produced the highest output?
4. Which product category contributes the most production?
5. Which machine produced the highest output?
6. Which machines have the highest downtime?
7. What is the overall defect rate?
8. Which defect type occurs most frequently?
9. Which products have the highest defective units?
10. What are the major reasons for machine downtime?
11. How many records were rejected during data validation?
12. How much source data was successfully processed?

## Key Learning Outcomes

- Hands-on experience with Databricks and PySpark.
- Implementing Medallion Architecture.
- Working with Delta Lake and Auto Loader.
- Building Lakeflow Spark Declarative Pipelines.
- Implementing data quality and validation rules.
- Separating valid and rejected records.
- Creating Gold analytical datasets.
- Orchestrating pipelines using Databricks Workflows.
- Developing manufacturing analytics dashboards.

## Project Workflow

Source CSV Files → Bronze Layer → Silver Layer (Valid & Rejected) → Gold Layer → Lakeflow SDP → Databricks Workflows → AI/BI Dashboard

## Project Deliverables

- End-to-end manufacturing data engineering pipeline.
- Bronze, Silver, and Gold datasets.
- Data quality validation and rejected records.
- Lakeflow SDP pipeline.
- Databricks Workflow orchestration.
- Three-page Manufacturing Analytics Dashboard.
- Project documentation and screenshots.

---

**Project:** Manufacturing Production & Quality Analytics  
**Domain:** Manufacturing & Production  
**Platform:** Databricks  
**Architecture:** Medallion Architecture  
**Focus:** Data Engineering & Business Analytics
