# customer-segmentation
# Customer Segmentation using MySQL

Segmenting e-commerce customers by purchasing behaviour (RFM analysis) and identifying high-value buyers, using **CTEs** and **window functions** (`NTILE`, `RANK`, `DENSE_RANK`) in MySQL.

## Objective
Group customers into meaningful segments based on **how recently** they bought, **how often** they buy and **how much** they spend, so a business can find its best customers and target each group differently.

## Dataset
- Source: Ecommerce Consumer Behavior Analysis dataset (sample of the first **200 customers**)
- File: `Ecommerce_Consumer_Behavior_200_rows.csv` (28 columns)
- Columns used for segmentation:

| Column | Meaning | RFM |
|---|---|---|
| `Customer_ID` | Unique customer | - |
| `Time_of_Purchase` | Date of purchase | Recency (R) |
| `Frequency_of_Purchase` | How often the customer buys | Frequency (F) |
| `Purchase_Amount` | Amount spent | Monetary (M) |

## Tools and SQL concepts
- MySQL 8.0 (window functions need 8.0 or higher), MySQL Workbench
- CTE (`WITH`)
- `NTILE(5)` to score customers from 1 to 5
- `RANK()` and `DENSE_RANK()` with `PARTITION BY`
- `CASE`, `GROUP BY`, `VIEW`, `SUM() OVER ()`

## Method
1. Create the table and load the cleaned data (amount as a number, date as a real date).
2. Give each customer an R, F and M score from 1 (lowest) to 5 (best) using `NTILE(5)` inside a CTE.
3. Assign a segment with a `CASE` rule:
   - **Champions**: R, F and M scores all 4 or 5
   - **Big Spenders**: M score 4 or 5
   - **Frequent Buyers**: F score 4 or 5
   - **Inactive**: R score 1 or 2
   - **Regular**: everyone else
4. Summarise each segment: customers, average spend, revenue and share of revenue.
5. Rank the top high-value buyers with `RANK()`.
6. Find the top 3 spenders in each segment with `DENSE_RANK() ... PARTITION BY`.

## How to run
1. Open `customer_segmentation_simple.sql` in MySQL Workbench.
2. Click the lightning button (nothing highlighted) to run the whole script.
3. Three result tabs appear: segment summary, top 10 high-value buyers, and top 3 spenders per segment.

The SQL file already contains the 200 cleaned rows, so the CSV does not need to be imported.

## Results (200 customers, total revenue 54,409.96)

| Segment | Customers | Avg amount | Revenue share |
|---|---|---|---|
| Big Spenders | 67 | 411.64 | 50.7% |
| Regular | 45 | 172.72 | 14.3% |
| Frequent Buyers | 44 | 165.24 | 13.4% |
| Inactive | 31 | 215.17 | 12.3% |
| Champions | 13 | 393.64 | 9.4% |

**Key finding:** high-value buyers (Champions and Big Spenders) are **40% of customers (80 of 200)** but bring in about **60% of revenue**.

## Limitations
- Each customer has one purchase record, so "Monetary" is a single purchase amount, not lifetime spend.
- The segment rules are my own choice and can be adjusted.
- `NTILE` splits customers into equal-sized groups, so customers with the same frequency can land in different groups.
- Small sample (200 rows), meant for learning and demonstration.

## Files
- `customer_segmentation_simple.sql`: complete script (create, load, segment, analyse)
- `Ecommerce_Consumer_Behavior_200_rows.csv`: the sample dataset
