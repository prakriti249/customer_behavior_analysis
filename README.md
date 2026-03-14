# Customer Behavior Analytics Dashboard

An end-to-end **Data Analytics project** analyzing customer shopping behavior using **Python, PostgreSQL, and Power BI**.  
This project demonstrates the full analytics workflow including **data cleaning, exploratory data analysis (EDA), SQL-based business queries, and interactive dashboard visualization**.

---

## Project Overview

The goal of this project is to analyze customer purchasing behavior and uncover insights that can help businesses understand:

- Customer spending patterns
- Product performance
- Revenue distribution across categories
- Customer segmentation
- The impact of discounts and subscriptions on purchasing behavior

The final outcome is an **interactive Power BI dashboard** that allows users to explore customer insights dynamically.

---

## Dataset

The dataset contains customer transaction data including demographic and purchasing information.

**Key Columns**

- `customer_id` – Unique identifier for each customer  
- `gender` – Customer gender  
- `category` – Product category  
- `item_purchased` – Product purchased  
- `purchase_amount` – Amount spent on the purchase  
- `review_rating` – Product rating provided by customers  
- `subscription_status` – Whether the customer has a subscription  
- `discount_applied` – Indicates if a discount was used  
- `shipping_type` – Delivery method used  
- `previous_purchases` – Number of previous purchases made by the customer  
- `age_group` – Customer age category  

---

## Tools & Technologies

- **Python** – Data cleaning and exploratory data analysis  
- **Pandas** – Data manipulation  
- **Matplotlib / Seaborn** – Data visualization  
- **PostgreSQL** – Running analytical SQL queries  
- **Power BI** – Building an interactive dashboard  
- **Git & GitHub** – Version control and project management  

---

## Data Analysis

The analysis was conducted in multiple stages:

### 1. Data Cleaning
Using Python to:
- Check for missing values
- Validate data types
- Prepare the dataset for analysis

### 2. Exploratory Data Analysis (EDA)
Exploring patterns in:
- Purchase amounts
- Customer demographics
- Product category performance
- Discount usage

### 3. SQL Business Analysis

SQL queries were written to answer business questions such as:

- Revenue comparison between male and female customers
- Customers who used discounts but spent above average
- Top products with the highest review ratings
- Spending comparison by shipping type
- Whether subscribed customers spend more
- Customer segmentation (New, Returning, Loyal)
- Revenue contribution by age group

---

## Power BI Dashboard

The project includes an **interactive Power BI dashboard** that visualizes key insights.

### Dashboard Metrics
- Total number of customers
- Average review rating
- Average purchase amount

### Visualizations
- Revenue by category
- Sales by category
- Customer distribution by subscription status
- Revenue by age group
- Sales by age group

### Filters
The dashboard allows filtering by:
- Subscription status
- Gender
- Product category
- Shipping type

---

## Project Structure

```
customer-behavior-analysis
│
├── data
│   └── customer_shopping_behavior.csv
│
├── notebooks
│   └── eda_analysis.ipynb
│
├── sql
│   └── analysis_queries.sql
│
├── dashboard
│   └── customer_behavior_dashboard.pbix
│
└── README.md
```

