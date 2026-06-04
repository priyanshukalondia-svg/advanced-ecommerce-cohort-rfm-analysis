# Advanced E-Commerce Customer Analytics

### Cohort Retention Analysis & RFM Segmentation using Python

## Project Overview

Customer retention is one of the most important drivers of long-term business growth. Acquiring new customers is often more expensive than retaining existing ones, making customer behavior analysis critical for business success.

In this project, I performed an end-to-end customer analytics study on a real-world e-commerce dataset containing over 500,000 transactions. Using Python, Pandas, NumPy, Matplotlib, and Seaborn, I analyzed customer purchasing behavior through Cohort Analysis and RFM Segmentation to uncover retention patterns, identify high-value customers, and generate actionable business recommendations.

The project demonstrates how data analytics can be used to improve customer retention, increase customer lifetime value (CLV), and support data-driven marketing decisions.

---

## Business Problem

The business wants to answer the following questions:

* How well are customers retained after their first purchase?
* Which customer groups generate the highest revenue?
* What percentage of customers become inactive over time?
* Which customers should be prioritized for retention campaigns?
* How can customer lifetime value be increased?

---

## Dataset

**Source:** Online Retail Dataset (UCI Machine Learning Repository)

### Dataset Characteristics

* 541,909 transaction records
* 8 original features
* 4,339 unique customers after cleaning
* Real-world e-commerce transactions
* Time period: December 2010 to December 2011

### Features Used

| Feature     | Description                |
| ----------- | -------------------------- |
| InvoiceNo   | Transaction Identifier     |
| InvoiceDate | Purchase Date & Time       |
| CustomerID  | Unique Customer Identifier |
| Quantity    | Number of Items Purchased  |
| UnitPrice   | Product Price              |
| Country     | Customer Country           |

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook

---

## Data Cleaning

Several preprocessing steps were performed before analysis:

### Missing Value Handling

* Removed records with missing CustomerID values
* Preserved relevant transaction records

### Cancelled Orders Removal

* Removed invoices beginning with "C"
* Excluded returned and cancelled transactions

### Invalid Data Removal

* Removed negative quantities
* Removed zero or negative unit prices

### Revenue Feature Engineering

Created a new feature:

Revenue = Quantity × UnitPrice

---

## Exploratory Data Analysis (EDA)

The following analyses were performed:

### Monthly Revenue Trend

* Analyzed revenue growth across months
* Identified seasonal purchasing behavior
* Observed strong revenue peaks during holiday periods

### Country-wise Revenue Analysis

* Identified top-performing geographic markets
* Measured revenue concentration across countries

### Top Customers Analysis

* Determined highest revenue-generating customers
* Evaluated customer concentration effects

### Product Performance Analysis

* Identified products contributing most revenue
* Highlighted opportunities for inventory optimization

---

## Cohort Analysis

### Objective

Understand customer retention behavior over time.

### Methodology

1. Group customers based on their first purchase month.
2. Track customer activity across subsequent months.
3. Calculate retention percentages for each cohort.
4. Visualize results using a retention heatmap.

### Key Findings

* Customer retention declines significantly after the first purchase.
* Most cohorts retained only 15–35% of customers in the following month.
* December 2010 customers exhibited stronger long-term retention.
* Retention stabilizes after the initial drop, indicating a loyal customer segment.

### Business Impact

Improving first-to-second-month retention could substantially increase customer lifetime value and overall revenue.

---

## RFM Segmentation

### Objective

Identify customer segments based on purchasing behavior.

### RFM Metrics

#### Recency (R)

How recently a customer made a purchase.

#### Frequency (F)

How often a customer purchases.

#### Monetary (M)

How much revenue a customer generates.

### Customer Segments

* Champions
* Loyal Customers
* Potential Loyalists
* At Risk
* Lost Customers

---

## Segment Distribution

| Segment             | Customers |
| ------------------- | --------: |
| Lost Customers      |     1,935 |
| Loyal Customers     |       915 |
| At Risk             |       646 |
| Champions           |       608 |
| Potential Loyalists |       235 |

---

## Revenue Contribution by Segment

| Segment             |  Revenue (£) |
| ------------------- | -----------: |
| Champions           | 4.58 Million |
| Loyal Customers     | 2.03 Million |
| At Risk             | 1.04 Million |
| Lost Customers      | 0.98 Million |
| Potential Loyalists | 0.29 Million |

---

## Key Business Insights

### Insight 1

Champions represent only 14% of customers but generate more than 51% of total revenue.

### Insight 2

Nearly 45% of customers fall into the Lost Customers category, indicating substantial churn.

### Insight 3

Loyal Customers contribute over 22% of total revenue and represent the strongest opportunity for conversion into Champions.

### Insight 4

At Risk customers still generate significant revenue and should be targeted through reactivation campaigns.

### Insight 5

The largest business opportunity lies in improving customer retention immediately after the first purchase.

---

## Business Recommendations

### Retain Champions

* Exclusive rewards programs
* VIP benefits
* Personalized promotions

### Convert Loyal Customers

* Loyalty points
* Cross-selling campaigns
* Product recommendations

### Reactivate At Risk Customers

* Win-back campaigns
* Discount incentives
* Personalized email marketing

### Reduce Customer Churn

* Improve onboarding experience
* Strengthen post-purchase engagement
* Implement customer retention programs

### Increase Customer Lifetime Value

* Encourage repeat purchases
* Create membership programs
* Offer personalized shopping experiences

---

## Project Outcomes

This project demonstrates the practical application of customer analytics techniques used by modern e-commerce businesses.

Through Cohort Analysis and RFM Segmentation, valuable customer groups were identified, revenue concentration patterns were uncovered, and actionable retention strategies were proposed.

The analysis revealed that a small group of customers contributes the majority of business revenue, emphasizing the importance of retention-focused marketing and customer lifetime value optimization.

---

## Skills Demonstrated

* Data Cleaning
* Exploratory Data Analysis (EDA)
* Customer Analytics
* Cohort Analysis
* RFM Segmentation
* Data Visualization
* Business Intelligence
* Customer Retention Analysis
* Revenue Analysis
* Data Storytelling

---

## Future Enhancements

* Interactive Dashboard using Plotly
* Customer Lifetime Value Prediction
* Churn Prediction Model
* Market Basket Analysis
* Product Recommendation System
* Automated Business Intelligence Reporting
