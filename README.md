-- Retail sales analysis | MySQL 8.0
-- Extracted from the project report. Select a database containing retail_sales first.

-- 1. Sales on November 5, 2022
SELECT *
FROM retail_sales
WHERE sale_date = DATE '2022-11-05';

-- 2. Clothing transactions with quantity greater than 2 in November 2022
SELECT *
FROM retail_sales
WHERE category = 'Clothing'
  AND quantity > 2
  AND sale_date >= DATE '2022-11-01'
  AND sale_date < DATE '2022-12-01'
ORDER BY quantity;

-- 3. Sales revenue and transaction count by category
SELECT
    category,
    SUM(total_sale) AS net_sales,
    COUNT(transaction_id) AS total_orders
FROM retail_sales
GROUP BY category
ORDER BY net_sales DESC;

-- 4. Average age of Beauty customers
SELECT ROUND(AVG(age), 2) AS avg_customer_age
FROM retail_sales
WHERE category = 'Beauty';

-- 5. Transactions of 1,000 or more
SELECT *
FROM retail_sales
WHERE total_sale >= 1000
ORDER BY total_sale DESC;

-- 6. Transaction count by gender and category
SELECT
