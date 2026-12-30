# Healthcare Billing Data Engineering Pipeline
# data: https://www.kaggle.com/datasets/prasad22/healthcare-dataset

## Project Overview

This project demonstrates an end-to-end healthcare data processing pipeline using Databricks and SQL. The objective is to transform raw healthcare data into clean, structured, and business-ready data using the Medallion Architecture.

## Technologies Used

- Databricks
- SQL
- Delta Lake
- Unity Catalog
- Databricks Jobs & Workflows
- Medallion Architecture

## Dataset

The dataset contains 55,500 healthcare records, including:

- Patient demographics
- Medical conditions
- Hospital information
- Insurance providers
- Billing amounts
- Admission types
- Medications
- Test results

## Pipeline Architecture

```text
Raw CSV Dataset
       |
       v
Bronze Layer (Raw Data)
       |
       v
Silver Layer (Cleaned Data)
       |
       v
Gold Layer (Aggregated Data)
```

## Bronze Layer

**Table:** `healthcare_dataset`

The Bronze layer stores the original healthcare data.

Data inspection included:

- Previewing raw records
- Counting total records
- Inspecting column names and data types
- Identifying NULL values
- Identifying duplicate records

## Silver Layer

**Table:** `healthcare_cleaned`

The Silver layer transforms raw data into clean and structured records.

Transformations included:

- Removing exact duplicate records
- Standardizing column names
- Validating record counts
- Preserving the original Bronze table

## Gold Layer

**Table:** `healthcare_summary`

The Gold layer provides aggregated healthcare billing information for analysis.

Metrics include:

- Total records per hospital
- Total billing amount per hospital
- Average billing amount per hospital

## Pipeline Automation

A Databricks job named `Healthcare_Daily_Pipeline` was created to automate the Silver and Gold transformations.

The pipeline contains two dependent tasks:

1. `Update_Silver`
2. `Update_Gold`

The Gold task runs after the Silver task successfully completes.

The workflow was successfully tested manually and configured to run daily. Bronze ingestion is performed manually in this version.

## Data Quality Results

| Metric | Result |
|---|---:|
| Original records | 55,500 |
| Cleaned records | 54,999 |
| Excess duplicate records removed | 501 |
| NULL values identified | 0 |

## Challenges and Solutions

- Identified and removed exact duplicate records.
- Standardized column names for compatibility with Delta tables.
- Resolved table creation conflicts using `CREATE OR REPLACE TABLE`.
- Configured task dependencies to ensure transformations execute in the correct order.

## Skills Demonstrated

- SQL data transformations
- Data quality assessment
- Data cleaning
- Data aggregation
- ETL/ELT concepts
- Medallion Architecture
- Workflow automation
- Pipeline troubleshooting

## Future Improvements

- Automate Bronze data ingestion.
- Implement automated data quality validation.
- Introduce incremental data processing.
- Create a healthcare billing analytics dashboard.

## Author

Jason Menjivar

B.S. Computer Science — California State University, Dominguez Hills
