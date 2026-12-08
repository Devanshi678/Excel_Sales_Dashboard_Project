# Excel_Sales_Dashboard_Project
An interactive Excel Sales Executive Dashboard built using Pivot Tables, Slicers, Pivot Charts, Map Charts, and date formulas to analyze sales performance, revenue, gross profit, sales channels, and regional trends. 
# 📊 Sales Executive Dashboard – Excel

## 📌 Project Overview

This project showcases an interactive **Sales Executive Dashboard** developed using Microsoft Excel. The main objective was to learn and apply advanced Excel features to transform raw sales data into meaningful business insights through interactive visualizations and reports.

The dashboard provides an overview of sales performance, revenue, gross profit, orders, and regional sales trends.

## 🎯 Project Objectives

- Learn how to create interactive dashboards in Microsoft Excel.
- Analyze sales data using Pivot Tables.
- Build dynamic reports using Slicers.
- Visualize business performance using Pivot Charts and Map Charts.
- Apply date formulas for time-based analysis.
- Customize number formats for professional data presentation.
- Convert raw data into meaningful business insights.

## 🛠️ Tools & Excel Features Used

| Feature | Application |
|---|---|
| Pivot Tables | Summarizing and analyzing sales data |
| Slicers | Interactive filtering of dashboard data |
| Pivot Charts | Visualizing sales performance |
| Map Charts | Geographical sales analysis |
| Date Formulas | Extracting Year, Month, and Quarter |
| Number Formatting | Customizing currency, percentages, and numerical values |
| Excel Tables | Organizing structured sales data |
| Dashboard Design | Creating an interactive executive-level report |

## 📈 Dashboard KPIs

The dashboard includes key performance indicators such as:

- Total Revenue
- Total Gross Profit
- Gross Profit Margin
- Total Units Sold
- Total Orders
- Cost of Goods Sold (COGS)

## 📊 Analysis Areas

The project explores sales performance across different dimensions:

- **Monthly Analysis:** Revenue and gross profit trends over time.
- **Geographical Analysis:** Sales performance by country and region.
- **Sales Channel Analysis:** Revenue generated through different sales channels.
- **Product Analysis:** Performance across different product categories.
- **Time-Based Analysis:** Filtering and analyzing data by quarter.

## 🎛️ Interactive Features

The dashboard includes slicers that allow users to dynamically filter the analysis by:

- Product Category
- Country
- Quarter
- Region

These interactive filters make it easier to explore the data and identify sales trends across different business dimensions.

## 📅 Excel Formulas Practiced

The project uses date-related formulas to generate additional analytical fields:

- `YEAR()` – Extracts the year from the order date.
- `MONTH()` – Extracts the month number.
- `TEXT()` – Converts dates into month names.
- `ROUNDUP()` – Helps calculate quarterly classifications.

Example:

```excel
=YEAR([@[Order Date]])
=MONTH([@[Order Date]])
=TEXT([@[Order Date]],"MMM")
="Q"&ROUNDUP(MONTH([@[Order Date]])/3,0)
```

## 📁 Project Structure

The Excel workbook is organized into three main sheets:

1. **Dashboard:** Interactive sales dashboard and visualizations.
2. **Pivot_Table:** Pivot Tables used to summarize and analyze the data.
3. **Data:** Raw sales dataset containing approximately 2,707 records.

## 💡 Key Learnings

Through this project, I gained practical experience in:

- Building interactive dashboards using Excel.
- Creating and managing multiple Pivot Tables.
- Connecting Slicers to Pivot Tables.
- Creating Pivot Charts and Map Charts.
- Applying date formulas for time-based analysis.
- Customizing number formats for better readability.
- Designing dashboards for business reporting and decision-making.

## 📂 Project File

Download or open the Excel workbook:

`Excel_Sales_Executive_Dashboard.xlsx`

## 🚀 Conclusion

This project was an important step in strengthening my Microsoft Excel skills, particularly in data analysis, visualization, and dashboard development.

It helped me understand how Excel can be used to transform raw datasets into interactive reports that support business analysis and decision-making.

---

**Created as a hands-on Excel learning project.**
