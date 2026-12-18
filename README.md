# Pizza Runner — SQL Case Study

## 1. Project Overview

This project is based on Danny Ma's **Case Study #2: Pizza Runner** from the [8 Week SQL Challenge](https://8weeksqlchallenge.com/case-study-2/).

Pizza Runner is a fictional pizza delivery business where customers place orders through an application and independent runners deliver the pizzas.

The objective of this project is to analyze the business operations using SQL Server, transform raw data into analysis-ready datasets, and extract meaningful business insights to support data-driven decision-making.

The analysis covers five key business areas:

- **Pizza Metrics:** Analyzing order volumes, pizza types, and customer ordering patterns.
- **Runner and Customer Experience:** Evaluating delivery performance, runner efficiency, and customer experience.
- **Ingredient Optimisation:** Analyzing pizza ingredients, exclusions, extras, and recipe requirements.
- **Pricing and Ratings:** Exploring revenue, pricing strategies, and customer ratings.
- **Bonus Analysis:** Applying additional SQL techniques to explore the business data.

### Tools & Technologies

- **Database:** Microsoft SQL Server
- **SQL Environment:** SQL Server Management Studio (SSMS)
- **Language:** SQL (T-SQL)
- **Version Control:** Git & GitHub

### Project Objectives

- Assess raw data quality and identify inconsistencies.
- Clean and transform data using SQL Server.
- Apply SQL techniques such as JOINs, CTEs, subqueries, aggregate functions, window functions, and string manipulation.
- Analyze pizza orders, delivery operations, and customer behavior.
- Translate query results into actionable business insights.

---

## 2. Dataset & Database Schema

### Dataset Overview

The project uses the six relational tables provided in the original Pizza Runner case study.

| Table Name | Description | Records |
|---|---|---:|
| `runners` | Runner registration information. | 4 |
| `customer_orders` | Customer orders, pizza selections, exclusions, and extras. | 14 |
| `runner_orders` | Delivery assignments, pickup times, distances, durations, and cancellations. | 10 |
| `pizza_names` | Pizza IDs and pizza names. | 2 |
| `pizza_recipes` | Ingredient IDs associated with each pizza recipe. | 2 |
| `pizza_toppings` | Topping IDs and topping names. | 12 |
| **Total** | **6 tables** | **44** |

### Database Schema

The database consists of six tables connected through primary and foreign key relationships.

**Main relationships:**

- `customer_orders.order_id` → `runner_orders.order_id`
- `customer_orders.pizza_id` → `pizza_names.pizza_id`
- `pizza_recipes.pizza_id` → `pizza_names.pizza_id`
- `pizza_recipes.toppings` → `pizza_toppings.topping_id` (through comma-separated ingredient IDs)
- `runner_orders.runner_id` → `runners.runner_id`

**Note:** The `pizza_recipes.toppings` column stores multiple topping IDs as comma-separated values. Therefore, it does not represent a conventional one-to-many foreign key relationship. The ingredient IDs were separated into individual rows during the data transformation process.

### Database Design Considerations

- The original tables were imported into the `pizza_runner` schema.
- Raw source tables were preserved throughout the cleaning process.
- Primary key relationships and data consistency were reviewed during the initial audit.
- Analysis-ready datasets were created using SQL Server views rather than modifying the original tables.
- The `customer_orders` table contains multiple pizza records per order, so `order_id` is not unique at the row level.

### Clean Views

Three additional views were created to support the analysis:

| View Name | Description |
|---|---|
| `vw_customer_orders_clean` | Standardized customer order data. |
| `vw_runner_orders_clean` | Cleaned and converted delivery information. |
| `vw_pizza_toppings_clean` | Individual pizza topping records with descriptive names. |

These views provide a consistent foundation for the business analysis while maintaining the integrity of the original dataset.














## Data Quality Assessment & Data Cleaning

Before starting the business analysis, I performed a data quality assessment to identify inconsistencies, missing values, duplicate records, and formatting issues across the six source tables.

The raw tables were preserved, and the cleaning process was implemented using SQL Server views to maintain data integrity and ensure reproducibility.

### 1. Data Quality Issues Identified

The initial audit revealed the following issues:

| Issue | Table / Column | Observation |
|---|---|---|
| Duplicate records | `customer_orders` | One identical record appeared twice for Order 4, Customer 103, Pizza 1. |
| Inconsistent NULL representations | `customer_orders.exclusions` | Empty strings and the text value `'null'` were used to represent missing values. |
| Inconsistent NULL representations | `customer_orders.extras` | Empty strings, `'null'`, and actual SQL NULL values were present. |
| Inconsistent NULL representations | `runner_orders` | Missing values were inconsistently represented using empty strings, `'null'`, and SQL NULL. |
| Inconsistent distance formats | `runner_orders.distance` | Values included formats such as `10`, `10km`, `13.4km`, and `23.4 km`. |
| Inconsistent duration formats | `runner_orders.duration` | Values included `15`, `15 minute`, `20 mins`, and `27 minutes`. |
| Temporal inconsistency | `runners.registration_date` and `runner_orders.pickup_time` | All runner registration dates were in January 2021, while delivery pickup records were from January 2020. |
| Unused runner | `runners` | Runner 4 had no associated delivery records. |

### 2. Data Cleaning & Transformations

The following transformations were implemented using SQL Server:

**Customer Orders**
- Standardized empty strings, `'null'`, and `'nan'` values to SQL NULL.
- Applied `TRIM()` and `LOWER()` to standardize text values.
- Preserved all 14 source records, including the duplicate record.

**Runner Orders**
- Converted `pickup_time` values into `DATETIME2`.
- Removed `km` and whitespace from distance values and converted them into `DECIMAL(5,2)`.
- Extracted numeric values from duration strings and converted them into `INT`.
- Standardized missing values in the cancellation column to SQL NULL.
- Preserved the original cancellation reasons.

**Pizza Recipes**
- Used `STRING_SPLIT()` to separate comma-separated topping IDs into individual rows.
- Used `TRIM()` to remove unnecessary whitespace.
- Converted topping IDs from text to integer values.
- Joined pizza recipes with `pizza_names` and `pizza_toppings` to retrieve descriptive topping names.

### 3. Anomalies Reviewed but Not Modified

Two important anomalies were investigated and documented rather than automatically corrected.

**Duplicate Customer Order**

An identical record appeared twice:

| order_id | customer_id | pizza_id | exclusions | extras | count |
|---|---|---|---|---|---|
| 4 | 103 | 1 | 4 | NULL | 2 |

The record was retained because the dataset does not contain a unique order-line identifier to determine whether it represents an accidental duplicate or two identical pizzas ordered within the same transaction.

Removing one record could incorrectly reduce the total number of pizzas ordered.

**Runner Registration Date Inconsistency**

| Runner ID | Registration Date | First Pickup | Last Pickup |
|---|---|---|---|
| 1 | 2021-01-01 | 2020-01-01 | 2020-01-11 |
| 2 | 2021-01-03 | 2020-01-04 | 2020-01-10 |
| 3 | 2021-01-08 | 2020-01-08 | 2020-01-08 |
| 4 | 2021-01-15 | NULL | NULL |

The delivery records predate the runners' registration dates by approximately one year.

These dates were preserved because there was insufficient evidence to determine which dates were incorrect. Runner 4 also had no associated delivery records.

### 4. SQL Views Created

To preserve the original dataset, cleaned data was exposed through three SQL Server views:

| View Name | Purpose |
|---|---|
| `vw_customer_orders_clean` | Standardized missing values in customer order records. |
| `vw_runner_orders_clean` | Standardized pickup times, distances, durations, and cancellation values. |
| `vw_pizza_toppings_clean` | Converted pizza topping lists into individual records and joined topping descriptions. |

### 5. Validation Results

After cleaning, the following checks were completed:

| Validation | Expected Result | Status |
|---|---:|---|
| Customer order records | 14 rows | Passed |
| Runner order records | 10 rows | Passed |
| Non-NULL exclusions | 5 | Passed |
| Non-NULL extras | 4 | Passed |
| Valid pickup timestamps | 8 | Passed |
| Valid distances | 8 | Passed |
| Valid durations | 8 | Passed |
| Cancellation records | 2 | Passed |
| Meatlovers toppings | 8 | Passed |
| Vegetarian toppings | 6 | Passed |
| Total pizza topping records | 14 | Passed |

**Conclusion:** The data quality assessment and cleaning process was completed successfully. The original source tables remained unchanged, while the cleaned views provided standardized and analysis-ready data for the upcoming business analysis.





**Questions**


**A. Pizza Metrics**

**1. How many pizzas were ordered?**

```sql
select count(*)as [Number of Pizzas]
from pizza_runner.vw_customer_orders_clean
```

**2. How many unique customer orders were made?**

```sql
select count(distinct order_id)as [Unique Orders]
from pizza_runner.vw_customer_orders_clean
```

**3. How many successful orders were delivered by each runner?**

```sql
select runner_id,
count(*) as [Successful Orders]
from pizza_runner.vw_runner_orders_clean
where cancellation is null
group by runner_id
order by [Successful Orders] desc
```

**4. How many of each type of pizza was delivered?**

```sql
SELECT
pn.pizza_name,
COUNT(*) AS [Number of Pizzas Delivered]
FROM pizza_runner.vw_customer_orders_clean AS co
INNER JOIN pizza_runner.vw_runner_orders_clean AS ro
ON co.order_id = ro.order_id
INNER JOIN pizza_runner.pizza_names AS pn
ON co.pizza_id = pn.pizza_id
WHERE ro.cancellation IS NULL
GROUP BY pn.pizza_name
ORDER BY [Number of Pizzas Delivered] DESC;
```

**5. How many Vegetarian and Meatlovers were ordered by each customer?**

```sql
SELECT
co.customer_id,
pn.pizza_name,
COUNT(*) AS [Number of Pizzas]
FROM pizza_runner.vw_customer_orders_clean AS co
INNER JOIN pizza_runner.pizza_names AS pn
ON co.pizza_id = pn.pizza_id
GROUP BY
co.customer_id,
pn.pizza_name
ORDER BY
co.customer_id,
pn.pizza_name
```

**6. What was the maximum number of pizzas delivered in a single order?**

```sql
WITH Pizza_count AS
(
SELECT
co.order_id,
COUNT(*) AS Number_of_Pizza
FROM pizza_runner.vw_customer_orders_clean AS co
INNER JOIN pizza_runner.vw_runner_orders_clean AS ro
ON co.order_id = ro.order_id
WHERE ro.cancellation IS NULL
GROUP BY co.order_id
)
SELECT
MAX(Number_of_Pizza) AS [Max Number of Pizzas in a Single Order]
FROM Pizza_count;
```

**7. For each customer, how many delivered pizzas had at least 1 change and how many had no changes?**

```sql
select customer_id,
count(
case when exclusions is not null or extras is not null then 1 end )as at_least_one_change,
count(
case when exclusions is null and extras is null then 1 end ) as no_changes
from
pizza_runner.vw_customer_orders_clean as co
inner join pizza_runner.vw_runner_orders_clean as ro
on co.order_id=ro.order_id
where cancellation is null
group by customer_id
```

**8. How many pizzas were delivered that had both exclusions and extras?**

```sql
select 
count(pizza_id) as both_exclusions_extras
from
pizza_runner.vw_customer_orders_clean as co
inner join pizza_runner.vw_runner_orders_clean as ro
on co.order_id=ro.order_id
where cancellation is null and exclusions is not null and extras is not null
```

**9. What was the total volume of pizzas ordered for each hour of the day?**

```sql
select datepart(HOUR, order_time) as Hours,
count(*) as Number_of_Pizza
from
pizza_runner.vw_customer_orders_clean 
group by datepart(HOUR, order_time)
```

**10. What was the volume of orders for each day of the week?**

```sql
select  datename(WEEKDAY, order_time) as Days,
count(*) as Number_of_Pizza
from
pizza_runner.vw_customer_orders_clean 
group by datename(weekday, order_time),
datepart(weekday, order_time)
order by datepart(weekday, order_time)
```
---

**B. Runner and Customer Experience**

**1. How many runners signed up for each 1 week period? (i.e. week starts 2021-01-01)**

```sql
select datediff(day, '2021-01-01', registration_date)/7+1 as Week_Number,
count(*) as Number_of_Runners
from pizza_runner.runners
group by datediff(day, '2021-01-01', registration_date)/7
```

**2. What was the average time in minutes it took for each runner to arrive at the Pizza Runner HQ to pickup the order?**

```sql
select 
runner_id,
avg(datediff(minute, order_time, pickup_time)) as Average_Time
from pizza_runner.vw_runner_orders_clean as ro
inner join pizza_runner.vw_customer_orders_clean as co
on ro.order_id=co.order_id
where pickup_time is not null
group by runner_id 
```

**3. Is there any relationship between the number of pizzas and how long the order takes to prepare?**

```
select
co.order_id,
count(*) as Number_of_Pizzas,
datediff(
minute,
min(order_time),
min(pickup_time)
) as Order_to_Pickup_Minutes
from pizza_runner.vw_runner_orders_clean as ro
inner join pizza_runner.vw_customer_orders_clean as co
on ro.order_id = co.order_id
where pickup_time is not null
and cancellation is null
group by  co.order_id
order by  co.order_id;
```

**4. What was the average distance travelled for each customer?**

```sql
select
customer_id,
cast(avg(distance) as decimal(10,2)) as average_distace
from pizza_runner.vw_runner_orders_clean as ro
inner join pizza_runner.vw_customer_orders_clean as co
on ro.order_id = co.order_id
where cancellation is null
group by  customer_id
```
**5. What was the difference between the longest and shortest delivery times for all orders?**

```sql
select
max(duration)-min(duration) as time_difference
from pizza_runner.vw_runner_orders_clean as ro
inner join pizza_runner.vw_customer_orders_clean as co
on ro.order_id = co.order_id
where cancellation is null
```
**6. What was the average speed for each runner for each delivery and do you notice any trend for these values?**

```sql
select runner_id,
co.order_id,
cast(distance/nullif(duration/60.0, 0) as decimal(10,2)) as speed_kmh
from pizza_runner.vw_runner_orders_clean as ro
inner join pizza_runner.vw_customer_orders_clean as co
on ro.order_id = co.order_id
where cancellation is null
```

**7. What is the successful delivery percentage for each runner?**

```sql
select runner_id,
cast(sum(case when cancellation is  null then 1 else 0 end ) * 100.0 / count(*) as decimal(10,2))
from pizza_runner.vw_runner_orders_clean 
group by runner_id
```

---

**C. Ingredient Optimisation**

**1. What are the standard ingredients for each pizza?**

```sql
select
pizza_name,
string_agg(topping_name, ', ') as standard_ingredients
from pizza_runner.vw_pizza_toppings_clean
group by pizza_name
```

**2. What was the most commonly added extra?**

```sql
SELECT
pt.topping_name,
COUNT(*) AS times_added
FROM pizza_runner.vw_customer_orders_clean AS co
CROSS APPLY STRING_SPLIT(co.extras, ',') AS s
INNER JOIN pizza_runner.pizza_toppings AS pt
ON TRY_CONVERT(INT, TRIM(s.value)) = pt.topping_id
GROUP BY pt.topping_name
ORDER BY times_added DESC;
```

**3. What was the most common exclusion?**

```sql
select
pt.topping_name,
count(*) as excluded_times
from pizza_runner.vw_customer_orders_clean as co
cross apply string_split(co.exclusions, ',') as s
inner join pizza_runner.pizza_toppings as pt
ON try_convert(INT, trim(s.value)) = pt.topping_id
group by pt.topping_name
order by excluded_times desc;
```

**4. Generate an order item for each record in the customers_orders table in the format of one of the following:**

- Meat Lovers 
- Meat Lovers - Exclude Beef
- Meat Lovers - Extra Bacon
- Meat Lovers - Exclude Cheese, Bacon - Extra Mushroom, Peppers

```sql
WITH exclusions AS
(
SELECT
co.order_id,
co.customer_id,
co.pizza_id,
STRING_AGG(pt.topping_name, ', ') AS excluded_toppings
FROM pizza_runner.vw_customer_orders_clean AS co
CROSS APPLY STRING_SPLIT(co.exclusions, ',') AS s
INNER JOIN pizza_runner.pizza_toppings AS pt
ON TRY_CONVERT(INT, TRIM(s.value)) = pt.topping_id
GROUP BY
co.order_id,
co.customer_id,
co.pizza_id,
co.exclusions
),
extras AS
(
SELECT
co.order_id,
co.customer_id,
co.pizza_id,
STRING_AGG(pt.topping_name, ', ') AS extra_toppings
FROM pizza_runner.vw_customer_orders_clean AS co
CROSS APPLY STRING_SPLIT(co.extras, ',') AS s
INNER JOIN pizza_runner.pizza_toppings AS pt
ON TRY_CONVERT(INT, TRIM(s.value)) = pt.topping_id
GROUP BY
co.order_id,
co.customer_id,
co.pizza_id,
co.extras
)
SELECT
co.order_id,
pn.pizza_name,
CASE
WHEN e.excluded_toppings IS NULL
AND ex.extra_toppings IS NULL
THEN pn.pizza_name

ELSE CONCAT(
pn.pizza_name,
CASE
WHEN e.excluded_toppings IS NOT NULL
THEN CONCAT(' - Exclude ', e.excluded_toppings)
ELSE ''
END,
CASE
WHEN ex.extra_toppings IS NOT NULL
THEN CONCAT(' - Extra ', ex.extra_toppings)
ELSE ''
END
)
END AS order_item
FROM pizza_runner.vw_customer_orders_clean AS co
INNER JOIN pizza_runner.pizza_names AS pn
ON co.pizza_id = pn.pizza_id
LEFT JOIN exclusions AS e
ON co.order_id = e.order_id
AND co.customer_id = e.customer_id
AND co.pizza_id = e.pizza_id
AND co.exclusions IS NOT NULL
LEFT JOIN extras AS ex
ON co.order_id = ex.order_id
AND co.customer_id = ex.customer_id
AND co.pizza_id = ex.pizza_id
AND co.extras IS NOT NULL
ORDER BY co.order_id;
```

**5. Generate an alphabetically ordered comma separated ingredient list for each pizza order from the customer_orders table and add a 2x in front of any relevant ingredients**
- For example: "Meat Lovers: 2xBacon, Beef, ... , Salami"
  
```sql

```

**6. What is the total quantity of each ingredient used in all delivered pizzas sorted by most frequent first?**

```sql

```
