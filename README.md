# Sales Analytics Dashboard

An interactive, three-page Power BI report analyzing 2024–2026 sales for a Canadian industrial supply distributor across products, suppliers, provinces, and sales channels.

**Tools:** Power BI Desktop, DAX

![Overview page](images/overview.png)

## Project Goal

Give sales and purchasing teams a single place to answer:

- How are revenue and gross margin trending month to month and year over year?
- Which product segments, SKUs, and suppliers drive sales, and which ones dilute margin?
- How do sales split across provinces and channels (Account Sales, Branch, Online)?

## Dataset

| Table | Type | Contents |
|---|---|---|
| `Sales` | Fact | Transaction-level sales: date, SKU, province, sales channel, units, revenue, cost |
| `Product` | Dimension | SKU, product segment |
| `Suppliers` | Dimension | Supplier name and attributes |

Coverage: Jan 2024 – Dec 2026, 6 provinces, 3 sales channels, 6 product segments, 12 suppliers, 186,876 units sold.

## Data Model

A star schema with `Sales` at the center, related to the `Product` and `Suppliers` tables (one-to-many), so every slicer filters every visual consistently.

## DAX Measures

| Measure | Description |
|---|---|
| `Tot Sales` | Total revenue |
| `Gross Profit` | Revenue minus cost of goods sold |
| `Gross Margin` | Gross profit ÷ revenue |
| `Units Sold` | Total units sold |
| `Negative Margin Rows` | Count of transactions sold below cost |

## Report Pages

All pages share a page navigator and synced slicers for **Year, Province, Sales Channel, Product Segment, and Supplier Name**.

1. **Overview:** KPI cards (Revenue, Gross Profit, Gross Margin, Units Sold), a monthly sales and gross margin % combo chart by year, sales by product segment, sales by channel, and gross margin % by segment.
2. **Products & Suppliers:** top 10 SKUs by sales, a supplier scatter chart (sales vs. gross margin, sized by units sold), and a supplier table with segment, sales, gross profit, and negative-margin rows.
3. **Province & Channels:** sales by province stacked by product segment, a province × channel matrix, and a monthly sales trend by channel.

## Key Findings

- **$15.7M revenue** and **$4.36M gross profit**, a **27.9% gross margin** overall.
- **Account Sales** brought in **57%** of revenue ($8.89M), ahead of Branch ($3.95M) and Online ($2.82M).
- **Ontario** was the largest market at **36%** of sales ($5.58M), followed by Quebec ($3.39M) and British Columbia ($2.67M).
- The two largest suppliers, **Pinecrest Material Handling** and **Ridgeway Warehouse Products**, made up **29% of sales** but had the **lowest margins** (23.7% and 25.3%), compared with up to 33.7% for Harbourcrest Protective Products.
- All **20 negative-margin transactions** came from a single supplier, **Maplebridge Safety Supply**, which makes it a clear target for a pricing review.

## Screenshots

| Overview | Products & Suppliers | Province & Channels |
|---|---|---|
| ![](images/overview.png) | ![](images/products_suppliers.png) | ![](images/province_channels.png) |

A PDF export of all three pages is in [`Sales_Dashboard_Visuals.pdf`](Sales_Dashboard_Visuals.pdf).

## How to Use

1. Download `Sales_Analytics_Dashboard.pbix`.
2. Open it in [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows).
3. Use the page navigator to switch pages, and the slicers to filter by year, province, channel, segment, or supplier.

## Repository Contents

```
├── Sales_Analytics_Dashboard.pbix   # Power BI report
├── Sales_Dashboard_Visuals.pdf      # PDF export of all pages
├── images/                          # Page screenshots for this README
└── README.md
```

## Author

**Edward Hoyles** · [GitHub](https://github.com/edwardwhoyles1) · edwardwhoyles@gmail.com
