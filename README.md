# E-commerce Sales Analysis (Power BI)

A Power BI rebuild of my E-commerce Sales Analysis project originally developed in Microsoft Excel. The project features an interactive report with three pages: Overview, Profitability and Customers. It covers net sales, profit and customers.

**Tools:** Power BI Desktop, Power Query, DAX  
**Data source:** Synthetic e-commerce dataset created for portfolio practice. It does not represent real business transactions. The source CSV files are not included in this repo; the data is loaded in the PBIX.

## Dashboard

### Overview
![Overview Dashboard](screenshots/01_overview.png)

### Profitability
![Profitability Dashboard](screenshots/02_profitability.png)

### Customers
![Customers Dashboard](screenshots/03_customers.png)

Note: The Top 10 Products and Category charts have scrollbars. The full lists are visible in the PBIX file.

## Data model

| Table | Rows |
|---|---:|
| orders | 150 |
| order_items | 450 |
| products | 36 |
| customers | 34 |
| Calendar | 722 |

All relationships are active, many-to-one and single direction. Calendar is linked to `orders[order_date]`.

![Data model](screenshots/04_data_model.png)

## Measures

### Measure definitions

| Measure | What it shows |
|---|---|
| Net Sales | Total sales value across all orders, regardless of order status. |
| Realised Net Sales | Sales value from Delivered and Shipped orders only. |
| Success Rate | Percentage of orders that are Delivered or Shipped. |
| Failed Order Rate | Percentage of orders that are Cancelled or Returned. Processing orders count in neither rate. |
| Average Order Value | Realised Net Sales divided by the number of Delivered or Shipped orders. |
| Net Sales With Cost | Net sales value for products with a known cost price only. |
| Total Cost | Total product cost for products with a known cost price only. |
| Profit | Difference between Net Sales With Cost and Total Cost. |
| Realised Profit | Profit from Delivered and Shipped orders for products with a known cost price only. |
| Realised Profit Margin % | Realised profit as a percentage of realised net sales for products with a known cost price only. |
| Active Customers | Number of distinct customers with orders. |

### DAX formulas

```dax
Net Sales With Cost =
CALCULATE (
    [Net Sales],
    FILTER ( products, NOT ISBLANK ( products[cost_price] ) )
)

Total Cost =
SUMX (
    FILTER ( order_items, NOT ISBLANK ( RELATED ( products[cost_price] ) ) ),
    order_items[quantity] * RELATED ( products[cost_price] )
)

Profit = [Net Sales With Cost] - [Total Cost]

Realised Profit =
CALCULATE (
    [Profit],
    KEEPFILTERS ( orders[order_status] IN { "Delivered", "Shipped" } )
)

Realised Profit Margin % =
DIVIDE (
    [Realised Profit],
    CALCULATE (
        [Net Sales With Cost],
        KEEPFILTERS ( orders[order_status] IN { "Delivered", "Shipped" } )
    )
)
```

## Data cleaning log

- `orders.csv`: `order_id` "C" was corrected to 29 in Power Query.
- `products.category`: Standardised case differences and trailing spaces, replaced "and" with "&", and corrected "Stationary" to "Stationery". The NULL category for Travel Pillow (1034) was replaced with "Unknown" and kept as Unknown; no category was guessed.
- No rows were excluded.

## Data cautions

- The dataset contains about 6 orders per month, so the report makes no trend claims.
- Noise Cancelling Headphones (₹1,67,972) and Smartwatch Lite (₹1,67,952) are effectively tied on Net Sales.
- 3 of 36 products have no `cost_price`: Festival Gift Box (1036), Face Wash (1027) and Smartwatch Lite (1006). Their Net Sales is ₹2,11,063.80 (13.66% of all-orders Net Sales), so profit and margin cover 86.34% of all-orders Net Sales (87.49% on the realised basis). Costs are never treated as 0. The Gifts category is missing from the profit chart because its only product has no cost price.
- Wireless Mouse appears under two product IDs (1001 and 1035), so the report uses Maximum for `cost_price` when shown by `product_name`.
- One product, Travel Pillow, has category Unknown: Net Sales ₹33,552.00 across 12 orders, Realised Profit ₹17,116.00.
- The Customers page uses the customer's state (`customers[state_region]`). There are only 34 customers (Small Business has 7), so rankings can change with one or two customers.