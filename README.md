# Looker E-commerce Excel Dashboard

An interactive Excel analysis of a fictional fashion retailer. The report explores sales performance, customer segments and website behavior using Power Query, Power Pivot, DAX, PivotTables, PivotCharts and slicers.

## Dataset

The source is the synthetic [theLook E-commerce dataset](https://console.cloud.google.com/marketplace/product/bigquery-public-data/thelook-ecommerce). The CSV snapshot is available in [data](data/). The seven tables connect through order, user, product, inventory and distribution-center identifiers.

| File | Rows | What it contains |
| --- | ---: | --- |
| [users.csv](data/users.csv) | 100,000 | Customer demographics, location, registration date and acquisition source |
| [orders.csv](data/orders.csv) | 125,226 | Order status, customer, timestamps and item count |
| [order_items.csv](data/order_items.csv) | 181,759 | Individual order lines, sale price, product and fulfillment dates |
| [products.csv](data/products.csv) | 29,120 | Product names, brands, categories, departments, costs and retail prices |
| [inventory_items.csv](data/inventory_items.csv) | 490,705 | Inventory units, product attributes, cost and distribution center |
| [distribution_centers.csv](data/distribution_centers.csv) | 10 | Distribution center names and coordinates |
| [events.csv](data/events.csv) | 2,431,963 | Website events, session IDs, timestamps, traffic sources, browsers and event types |

The snapshot was checked against the workbook. The sum of order-line sale prices is $10,827,118.91, matching the Overview card. The order, user, product, session and event counts also match the corresponding workbook indicators.

## Dashboard report

### Home

![Home](<Home Page.png>)

The Home page provides navigation to the four analytical views.

### Overview

![Overview](OverView.png)

The KPI cards summarize $10.83M in sales, 125,226 orders, $86.46 average order value, 100,000 registered users and 29,120 products. Revenue is the sum of line sale prices; dividing it by the order count gives the displayed average order value.

- **Revenue Trend** now plots year-month revenue, rising from about $2,125 in January 2019 to $797,741 in January 2024. **Orders Trend** still groups order counts by calendar month across years, so the two charts use different time groupings.
- **Top 10 States** compares revenue across the displayed regions. Guangdong has the tallest bar, followed by England and California. The labels include provinces and broader regions, so the ranking is best read as a regional comparison.

### Sales

![Sales](Sales.png)

- **Revenue by Gender** shows 53% for male and 47% for female customers. The customer page shows an approximately even customer split. This suggests a modest difference in revenue per registered customer, which could reflect purchase frequency or basket value.
- **Revenue by Category** highlights Outerwear & Coats and Jeans among the leading categories. Higher revenue can reflect more units, higher prices or both. Compare quantities and average sale prices to distinguish these effects.
- **Top 10 Brands** shows relatively similar values among the leading brands, with Calvin Klein around $209K. The leading brand accounts for about 2% of total revenue, indicating that sales are spread across many brands.
- **Revenue by Distribution Center** ranges from $0.67M in Charleston to $1.58M in Houston. Memphis ($1.42M) and Chicago ($1.33M) follow Houston. Differences may reflect the volume and mix of products served by each center.
- **Revenue Forecast** extends the monthly series to about $1.70M in January 2025, with displayed bounds of roughly $1.50M–$1.90M. The forecast extrapolates historical growth and should be tested against later actuals.

### Customer Analytics

![Customers](Customer.png)

- **Customers by Gender** shows an approximately 50/50 split.
- **Customers by Age** shows the 56+ group as the largest. This group spans more ages than the other bands, which helps explain its larger count.
- **Top 10 States by Customers** puts Guangdong ahead of England and California. Regional customer counts can be compared with regional revenue to identify differences in spending per customer.
- **Top 10 Customers by Revenue** now ranks individual user IDs by summed order-line sales and labels each bar with the full name and ID. Mark Baker (81262) leads at $1,738.97. This chart is a snapshot of the full CSV dataset and does not respond to slicers; rebuild the ranking when the data changes.
- **Average Order Value by Age Group** ranges from $85.87 for ages 46–55 to $86.81 for ages 26–35. The difference is under $1. The narrow chart scale makes these differences look larger.

### Website Analytics

![Website](Website.png)

The events table contains 681,759 distinct sessions and 80,045 distinct users. Dividing sessions by users gives approximately 8.52 sessions per user. The Registered Visitors card counts distinct nonblank event user IDs and displays 80,045. Total Events remains 2,431,963.

- **Traffic Source** shows Email leading with 1,091,988 events (about 45%), followed by Adwords with 731,144 (about 30%). Organic contributes 122,059 (about 5%). These are event counts, so they measure activity volume.
- **Browser Usage** shows Chrome with 1,218,687 events, about half of all events. Firefox and Safari each contribute roughly 20%.
- **Events Trend** compares activity by calendar month across years. Filter to one year to inspect the pattern within that year.
- **Event Types Distribution** shows 845,607 product events, 595,994 cart events and 181,759 purchase events. The counts describe event volume and cannot alone establish a session conversion rate.
- **Traffic Source × Event Type** compares the mix of activity by channel. Email has the highest event volume across several steps. Compare distinct sessions with purchases by source to assess conversion.

## Recommendations

1. Track category units and average sale prices alongside revenue to explain why Outerwear & Coats and Jeans lead.
2. Compare distribution-center revenue with shipment volume, costs and delivery times before changing capacity.
3. Avoid relying on age alone for basket-value targeting. Test offers by category and region, then compare results.
4. Measure purchase sessions, acquisition costs and revenue by traffic source before reallocating marketing spend.
5. Keep visitor counts distinct by user ID and customer rankings at the individual level. Consider a zero baseline for the AOV chart and year-month axes for other trends.
6. Validate the forecast on held-out months and update its bounds as new actuals arrive.

## Model notes

The Power Pivot table is named `order_item`. The `Revenue` measure sums `order_item[sale_price]`. The monthly trend uses `Revenue by Order Date` to pass the order-date filter to order items. The `Visitors` measure counts distinct nonblank `events[user_id]` values.

## Open the project

[analysis.xlsx](analysis.xlsx) and the CSV files use Git LFS. Install Git LFS, clone the repository and run `git lfs pull` if needed. Open the workbook in Excel for Windows with Power Pivot support. To refresh queries, point their source paths to the local CSV files.

## Author

**Mohamed Mahfouz** · Data Analyst · [GitHub](https://github.com/mohamedmahfouz604) · [LinkedIn](https://www.linkedin.com/in/mohamed-mahfouz-434283357)

