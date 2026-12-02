# 🚀 NYC Payroll Data Integration using Azure Data Factory

## 📌 Project Overview

This project focuses on building an end-to-end automated payroll data integration pipeline using Microsoft Azure services.

The solution integrates NYC Payroll data (2020 & 2021) with Azure Data Lake Storage Gen2, Azure SQL Database, and Azure Synapse Analytics using Azure Data Factory.

The main objective is to automate data ingestion, transformation, and movement while preparing structured payroll data for analytics.

## 🏗️ Azure Services & Technologies

- **Azure Data Factory (ADF)** – Data integration and pipeline orchestration.
- **Azure Data Lake Storage Gen2 (ADLS)** – Cloud-based data storage.
- **Azure SQL Database** – Structured data storage and staging.
- **Azure Synapse Analytics** – Analytics and data querying.

## ⚙️ Project Implementation

### Step 1: Prepare the Data Infrastructure
- Configured the required Azure resources.
- Prepared Azure Data Lake Storage Gen2 and Azure SQL Database.

### Step 2: Create Linked Services
- Created Linked Services to connect ADLS Gen2 and Azure SQL Database with Azure Data Factory.

### Step 3: Create Datasets
Created multiple datasets for:

- Agency Master Data
- Employee Master Data
- Title Master Data
- NYC Payroll 2020 & 2021 Files
- Azure SQL Payroll, Agency, Employee, and Title Tables

### Step 4: Create Mapping Data Flows
- Developed Mapping Data Flows to integrate and transform data.
- Used Union transformations to combine payroll datasets.
- Applied Derived Column transformations for calculated fields.

### Step 5: Data Aggregation and Parameterization

Created a calculated column:

**TotalPaid = RegularGrossPaid + TotalOTPaid + TotalOtherPay**

This calculates the total payment by combining regular gross pay, overtime pay, and other payments.

### Step 6: Pipeline Creation
- Designed Azure Data Factory Pipelines.
- Integrated Execute Data Flow activities.
- Automated the data movement and transformation process.

### Step 7: Trigger and Monitor Pipeline
- Configured pipeline execution.
- Monitored pipeline runs to track execution status.

### Step 8: Verify Pipeline Run Artifacts
- Queried destination Azure SQL/Synapse tables.
- Validated transformed payroll data.
- Verified data stored in Azure Data Lake Storage Gen2.

## 🔄 Project Workflow

1. Source payroll files (2020 & 2021).
2. Store source data in ADLS Gen2.
3. Connect Azure resources using ADF Linked Services.
4. Create datasets for source and destination tables.
5. Transform and integrate data using Mapping Data Flows.
6. Calculate TotalPaid using Derived Columns.
7. Execute pipelines to automate data integration.
8. Validate the final data in destination tables.

## 🛠️ Key Concepts Implemented

- ETL/ELT Data Pipelines
- Data Ingestion and Integration
- Azure Cloud Storage
- Mapping Data Flows
- Data Transformation
- Union and Derived Column Transformations
- Pipeline Orchestration
- Data Validation and Monitoring

## 🎯 Project Outcomes

Successfully developed an automated payroll data integration workflow using Azure Data Factory.

Gained hands-on experience in connecting multiple Azure services, building data transformation workflows, automating pipelines, and validating structured payroll data for analytics.

## 👨‍💻 Author

**Abhishek Yadav**

AI & Data Science Graduate | Azure Data Services | Aspiring Data Engineer

🔗 GitHub: https://github.com/abhishek-yadav-96
