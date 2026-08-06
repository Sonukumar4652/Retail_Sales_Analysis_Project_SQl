# 🛒 Retail Sales Analysis using SQL

## 📌 Project Overview

**Project Title:** Retail Sales Analysis
**Level:** Beginner
**Database:** `p1_retail_db`

This project demonstrates the SQL skills and techniques commonly used by data analysts to explore, clean, and analyze retail sales data.

The project covers the complete data analysis workflow, including:

* Database creation
* Data cleaning
* Exploratory Data Analysis (EDA)
* Business analysis using SQL queries
* Generating meaningful business insights

This project is ideal for beginners who want hands-on experience with SQL and learn how data analysts solve real-world business problems.

---

# 🎯 Objectives

* Create a retail sales database.
* Import and organize retail sales data.
* Clean the dataset by identifying and removing missing values.
* Perform Exploratory Data Analysis (EDA).
* Solve business problems using SQL.
* Generate business insights from sales data.

---

# 📂 Project Structure

```
Retail_Sales_Analysis_SQL/
│
├── database_setup.sql
├── analysis_queries.sql
├── retail_sales.csv
├── README.md
```

---

# 🗄️ Database Setup

## Step 1: Create Database

```sql
CREATE DATABASE p1_retail_db;
```

---

## Step 2: Create Table

```sql
CREATE TABLE retail_sales
(
    transactions_id INT PRIMARY KEY,
    sale_date DATE,
    sale_time TIME,
    customer_id INT,
    gender VARCHAR(10),
    age INT,
    category VARCHAR(35),
    quantity INT,
    price_per_unit FLOAT,
    cogs FLOAT,
    total_sale FLOAT
);
```

---

# 🧹 Data Cleaning

The first step after loading the dataset is checking for missing values.

## Check NULL Values

```sql
SELECT *
FROM retail_sales
WHERE
    sale_date IS NULL
    OR sale_time IS NULL
    OR customer_id IS NULL
    OR gender IS NULL
    OR age IS NULL
    OR category IS NULL
    OR quantity IS NULL
    OR price_per_unit IS NULL
    OR cogs IS NULL;
```

## Remove NULL Records

```sql
DELETE FROM retail_sales
WHERE
    sale_date IS NULL
    OR sale_time IS NULL
    OR customer_id IS NULL
    OR gender IS NULL
    OR age IS NULL
    OR category IS NULL
    OR quantity IS NULL
    OR price_per_unit IS NULL
    OR cogs IS NULL;
```

---

# 🔍 Exploratory Data Analysis (EDA)

### Total Records

```sql
SELECT COUNT(*)
FROM retail_sales;
```

---

### Total Unique Customers

```sql
SELECT COUNT(DISTINCT customer_id)
FROM retail_sales;
```

---

### Product Categories

```sql
SELECT DISTINCT category
FROM retail_sales;
```

---

# 📊 Business Analysis

## 1️⃣ Retrieve all sales made on **2022-11-05**

```sql
SELECT *
FROM retail_sales
WHERE sale_date = '2022-11-05';
```

---

## 2️⃣ Retrieve Clothing transactions with quantity greater than or equal to 4 in November 2022

```sql
SELECT *
FROM retail_sales
WHERE category = 'Clothing'
    AND TO_CHAR(sale_date,'YYYY-MM')='2022-11'
    AND quantity >= 4;
```

---

## 3️⃣ Calculate total sales for each category

```sql
SELECT
    category,
    SUM(total_sale) AS net_sale,
    COUNT(*) AS total_orders
FROM retail_sales
GROUP BY category;
```

---

## 4️⃣ Find the average age of customers who purchased Beauty products

```sql
SELECT
    ROUND(AVG(age),2) AS avg_age
FROM retail_sales
WHERE category='Beauty';
```

---

## 5️⃣ Find transactions where total sale is greater than 1000

```sql
SELECT *
FROM retail_sales
WHERE total_sale > 1000;
```

---

## 6️⃣ Count transactions by Gender and Category

```sql
SELECT
    category,
    gender,
    COUNT(*) AS total_transactions
FROM retail_sales
GROUP BY category, gender
ORDER BY category;
```

---

## 7️⃣ Find the best-selling month in each year based on average sales

```sql
SELECT
    year,
    month,
    avg_sale
FROM
(
SELECT
    EXTRACT(YEAR FROM sale_date) AS year,
    EXTRACT(MONTH FROM sale_date) AS month,
    AVG(total_sale) AS avg_sale,
    RANK() OVER
    (
        PARTITION BY EXTRACT(YEAR FROM sale_date)
        ORDER BY AVG(total_sale) DESC
    ) AS ranking
FROM retail_sales
GROUP BY 1,2
) t
WHERE ranking = 1;
```

---

## 8️⃣ Top 5 customers based on total sales

```sql
SELECT
    customer_id,
    SUM(total_sale) AS total_sales
FROM retail_sales
GROUP BY customer_id
ORDER BY total_sales DESC
LIMIT 5;
```

---

## 9️⃣ Count unique customers for each category

```sql
SELECT
    category,
    COUNT(DISTINCT customer_id) AS unique_customers
FROM retail_sales
GROUP BY category;
```

---

## 🔟 Number of orders by shift

Morning → Before 12 PM

Afternoon → 12 PM to 5 PM

Evening → After 5 PM

```sql
WITH hourly_sales AS
(
SELECT *,
CASE
    WHEN EXTRACT(HOUR FROM sale_time) < 12 THEN 'Morning'
    WHEN EXTRACT(HOUR FROM sale_time) BETWEEN 12 AND 17 THEN 'Afternoon'
    ELSE 'Evening'
END AS shift
FROM retail_sales
)

SELECT
    shift,
    COUNT(*) AS total_orders
FROM hourly_sales
GROUP BY shift;
```

---

# 📈 Key Findings

### 👥 Customer Demographics

* Customers belong to different age groups.
* Both male and female customers actively purchase products.
* Beauty and Clothing are among the frequently purchased categories.

---

### 💰 High-Value Transactions

* Multiple transactions exceeded **1000** in total sales.
* These represent premium purchases and high-value customers.

---

### 📅 Sales Trends

* Monthly sales fluctuate throughout the year.
* Certain months consistently generate higher average sales.

---

### 🏆 Customer Insights

* Top-spending customers were identified.
* Category-wise unique customer counts provide insight into customer preferences.

---

### ⏰ Shift Analysis

Sales were categorized into:

* 🌅 Morning
* ☀️ Afternoon
* 🌙 Evening

This helps understand customer purchasing behavior during different times of the day.

---

# 📑 Reports Generated

* Sales Summary Report
* Customer Demographics Report
* Category Performance Report
* Monthly Sales Trend Analysis
* Shift-wise Order Analysis
* Top Customer Report

---

# 🛠️ Skills Demonstrated

* SQL
* PostgreSQL
* Data Cleaning
* Data Exploration
* Aggregate Functions
* GROUP BY
* ORDER BY
* Window Functions
* Common Table Expressions (CTEs)
* Date & Time Functions
* Business Problem Solving
* Exploratory Data Analysis (EDA)

---

# 💡 Business Insights

This project helps answer important business questions such as:

* Which product category generates the highest revenue?
* Who are the top spending customers?
* Which month performs the best?
* What time of day receives the most orders?
* How many unique customers purchase from each category?
* What is the customer demographic profile?

---

# 🚀 How to Run the Project

1. Clone the repository.

```bash
git clone <repository-url>
```

2. Create the database.

```sql
CREATE DATABASE p1_retail_db;
```

3. Execute the table creation script.

4. Import the retail sales dataset.

5. Run the SQL queries in `analysis_queries.sql`.

6. Explore the results and modify the queries to generate additional business insights.

---

# 📚 Learning Outcomes

By completing this project, you will gain practical experience with:

* Creating SQL databases
* Designing tables
* Cleaning datasets
* Writing SQL queries
* Using aggregate functions
* Applying window functions
* Working with CTEs
* Performing business analysis
* Conducting Exploratory Data Analysis (EDA)

---

# 🤝 Contributing

Contributions are welcome!

If you have ideas for improving this project, feel free to fork the repository, make your changes, and submit a pull request.

---

# ⭐ Support

If you found this project helpful, consider giving it a ⭐ on GitHub. It helps others discover the project and supports future improvements.
