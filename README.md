# Vehicle_sales_analysis
# VEHICLE SALES ANALYSIS DASHBOARD

## Project Overview

The Vehicle Sales Analysis project focuses on analyzing vehicle sales data using Tableau. The objective is to understand vehicle sales performance, compare selling prices across different manufacturers, examine vehicle conditions, and identify sales patterns through interactive visualizations.

The project uses the `car_prices.csv` dataset and presents the analysis through charts, KPI indicators, and a consolidated Tableau dashboard.

## Tools and Technologies Used

- **Tableau Desktop:** Data visualization, analysis, and dashboard development.
- **CSV Dataset:** Source of vehicle sales information.
- **Microsoft PowerPoint:** Intended for preparing the final project presentation.

## Dataset Description

The dataset contains vehicle sales information with fields including:

- Make and Model
- Vehicle Year
- Body and Trim
- Color and Interior
- Transmission
- Selling Price
- Sale Date
- Seller
- State
- Vehicle Condition
- Odometer Reading
- VIN
- MMR (Manheim Market Report estimated market value)

## Work Completed

### 1. Data Preparation
- Imported the vehicle sales CSV dataset into Tableau.
- Reviewed the available fields and measures.
- Prepared the data for visualization and analysis.

### 2. Exploratory Data Analysis and Visualizations

The following worksheets and visualizations were created:

**Sales by Make**
- Compares total selling prices across different vehicle manufacturers.
- Helps identify manufacturers with higher sales value.

**Average Price by Year**
- Displays the average selling price according to vehicle manufacturing year.
- Helps examine differences in selling prices across vehicle age groups.

**Sales by Transmission**
- Analyzes vehicle records across different transmission categories.
- Helps compare automatic, manual, and other available transmission types.

**Average Price by Make**
- Compares average vehicle selling prices across manufacturers.

**Vehicle Sales by State**
- Uses a geographical map to display vehicle sales distribution across states.

**Vehicle Condition Analysis**
- Examines average selling prices across different vehicle condition levels.

**Sales by Year**
- Visualizes selling price patterns according to vehicle manufacturing year.

### 3. KPI Development

The following KPI worksheets were created and added to the dashboard:

- **Total Revenue:** Calculated using the sum of Selling Price.
- **Total Sales:** Calculated using the distinct count of VIN.
- **Price vs MMR Difference:** Calculated by subtracting the total MMR from total Selling Price.
- **Growth KPI:** A revenue trend visualization using Sale Date was created to examine changes over time.

**Note:** Price vs MMR Difference is a comparison against estimated market value, not actual business profit. The dataset does not contain a purchase-cost or expense field required to calculate actual profit.

### 4. Dashboard Development

A consolidated Tableau dashboard titled **Vehicle Sales Analysis Dashboard** was created.

The dashboard currently includes:
- Revenue KPI
- Total Sales KPI
- Price vs MMR Difference KPI
- Growth KPI revenue trend
- Sales by Make
- Sales by Year
- Average Price by Year
- Average Price by Make
- Vehicle Sales by State
- Vehicle Sales by Transmission
- Vehicle Condition Analysis

The individual worksheets were brought together into one dashboard to provide a consolidated view of vehicle sales performance.

## Key Project Objectives Achieved

- Explored and prepared vehicle sales data in Tableau.
- Created multiple charts to analyze sales performance.
- Developed KPI indicators for important sales metrics.
- Compared vehicle prices across manufacturers and years.
- Examined sales distribution across states.
- Analyzed the relationship between vehicle condition and selling price.
- Combined the visualizations into a single dashboard.

## Current Project Status

The main data preparation, KPI creation, worksheet development, and dashboard assembly have been completed.

Further improvements that can be considered include:
- Adding interactive dashboard filters for Make, Year, State, and Transmission.
- Improving chart spacing and dashboard layout.
- Refining KPI formatting and labels.
- Reviewing the Growth KPI calculation and presentation.
- Preparing a PowerPoint presentation summarizing the project and findings.

## Conclusion

The Vehicle Sales Analysis project demonstrates how Tableau can be used to transform raw vehicle sales data into meaningful visual insights. The dashboard brings together important sales indicators and visualizations to support an understanding of vehicle sales performance, pricing patterns, manufacturer comparisons, geographical distribution, and vehicle condition.

This project provided practical experience in data preparation, exploratory data analysis, KPI development, data visualization, and dashboard creation using Tableau.
