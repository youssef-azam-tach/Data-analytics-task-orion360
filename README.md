# Sales ETL Pipeline & Power BI Analytics

> **End-to-end ETL pipeline** transforming raw JSON sales data into an analytics-ready dimensional model, powering a Power BI dashboard for global sales performance analysis.

![Python](https://img.shields.io/badge/Python-3.14-3776AB?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data_Processing-150458?logo=pandas&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-Dashboard-F2C811?logo=powerbi&logoColor=black)
![License](https://img.shields.io/badge/License-MIT-green)

---

## Table of Contents

- [Overview](#overview)
- [Data Sources](#data-sources)
- [ETL Flow](#etl-flow)
- [Data Model](#data-model)
- [Forecast Integration](#forecast-integration)
- [Power BI Dashboard](#power-bi-dashboard)
- [Business Insights](#business-insights)
- [Recommendations](#recommendations)
- [Key Design Decisions](#key-design-decisions)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Future Enhancements](#future-enhancements)

---

## Overview

This project implements an end-to-end **ETL pipeline** that transforms raw sales JSON data into an analytics-ready **dimensional model**. The final model supports Power BI reporting for:

- Historical sales analysis for **2008** and **2009**
- **Actual vs Forecast** comparison
- Regional, product, and category-level insights
- Customer purchasing behavior analysis

---

## Data Sources

| Data Source | Description | Granularity |
|:--|:--|:--|
| **Sales Data** | Flattened JSON transactional dataset containing order, product, customer, and geographic attributes | Transaction level |
| **Forecast Data** | Clean forecast dataset used for Actual vs Forecast comparison | Country, Brand, Year |

---

## ETL Flow

### 1. Extract
- Loaded flattened JSON files into Pandas
- Applied **UTF-8 encoding** to ensure consistent text handling

### 2. Validate
- Validated schema fields and checked for unexpected columns
- Performed **null value checks** and **duplicate checks**
- Validated data types for numeric and date fields
- Identified high null ratios in customer attributes
- Detected that `OrderDate` needed conversion from text to datetime

### 3. Transform
- Standardized column names for consistency and easier modeling
- Converted `OrderDate` to **datetime** format
- Removed low-value or redundant columns such as `Education`, `Occupation`, `Color`, and `CustomerCode`
- Retained duplicate transactional records because there was no unique order identifier to prove they were invalid duplicates

---

## Data Model

The final design follows a **Fact Constellation** (Galaxy Schema). This design was selected because actual sales and forecast data are stored at different granularities, while still sharing common dimensions such as date, geography, and brand/product context.

| Type | Table Name | Purpose |
|:--|:--|:--|
| Dimension | `dim_product` | Product attributes and hierarchy |
| Dimension | `dim_customer` | Customer master data |
| Dimension | `dim_geography` | Geographic hierarchy |
| Dimension | `dim_date` | Calendar attributes |
| Dimension | `dim_brand` | Brand-level analysis and forecast integration |
| Fact | `fact_sales` | Transactional sales data |
| Fact | `fact_forecast` | Forecasted sales values |

<p align="center">
  <img src="Output/Data modeling.png" alt="Power BI Data Model" width="700"/>
  <br/>
  <em>Figure 1. Power BI data model showing the dimensional structure and relationships.</em>
</p>

---

## Forecast Integration

The forecast dataset was validated and integrated to enable:

- Actual vs Forecast comparison
- Trend analysis
- Regional and brand-level insights
- Performance gap analysis

> The comparison is evaluated at the common level available in both datasets: **country**, **brand**, and **year**.

---

## Power BI Dashboard

The dashboard was designed as a **one-page sales performance report**. It includes KPI cards, top product analysis, category distribution, Actual vs Forecast comparison, customer behavior, monthly trends, and country/state filtering.

> The Power BI file is available at [`Output/Sales Dashborad.pbix`](Output/Sales%20Dashborad.pbix)

---

## Business Insights

### Overall Performance

| Metric | Value |
|:--|:--|
| **Total Sales** | $42.64M |
| **2008 Sales** | $23.10M |
| **2009 Sales** | $19.55M |
| **YoY Growth** | -15.38% |

> The decline is structural rather than purely seasonal, and it is visible across most markets and categories.

### United States
- Largest market with total sales of **$34.33M**
- YoY Growth: **-18.72%**
- Top categories: Home Appliances, Computers, and Cameras & Camcorders
- Heavy reliance on Home Appliances makes the US market sensitive to demand slowdowns

### Germany
- Small market with the **sharpest decline**
- Total Sales: **$6.24M** | YoY Growth: **-49.56%**
- Actual sales in 2009 were significantly below forecast
- Represents a strategic weakness that may require pricing adjustments, cost optimization, or reduced investment

### China
- Emerging market with **strong potential**
- Total Sales: **$2.07M** (2009 sales ≈ $2.06M)
- High YoY growth is inflated due to a very low 2008 base
- Strong demand visible in Home Appliances and Computers

### Product Performance
- Best-selling products are concentrated in **Washers & Dryers** and **Refrigerators**
- Top 10 products contribute a significant share of total sales
- Overdependence on a limited product set increases revenue volatility

### Forecast vs Actual (2009)
- Actual sales **missed forecasts** across all regions
- Largest gaps observed in the **United States** and **Germany**
- Forecasting assumptions appear overly optimistic and did not fully account for market contraction

### Monthly Sales Trends
- **2008** showed strong peaks in Q2 and Q3
- **2009** showed lower peaks and weaker momentum, especially in Q4
- Q2 and Q3 remain the best-performing periods for sales and marketing focus

---

## Recommendations

| # | Action |
|:--|:--|
| 1 | Reduce exposure to Germany or re-evaluate the go-to-market strategy |
| 2 | Increase investment in China through marketing, distribution, and product expansion |
| 3 | Diversify the product portfolio to reduce concentration risk |
| 4 | Rebuild forecasting models using more conservative economic assumptions |
| 5 | Focus sales and marketing campaigns around Q2 and Q3, where demand is strongest |

---

## Key Design Decisions

- Guest customers are identified using available customer and geographic information
- **Integer surrogate keys** were used to improve performance and simplify joins
- **Galaxy schema** was selected to support multiple analytical fact tables
- Data accuracy was prioritized over aggressive deduplication because no unique order identifier was available

---

## Tech Stack

| Tool | Purpose |
|:--|:--|
| **Python** | ETL scripting and data processing |
| **Pandas** | Data manipulation and transformation |
| **Power BI** | Dashboard design and interactive reporting |
| **Dimensional Modeling** | Star/Galaxy schema design methodology |
| **JSON → CSV/Excel** | Data interchange format |

---

## Project Structure

```
sales-analytics-powerbi/
├── Scripts/
│   ├── Sales_ETL_Pipeline.ipynb        # Main sales ETL pipeline
│   └── Forcast_ETL_Pipeline.ipynb      # Forecast data ETL pipeline
├── data/
│   ├── input _data/
│   │   ├── Sales.json                  # Raw sales transactional data (~187 MB)
│   │   └── forecast.json              # Forecast reference data
│   └── output_data/
│       └── structured_powerbi_model.xlsx  # Final analytics-ready model
├── Output/
│   ├── Data modeling.png               # Data model diagram
│   ├── Sales Dashborad.pbix            # Power BI dashboard file
│   └── Global_Sales_Performance_Documentation.pdf
└── README.md
```

---

## Getting Started

### Prerequisites

- **Python 3.10+**
- **Power BI Desktop** (for viewing the `.pbix` dashboard)

### Installation

```bash
# Clone the repository
git clone https://github.com/youssef-azam-tachData-analytics-task-orion360.git
cd sales-analytics-powerbi

# Create a virtual environment
python -m venv venv
source venv/bin/activate    # Linux/macOS
venv\Scripts\activate       # Windows

# Install dependencies
pip install pandas openpyxl
```

### Running the Pipeline

1. Open and run `Scripts/Sales_ETL_Pipeline.ipynb` to process the sales data
2. Open and run `Scripts/Forcast_ETL_Pipeline.ipynb` to process the forecast data
3. Open `Output/Sales Dashborad.pbix` in Power BI Desktop to explore the dashboard

---

## Future Enhancements

- Introduce a unique order identifier or timestamp
- Load the final model into a data warehouse (Snowflake, BigQuery, or Redshift)
- Automate incremental ETL pipelines
- Enhance forecasting logic with statistical or machine learning methods

---

<p align="center">
  <strong>Built with data engineering best practices</strong>
</p>
