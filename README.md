# Looker E-commerce Excel Dashboard

An interactive Excel dashboard analyzing e-commerce revenue, customers and website activity using Power Query, Power Pivot, DAX, PivotTables, PivotCharts and slicers.

## Executive summary

The workbook reports **$10.83M in revenue**, **125,226 orders** and an **average order value of $86.46**. The model contains 100,000 users and 29,120 products. Revenue increased from approximately $2,125 in January 2019 to $797,741 in January 2024 in the monthly series.

## Key findings

### Sales

- Houston leads the distribution centers shown with **$1.58M**, followed by Memphis at **$1.42M** and Chicago at **$1.33M**. Charleston is lowest at **$0.67M**.
- The revenue split shown is **53% male and 47% female**. Outerwear & Coats and Jeans are leading categories in the chart.
- The revenue forecast projects approximately **$1.70M for January 2025**. Its displayed lower and upper bounds are approximately $1.50M and $1.90M. These are projections and should be validated against subsequent actuals.

### Customers

- The dashboard shows an approximately even gender split. The 56+ group is the largest displayed age band, though it covers a wider age range.
- Average order value varies little across age groups, from **$85.87** for ages 46–55 to **$86.81** for ages 26–35.
- Guangdong leads the regions shown by customer count, followed by England and California.

### Website activity

- The dashboard reports **681,759 sessions** and **2,431,963 events**. Email is the largest traffic source by event volume, followed by Adwords. Chrome leads browser usage.
- The displayed average is **8.52 sessions per user**. The 'Unique Visitors' card equals the event count, so it should not be interpreted as a distinct visitor count without checking the measure.

## Dashboard pages

| Page | Content |
| --- | --- |
| Home | Navigation |
| Overview | Revenue, orders, AOV, users, products, trends and leading regions |
| Sales | Revenue by gender, category, brand and distribution center; revenue forecast |
| Customer Analytics | Age, gender, regions, top customer labels and AOV by age |
| Website Analytics | Sessions, events, traffic sources, browsers and event types |

## Data and model

The project uses the [Looker E-commerce BigQuery dataset](https://www.kaggle.com/datasets/mustafakeser4/looker-ecommerce-bigquery-dataset). The embedded model includes users, inventory, order items, orders, events, distribution centers and products. Slicers support filtering by year, month, department and state where available.

## Interpretation notes

- Overview's revenue and order trend charts group by month across years. Use the year slicer or a year-month series to assess chronological growth.
- Customer labels in the top-customer chart are first names. Use a unique user ID for individual rankings.
- The AOV chart uses a narrow vertical scale. The numeric difference across age groups is less than $1.
- Regions include states, provinces and other geographic areas.

## Getting started

[analysis.xlsx](analysis.xlsx) is stored using Git LFS. Install Git LFS, clone the repository and run `git lfs pull` if needed. Open the workbook in Microsoft Excel for Windows with Power Pivot support. Query refresh may require access to the original sources.

## Dashboard preview

![Home](<Home Page.png>)

![Overview](OverView.png)

![Sales](Sales.png)

![Customers](Customer.png)

![Website](Website.png)

## Author

**Mohamed Mahfouz** · Data Analyst · [GitHub](https://github.com/mohamedmahfouz604) · [LinkedIn](https://www.linkedin.com/in/mohamed-mahfouz-434283357)
