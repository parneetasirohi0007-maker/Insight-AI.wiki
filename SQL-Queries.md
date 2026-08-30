# InsightAI – SQL Queries

This page contains the SQL queries used in the InsightAI project for analyzing retail transaction data and generating business insights.

## 1. Total Sales

Calculates the total sales generated from all transactions.

```sql
SELECT SUM(total_price) AS total_sales
FROM sales;
```

## 2. Total Transactions

Counts the total number of transactions.

```sql
SELECT COUNT(*) AS total_transactions
FROM sales;
```

## 3. Top Products by Sales

Identifies the products generating the highest sales.

```sql
SELECT product,
       SUM(total_price) AS total_sales
FROM sales
GROUP BY product
ORDER BY total_sales DESC;
```

## 4. Sales by Store

Calculates total sales for each store.

```sql
SELECT storeid,
       SUM(total_price) AS total_sales
FROM sales
GROUP BY storeid
ORDER BY total_sales DESC;
```

## 5. Sales by Payment Type

Analyzes sales according to different payment methods.

```sql
SELECT paymenttype,
       SUM(total_price) AS total_sales
FROM sales
GROUP BY paymenttype
ORDER BY total_sales DESC;
```

## 6. Daily Sales

Analyzes sales generated on each date.

```sql
SELECT date,
       SUM(total_price) AS daily_sales
FROM sales
GROUP BY date
ORDER BY date;
```

## 🎯 Purpose

These SQL queries help InsightAI identify important business metrics, sales patterns, product performance, store performance, and payment trends.
