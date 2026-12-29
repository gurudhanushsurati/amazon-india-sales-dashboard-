# Amazon India Sales Dashboard

**Student:** Surati Guru Dhanush | **Tool used:** Microsoft Excel

## 1. Project overview
This project builds a management dashboard for Manoj to submit to his manager, Ravi, who comes from a non-technical background. It consolidates sales, profit, product performance, order status, payment methods, fulfillment channels, and state-level performance into a single view so Ravi can track business health and make decisions quickly.

## 2. Dataset
The workbook analyzes 10,000 Amazon India orders and 24,926 total units sold across five product categories (Electronics & Mobiles, Home & Kitchen, Apparel & Fashion, Beauty & Personal Care, and Pantry & Groceries) and ten states, with monthly trend coverage noted in the project summary from January 2024 to August 2026. It covers every section of the brief: overall sales and profit performance, category and product performance, order status and revenue loss, and payment, fulfillment, and geographic performance. Source file: `data/Amazon Sales Data India.xlsx` (kept unedited).

## 3. Data preparation
* Checks done: Verified row totals and Grand Totals across PivotTables, checked currency/number formatting in INR, and kept the original dataset in `data/Amazon Sales Data India.xlsx` unedited.
* Fields created: Grouped transaction data into monthly/yearly trend buckets for the monthly sales and profit analysis, and calculated derived KPIs (Profit Margin % and Average Order Value).
* How cancelled and returned orders were treated: Tracked separately in the order-status summary (500 cancelled and 485 returned out of 10,000 orders) and broken down by category so revenue loss and fulfillment exceptions remain visible alongside completed sales.

## 4. KPI definitions
* **Total Sales** = Sum of `Total_Sales_INR` across orders (linked dynamically from PivotTable/summary cells, e.g., `='Obj-2.1'!B10`; `₹15,57,89,893.89` / `₹15.58 Cr`)
* **Total Profit** = Sum of `Profit_INR` across orders (linked from `Obj-2.2`; `₹3,31,67,008.49` / `₹3.32 Cr`)
* **Profit Margin %** = `Total Profit / Total Sales` (`~21.29%`)
* **Total Orders** = Count of `Order_ID` (`10,000`, linked from `Obj-3.1`)
* **Total Units Sold** = Sum of `Quantity` (`24,926`, linked from `Obj-2.3`)
* **Average Order Value (AOV)** = `Total Sales / Total Orders` (`~₹15,579`)
* **Return Rate %** = `Returned Orders / Total Orders` (`485 / 10,000 = 4.85%`)
* **Cancellation Rate %** = `Cancelled Orders / Total Orders` (`500 / 10,000 = 5.00%`)

## 5. Dashboard preview
[![Dashboard](screenshots/Amazon%20Sales%20Dashboard.png)](screenshots/Amazon%20Sales%20Dashboard.png)

## 6. Key findings
1. **Electronics & Mobiles** drives ~79.3% of total sales (`₹12,35,69,507.07`) and ~79.3% of total profit (`₹2,63,10,257.24`), while **Apparel & Fashion** (`6,452` units) is close behind Electronics (`7,579` units) in volume.
2. Order fulfillment is strong overall (`8,147` delivered and `868` shipped out of `10,000`), with a `4.85%` return rate and `5.00%` cancellation rate; **Electronics & Mobiles** (`300`) and **Apparel & Fashion** (`258`) account for `56.6%` of combined returns and cancellations.
3. **UPI** leads payments at ~50.4% of sales (`₹7,85,15,436.26`), **Amazon (FBA)** leads fulfillment at ~69.0% of sales (`₹10,75,28,288.07`), and **Maharashtra** (`₹2,95,54,237.21`, `1,840` orders), **Karnataka** (`₹2,44,15,704.16`, `1,515` orders), and **Delhi** (`₹2,23,61,687.04`, `1,444` orders) are the top state markets.
4. Total sales moved slightly from `₹5.70 crore` in 2024 to `₹5.74 crore` in 2025, and total profit moved from `₹1.21 crore` to `₹1.22 crore`, with monthly fluctuations across the observed window.

## 7. Recommendations
1. **Reduce exceptions in top-volume categories:** Because Electronics & Mobiles and Apparel & Fashion generate over half of cancellations and returns, audit sizing guides, product descriptions, and pre-dispatch quality checks on high-return SKUs.
2. **Diversify revenue beyond electronics:** Cross-sell Home & Kitchen and Beauty & Personal Care to bundles/repeat buyers so overall revenue is less dependent on one category.
3. **Double down on high-leverage channels and states:** Protect UPI checkout reliability and FBA inventory allocation while testing targeted promotions in lower-volume tracked states such as Rajasthan and Kerala.

## 8. How to use the dashboard
Open `dashboard/Amazon Sales Dashboard.xlsx` (or view `screenshots/Amazon Sales Dashboard.png` and `screenshots/Amazon Sales Dashboard.pdf` for a quick read-only check). The submitted workbook is presented as a static executive snapshot without active slicers; if interactive filtering is added later, connect slicers via Report Connections to all PivotTables and clear filters before saving.

## 9. Limitations
* Slicers were omitted from the final submitted snapshot, so drill-down filtering requires inspecting the underlying PivotTable sheets.
* Exact raw row/column counts and final date-range reconciliation should be verified directly against the untouched file in `data/Amazon Sales Data India.xlsx`.
* State-level comparisons cover the 10 states shown in the summary tables, and the `Obj-2.4` top-10 product view reflects only the top 10 items rather than the full catalog.
