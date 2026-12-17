# E-commerce Sales Analysis | Excel

## Project Overview
An end-to-end data analytics project exploring an Indian e-commerce dataset to understand sales performance, customer behaviour, product trends, and purchasing patterns.
The project follows a three-stage workflow:

1. Excel: Data cleaning and preparation.
2. Python: Exploratory data analysis (EDA), visualisation, and interpretation of business insights.
3. Tableau: Interactive dashboard development and business intelligence visualisation.

This repository documents the first stage of the project, focusing on data cleaning and preparation using Microsoft Excel and Power Query.

## Objective
Analyse sales, customers and products of an Indian e-commerce dataset.

## Dataset
Kaggle: [Indian E-commerce Sales Analytics Dataset](https://www.kaggle.com/datasets/jatinkhandelwal112/indian-e-commerce-sales-analytics-dataset)
Customers: 40,000 rows. Products: 2,000 rows. Sales: 250,000 rows (238,841 after cleaning).

## Business questions
The analysis aims to explore the following areas: 

- Sales Performance: What are the overall sales figures, and how do they vary over time?
- Customer Analysis: Who are the highest-value customers, and what do purchasing patterns look like?
- Product Performance: Which products, categories, and brands contribute most to sales?
- Geographical Trends: Which states and cities generate the highest sales?
- Order Insights: What are the most common order statuses and payment methods?
- Promotional Effectiveness: How frequently are coupons used, and what patterns emerge from discount usage?

Note: These questions define the overall scope of the project. They have not yet been fully investigated or answered in this Excel stage.

## Data Cleaning and Preparation
Data cleaning and preparation as performed using Excel Power Query

Key steps included:

- Standardised column data types to ensure consistency.
- Renamed City and State columns to Shipping_City and Shipping_State for clarity.
- Checked for duplicate records and invalid entries.
- Investigated orphan IDs to identify records without corresponding customer or product references.
- Validated date fields and checked chronological consistency.
- Reviewed the Total_Amount calculation for formula consistency.

After cleaning, the Sales table contained 238,841 records, compared to the original 250,000.

## Initial Data Observations

1. Order Value Distribution
   - The median order value (Total_Amount) is INR 8,738.
   - The distribution is strongly right-skewed, indicating that a relatively small number of high-value orders influence the overall average.
   - Most orders have comparatively lower transaction values, making the median a more representative measure of a typical order than the mean.

2. Product Quantity
   - Most transactions consist of a single unit.
   - This suggests that single-item purchases are common within the dataset.

3. Shipping Costs
   - Most orders have no recorded shipping cost.
   - For orders with a non-zero shipping cost, the maximum recorded amount is INR 90.
   - The concentration of zero shipping costs creates a highly skewed distribution.

4. Coupon Usage
   - Most orders do not record a coupon discount.
   - This indicates that coupon usage is relatively uncommon in the dataset.

5. Customer Ratings
   - Recorded ratings range from 3 to 5.
   - More than 50% of the rating values are missing.
   - Since no ratings below 3 are recorded, the available ratings may overrepresent positive customer experiences. However, the missing values limit the reliability of conclusions about overall customer satisfaction.

## Limitations
Excel and Power Query were useful for data cleaning, preparation, and initial descriptive statistics. However, working with a Sales table containing more than 238,000 records highlighted some limitations of using Excel for extensive exploratory data analysis and visualisation.

Although Power Query helped filter and transform the dataset, creating, editing, and managing visualisations became increasingly difficult and time-consuming.

This experience highlighted the importance of using specialised tools at different stages of the data analytics workflow:

1. Excel and Power Query: Data cleaning, preparation, and initial statistical exploration.
2. Python (Pandas): Data manipulation, handling larger datasets, and detailed exploratory data analysis.
3. Matplotlib and Seaborn: Creating flexible and customisable statistical visualisations.
4. Tableau: Developing interactive dashboards to communicate findings and explore business performance.

## Next steps
This project will be extended through two additional stages:

Stage 2 – Python (Pandas, Matplotlib & Seaborn)
- Conduct comprehensive exploratory data analysis.
- Investigate missing values, outliers, and skewed distributions.
- Analyse sales, customer, product, geographical, and promotional patterns.
- Answer the identified business questions through statistical analysis and visualisation.
- Interpret findings and derive meaningful business insights.

Stage 3 – Tableau
- Develop an interactive sales dashboard.
- Visualise revenue trends, customer segments, product performance, and geographical distribution.
- Translate analytical findings into actionable business insights.

Tools & Technologies: Microsoft Excel | Power Query | Python (planned) | Pandas (planned) | Matplotlib (planned) | Seaborn (planned) | Tableau (planned)
