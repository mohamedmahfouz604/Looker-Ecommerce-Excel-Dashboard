# Looker E-commerce Excel Dashboard

An interactive Excel business intelligence dashboard for exploring e-commerce sales, customers and website activity. The workbook uses Power Query, Power Pivot, a data model, PivotTables, PivotCharts and slicers.

## Workbook

[analysis.xlsx](analysis.xlsx) contains the dashboard and embedded data model. The file is stored using Git LFS because of its size.

## Dashboard pages

| Page | What it shows |
| --- | --- |
| Home | Dashboard navigation |
| Overview | Revenue and order trends, and leading regions |
| Sales | Revenue by distribution center, brand, category and gender, plus a revenue forecast |
| Customer Analytics | Customer age and gender, regional distribution, top customers and average order value by age group |
| Website Analytics | Traffic sources, event types, browser usage, event trends and traffic source by event type |

The workbook also contains a sheet named Sheet1. Slicers include year, month, department and state.

## Data and model

The analysis is based on the [Looker E-commerce BigQuery dataset](https://www.kaggle.com/datasets/mustafakeser4/looker-ecommerce-bigquery-dataset). The embedded model includes users, inventory, order items, orders, events, distribution centers and products.

## Getting started

1. Install Git LFS and run `git lfs install` before cloning the repository, or run `git lfs pull` in an existing clone.
2. Open `analysis.xlsx` in Microsoft Excel for Windows with Power Pivot support.
3. Use the Home page and slicers to explore the dashboard. Refreshing the underlying queries may require access to the original data sources.

GitHub's file preview cannot display the interactive workbook. Download the LFS file and open it in Excel.

## Dashboard preview

![Home](<Home Page.png>)

![Overview](OverView.png)

![Sales](Sales.png)

![Customers](Customer.png)

![Website](Website.png)

## Author

**Mohamed Mahfouz** · Data Analyst · [GitHub](https://github.com/mohamedmahfouz604) · [LinkedIn](https://www.linkedin.com/in/mohamed-mahfouz-434283357)
