# DataCo Supply Chain Dashboard: Late Deliveries and Profitability Analysis

A Power BI project on 180K order lines from DataCo's supply chain. I cleaned the raw CSV in Power Query, rebuilt it as a star schema, and wrote DAX measures to find out where deliveries go wrong and which products actually make money.


## Key Insights

**1. More than half of the orders arrive late, and it's not a regional problem.**
- *Evidence:* Of 63K non-cancelled orders, 57% were late and only 19% were on time (the other 24% shipped early). Late rate by region stays in a narrow band, around 0.58 to 0.60 for the worst regions.
- *Recommendation:* Since every region looks the same, the cause is probably in the process (scheduling or carrier handling), not in one market. I would start by auditing how scheduled shipping days are set.

**2. The "faster" shipping modes are the ones missing their schedule.**
- *Evidence:* Average delay is 2.0 days for Second Class and 1.0 day for First Class, versus 0.5 for Same Day and about 0 for Standard Class.
- *Recommendation:* The promised delivery windows for First and Second Class look too tight. Either make them more realistic or fix the carrier performance behind them.

**3. Profit is concentrated in a few categories, and margins are thin.**
- *Evidence:* Total sales are 36.78M with a profit of 3.97M, so the margin is about 11%. Discounts add up to 3.73M, roughly 10% of sales. Fishing alone brings 6.9M in sales and 0.76M in profit (about 19% of all profit).
- *Recommendation:* Review the discount policy on low-margin categories and protect the top categories first.

## Dashboard Pages

**1. Executive overview**: total sales, profit, margin, orders, with trends and regions.

**2. Shipping & Delivery Performance**: late rate, on-time rate, delay days by shipping mode, trend, and region.

**3. Products & Profitability**: sales, profit and margin by category, discount vs profit, top 10 products.

## Project Overview

- **Goal:** Understand why so many orders are late and see which products and categories drive profit.
- **Questions it answers:**
  - What share of orders are late, on time, or early?
  - Which shipping modes and regions have the biggest delays?
  - Is the late rate getting better or worse over time?
  - Which categories and products bring the most profit, and where do discounts hurt?
- **Who it's for:** A supply chain or operations manager who needs to spot delivery problems quickly.

## Data

- **Source:** [DataCo Smart Supply Chain for Big Data Analysis](https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis) on Kaggle (file used: `DataCoSupplyChainDataset.csv`).
- **Size:** about 180K rows and 53 columns, one row per order item (about 66K distinct orders).
- **Period:** January 2015 to early 2018. The last month is incomplete, which is why sales drop at the end of the line chart.

## Data Modeling

**The problem:** The raw file is one wide flat table with 53 columns. Customer, product, location and shipping details are repeated on every row.

**The fix:** A star schema with one fact table and 7 dimensions.

| Table | What it holds |
|---|---|
| `fact_table` | Order items with sales, discount, profit, and shipping days |
| `dim_customers` | Customer name, city, country, segment |
| `dim_product` | Product, category, department, price |
| `dim_delivery_location` | Order city, state, country, region |
| `dim_shipping` | Shipping mode + delivery status |
| `dim_order_status` | Payment type + order status |
| `dim_order_date` | Order date with year, quarter, month |
| `dim_shiping_date` | Shipping date with year, quarter, month |

**Design decisions:**
- **Grain:** one row per order item. Because an order can have several items, I count orders with `DISTINCTCOUNT` on `Order Id`.
- **Junk dimensions:** `dim_shipping` and `dim_order_status` each combine two low-cardinality columns into one small table with a surrogate key.
- **Two date tables:** order date and shipping date each have their own table, so I can analyze both.
- **Measures tables:** measures live in three separate tables (`orders&sales KPIs`, `delivery performance KPIs`, `time intelligence`) to keep the field list clean.
- **Relationships:** all one-to-many, single direction, from dimensions to the fact table.

## Power Query Steps

1. Loaded the CSV and set the correct data type for all 53 columns.
2. Dropped columns I didn't need: email, password, street, zipcode, product image and description, latitude and longitude, and others. This took the fact table from 53 to 20 columns.
3. Built each dimension from the same source: kept only its columns, removed duplicates, and added an index as the key (`delivery_location_id`, `shipping_status_mode_id`, `order_status_key`).
4. Merged those keys back into the fact table (left outer join on the original text columns), then removed the text columns from the fact.
5. Renamed `Product Card Id` to `product_id` and combined first and last name into `customer_name`.
6. Created the date tables from the order and shipping dates, with year, quarter, month and month name.
7. Removed duplicate rows from the fact table.

## Key DAX Measures

```DAX
-- Excludes cancelled shipments, so the rate isn't diluted
eligible orders = CALCULATE([total orders], dim_shipping[Delivery Status] <> "Shipping canceled")

-- Share of eligible orders that arrived late
late delivery rate = DIVIDE([late orders], [eligible orders], 0)

-- One value per order, so orders with many items aren't over-counted
average actual shiping days =
AVERAGEX(
    VALUES(fact_table[Order Id]),
    CALCULATE(MAX(fact_table[Days for shipping (real)]))
)

-- Actual days minus scheduled days (the scheduled version uses the same pattern)
average delay days = [average actual shiping days] - [average scheduled shiping days]

-- Same period last month
previous month orders = CALCULATE([total orders], DATEADD(dim_order_date[date], -1, MONTH))

-- Month-over-month change in orders
MoM orders growth = DIVIDE([total orders] - [previous month orders], [previous month orders], 0)
```

## Tools Used

- Power BI Desktop (report design, PBIP project format)
- Power Query (M) for cleaning and shaping
- DAX for measures and time intelligence
- Data modeling (star schema)

## Contact

**Mahmoud Abdalrahman El-Sokary**
- LinkedIn: https://www.linkedin.com/in/mahmoud-abdalrahman-el-sokary-101982283/
- Email: mahmoudelsukary8@gmail.com
- GitHub: https://github.com/Mahmoud-Elsokary
