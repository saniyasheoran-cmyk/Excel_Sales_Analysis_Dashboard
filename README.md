# Sales Analysis Dashboard 2025 | Excel Portfolio Project

## Project Overview

This project demonstrates an end-to-end sales analysis workflow in **Microsoft Excel**, from reviewing and cleaning a raw sales dataset to building an interactive dashboard. The dashboard provides an overview of sales performance across regions, products, categories, customers, and customer segments.

**Tools:** Microsoft Excel  
**Skills demonstrated:** Data cleaning, data standardization, Excel Tables, data analysis, chart creation, KPI reporting, slicers, and dashboard design.

## Project Objectives

- Prepare inconsistent sales records for analysis.
- Summarize order volume, units sold, and sales revenue.
- Compare revenue contributions across regions, products, categories, customers, and customer segments.
- Explore monthly and day-wise revenue patterns.
- Build an interactive, easy-to-read dashboard for exploring the results.

## Dataset Overview

The dataset includes the following fields:

| Field | Description |
|---|---|
| Order_ID | Order identifier |
| OrderDate | Date associated with the order |
| Customer_Name | Customer name |
| Region | Sales region |
| Product | Product purchased |
| Category | Product category |
| Discount | Discount recorded for the order |
| Sales amount | Recorded sales amount |
| Quantity | Units in the order |
| Segment | Customer segment |
| Day | Day of the week derived from the order date in the cleaned data |

## Data Cleaning and Preparation

The original spreadsheet contained visible inconsistencies that needed attention before analysis, including:

- Inconsistent capitalization in customer names, regions, categories, and segments.
- Missing values in fields such as order IDs, regions, categories, and segments.
- Order dates displayed as Excel serial numbers rather than readable dates.
- Inconsistent order-ID formatting.

The cleaned dataset shown below uses standardized labels, readable dates, an Excel table structure, and a **Day** column for weekday analysis. Some missing categorical values are represented as **Unknown**, preserving them as a distinct group rather than silently excluding them.

### Before Cleaning

![Raw sales data](images/uncleaned_dataset.png)

### After Cleaning

![Cleaned sales data](images/cleaned_dataset.png)

## Dashboard and KPIs

![Final sales analysis dashboard](images/dashboard.png)

The Excel dashboard includes three headline KPIs:

| KPI | Dashboard Value |
|---|---:|
| Total Orders | 199 |
| Total Units Sold | 429 |
| Total Revenue | $ 315,308.2 |

### Dashboard Visuals

1. **Region Contribution:** Percentage contribution across regions.
2. **Monthly Revenue Trend:** Revenue movement from January through December.
3. **Day-wise Revenue:** Revenue pattern across the days of the week.
4. **Revenue by Product:** Contribution of individual products.
5. **Revenue by Category:** Share of revenue by category.
6. **Revenue by Customer:** Revenue contribution by customer.
7. **Revenue by Customer Segment:** Revenue contribution by segment.
8. **Interactive Slicers:** Category and Region filters for exploring dashboard results.

## Key Findings


- **North** has the largest regional contribution at **40.58%**.
- **Laptop** has the largest product revenue contribution at **31.54%**.
- **Electronics** accounts for approximately **57%** of revenue by category.
- **Amit** has the largest displayed customer revenue contribution at **30.18%**.
- **Consumer** is the largest displayed customer segment at **36.04%**.
- The monthly and weekday line charts show variation in revenue, which can be explored further using the filters.

## Business Use Cases

This dashboard can help an analyst or business user:

- Identify high-contributing regions and product groups.
- Compare customer and segment revenue contributions.
- Explore sales patterns by month and weekday.
- Spot categories with unknown or missing classifications that may need additional data-quality attention.
- Filter the analysis by region or product category.

## Conclusion

This project demonstrates how a raw, inconsistent sales dataset can be prepared and presented through an interactive Excel dashboard. It highlights practical skills in data cleaning, data organization, KPI reporting, visual analysis, and communicating business insights.
