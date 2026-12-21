
<div align="center">

# 🍽️ Swiggy Sales Analytics

### End-to-End Data Engineering & Business Intelligence

**Microsoft Fabric | SQL | Power BI | Data Analytics**

<p>
  <img src="https://img.shields.io/badge/Microsoft_Fabric-Data_Engineering-purple?style=for-the-badge&logo=microsoftazure" />
  <img src="https://img.shields.io/badge/Power_BI-Business_Intelligence-yellow?style=for-the-badge&logo=powerbi" />
  <img src="https://img.shields.io/badge/T--SQL-Data_Transformation-blue?style=for-the-badge&logo=microsoftsqlserver" />
  <img src="https://img.shields.io/badge/ETL-Data_Pipeline-green?style=for-the-badge" />
</p>

<p>
  Transforming raw data into meaningful business insights through modern data engineering and interactive analytics.
</p>

</div>

---

## 📌 Project Overview

The **Swiggy Sales Analytics Project** is an end-to-end Data Engineering and Business Intelligence solution developed using Microsoft Fabric, T-SQL, and Power BI.

The project focuses on transforming raw restaurant and order data into structured analytical datasets to uncover insights into sales performance, order distribution, restaurant ratings, and geographical trends.

Microsoft Fabric provides the data engineering environment for ingestion, transformation, and analytical storage, while Power BI enables interactive business reporting through KPIs, visualizations, and dynamic filters.

The solution demonstrates how data engineering and business intelligence can work together to improve data quality, simplify analysis, and support informed business decisions.

## 🎯 Business Problem

Raw business data often contains inconsistencies, duplicate records, and information distributed across different analytical entities, making it difficult to monitor performance and extract meaningful insights.

This project addresses these challenges by developing a structured analytics workflow that transforms raw data into reliable, report-ready datasets.

### Business Objectives

- Monitor overall sales and order performance.
- Identify sales trends and changes in business activity.
- Analyze restaurant ratings and rating distributions.
- Compare restaurant performance across geographical locations.
- Explore restaurant and dish-level performance.
- Improve data reliability through SQL-based validation and duplicate management.
- Develop an interactive dashboard for business performance monitoring.

## ✨ Project Highlights

| Component | Highlights |
|---|---|
| Data Engineering | Data ingestion, transformation, and structured storage |
| Data Quality | SQL validation, duplicate identification, and cleaning |
| Data Warehousing | Analytical tables and structured data organization |
| Business Intelligence | Interactive Power BI dashboard |
| KPI Analytics | Sales, orders, ratings, and geographical performance |
| Data Visualization | Business trends, comparisons, and performance analysis |

## 📊 Dashboard Analytics

The Power BI dashboard provides a consolidated view of Swiggy's business performance through KPI cards, analytical visuals, and interactive filters.

### Key Performance Indicators

| KPI | Business Value |
|---|---|
| 💰 Total Sales | Measures overall recorded sales |
| 📦 Total Orders | Tracks order volume |
| ⭐ Average Rating | Evaluates average restaurant ratings |
| 📝 Rating Count | Measures recorded rating activity |
| 📍 Location Performance | Compares geographical business performance |
| 📈 Sales Trends | Identifies changes in sales over time |

### Visualizations & Analysis

| Visualization | Analytical Objective |
|---|---|
| KPI Cards | Monitor overall business performance |
| Sales Trend Analysis | Identify sales patterns and changes |
| Order Analysis | Evaluate order volume and distribution |
| Restaurant Performance | Compare restaurant sales and ratings |
| Location Analysis | Identify geographical performance patterns |
| Rating Analysis | Understand restaurant rating distribution |
| Interactive Tables | Explore detailed business records |

## 🎛️ Interactive Dashboard Features

- Dynamic KPI cards for performance monitoring.
- Date-based filtering for period-wise analysis.
- Location-based slicers for geographical comparisons.
- Restaurant-level analysis where supported by the data model.
- Interactive filtering and cross-highlighting.
- Detailed data views for deeper business analysis.
- Dynamic visual updates based on report selections.

## 🏗️ Data Engineering Architecture

The project follows a structured data engineering and business intelligence workflow using Microsoft Fabric.

```mermaid
flowchart TD

    A["📂 Raw Swiggy Dataset"]

    B["🏞️ Microsoft Fabric Lakehouse"]

    C["🧹 Data Cleaning & Transformation"]

    D["🔄 ETL Pipeline"]

    E["🏢 Microsoft Fabric Warehouse"]

    F["🗄️ Analytical Data Model"]

    G["📊 Power BI Semantic Model"]

    H["📈 Interactive Analytics Dashboard"]

    I["💡 Business Insights"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I

    style A fill:#3F2739,color:#FFFFFF,stroke:#895051
    style B fill:#3F2739,color:#FFFFFF,stroke:#895051
    style C fill:#804E69,color:#FFFFFF,stroke:#895051
    style D fill:#804E69,color:#FFFFFF,stroke:#895051
    style E fill:#3F2739,color:#FFFFFF,stroke:#895051
    style F fill:#3F2739,color:#FFFFFF,stroke:#895051
    style G fill:#895051,color:#FFFFFF,stroke:#895051
    style H fill:#804E69,color:#FFFFFF,stroke:#895051
    style I fill:#3F2739,color:#FFFFFF,stroke:#895051
```

### Architecture Components

**1. Data Source**

- Raw Swiggy restaurant and order dataset.
- Source data used for analytical processing.

**2. Microsoft Fabric Lakehouse**

- Data ingestion and storage.
- Initial data preparation and transformation.
- Lakehouse-based data processing.

**3. Data Transformation**

- Data cleaning and validation.
- SQL-based transformation logic.
- Duplicate identification and management.
- Preparation of structured analytical datasets.

**4. Microsoft Fabric Warehouse**

- Structured analytical data storage.
- SQL-based querying and data validation.
- Organization of analytical tables.
- Preparation of data for business reporting.

**5. Power BI**

- Data modeling and KPI development.
- DAX-based analytical calculations.
- Interactive dashboard development.
- Business performance visualization.

## 🗄️ Data Model

The analytical data model follows a fact-and-dimension approach to support structured business reporting and analytical queries.

### Fact Table

| Table | Description |
|---|---|
| `fact_order` | Order-level records, business measures, and relevant dimension keys |

### Dimension Tables

| Table | Description |
|---|---|
| `dim_date` | Date-based reporting and trend analysis |
| `dim_location` | Geographical analysis |
| `dim_restaurant` | Restaurant-level reporting |
| `dim_dish` | Dish-level reporting |

The final data model reflects the tables implemented in the Fabric Warehouse.

## 💻 SQL Development & Data Quality

SQL and T-SQL are used for data preparation, validation, analytical processing, and database development.

### SQL Development Activities

- Database schema and table management.
- Data profiling and record-count validation.
- Duplicate identification using `ROW_NUMBER()`.
- Common Table Expressions (CTEs) for structured query development.
- Data cleaning and transformation.
- Date conversion and validation.
- Stored procedures for reusable SQL operations.
- Table-valued functions for analytical reporting, where implemented.
- SQL queries for business performance analysis.

### Data Quality Objectives

- Identify duplicate records.
- Improve data consistency.
- Validate data types and date values.
- Maintain reliable analytical datasets.
- Prepare structured data for reporting.

## 🛠️ Technology Stack

<div align="center">

| Technology | Role in Project |
|---|---|
| Microsoft Fabric | Unified data engineering and analytics |
| Fabric Lakehouse | Data ingestion and preparation |
| Fabric Warehouse | Structured analytical storage |
| T-SQL | Data transformation and validation |
| ETL Pipelines | Data movement and workflow orchestration |
| Power BI | Interactive dashboards and reporting |
| DAX | KPI calculations and analytical measures |
| Power Query | Data transformation, where used |

</div>

## 🖼️ Dashboard Preview

### Swiggy Sales Analytics Dashboard

<p align="center">
  <img
    src="https://github.com/user-attachments/assets/16643bd2-0003-4acf-a3c1-876bba0e10f5"
    width="100%"
    alt="Swiggy Sales Analytics Power BI Dashboard"
  />
</p>

<p align="center">
  <i>Interactive business intelligence dashboard built using Power BI.</i>
</p>

## 📁 Repository Structure

```text
swiggy-sales-analytics/
│
├── README.md
│
├── sql/
│   └── T-SQL-Swiggy.sql
│
├── warehouse/
│   └── Swiggy_DW/
│
├── pipelines/
│   └── LH-to-WH/
│
├── powerbi/
│   └── Swiggy-Analysis.pbix
│
└── screenshots/
    └── dashboard-overview.png
```

## 🚀 How to Explore the Project

1. Clone or download the GitHub repository.
2. Review the SQL scripts to understand data transformation and validation.
3. Explore the available Fabric Warehouse and pipeline artifacts.
4. Open the Power BI report using Power BI Desktop.
5. Explore dashboard KPIs, visualizations, and interactive filters.
6. Configure the appropriate data connections and permissions if reproducing the project.

### Prerequisites

- Microsoft Fabric workspace with appropriate permissions.
- Power BI Desktop.
- Access to the source dataset.
- Compatible SQL environment for reviewing SQL scripts.

## 🧠 Skills Demonstrated

<p>
  <img src="https://img.shields.io/badge/Data_Engineering-Workflow-purple" />
  <img src="https://img.shields.io/badge/Microsoft_Fabric-Lakehouse_%26_Warehouse-blue" />
  <img src="https://img.shields.io/badge/SQL-T--SQL-orange" />
  <img src="https://img.shields.io/badge/Power_BI-Analytics-yellow" />
  <img src="https://img.shields.io/badge/DAX-KPI_Development-green" />
</p>

- Microsoft Fabric Lakehouse & Warehouse
- Data Engineering and ETL Workflows
- SQL & T-SQL Development
- Data Cleaning and Data Quality Validation
- Duplicate Detection and Management
- Fact and Dimension Modeling
- Power BI Dashboard Development
- DAX and Analytical Calculations
- KPI Development and Business Reporting
- Data Visualization and Business Analysis

## 👩‍💻 Author

<div align="center">

### Madiha Khan

**Data Analyst | Data Engineering | Business Intelligence**

<p>
  <a href="https://linkedin.com/in/madiha-khan06">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-blue?style=for-the-badge&logo=linkedin" />
  </a>

  <a href="https://github.com/madiha-khan-06">
    <img src="https://img.shields.io/badge/GitHub-Explore-black?style=for-the-badge&logo=github" />
  </a>
</p>

</div>

---

<div align="center">

**⭐ If you find this project useful, consider giving the repository a star!**

*Built with Microsoft Fabric, SQL, Power BI, and a passion for data analytics.*

</div>
