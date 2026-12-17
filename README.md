# Power BI dashboards for the data-analyst projects

Power BI versions of the three data-analyst projects on this GitHub profile, the
ones whose only dashboard layer so far was Excel. Each project gets a proper
star schema, a paste-ready DAX measure library, a rendered picture of the report
pages, and a build sheet that walks through rebuilding it in Power BI Desktop.

## The one honest limit

Power BI Desktop only runs on Windows, and a `.pbix` is a binary that only
Desktop can write. **There is no .pbix in this folder and there is no way to make
one from a script.** What is here is everything a .pbix needs, so the rebuild is
assembly rather than design work.

## Order to use it

1. **Look at the report first.** `03-dashboard/*.png` (one image per page) or
   `*_PowerBI_Report.pdf` (both pages). These are the target.
2. **Open `04-build-sheet.md`.** It is the click-by-click plan: which file goes
   in which table, which relationship, which visual, which field, which colour.
3. **Load `01-data/`** into Power BI Desktop (Get data > Text/CSV). It is
   already modelled: facts, dimensions, surrogate keys, no cleaning needed.
4. **Paste `02-dax/`** into the model, one measure at a time. Every measure has
   the format string it needs in the comment above it.
5. **Import `05-theme/`** (View > Themes > Browse for themes) so the colours and
   card styling match the renders.

## What is in each project folder

| Folder | File | What it is |
|---|---|---|
| `01-data/` | CSV per table | Clean star schema, ready to load. Facts have keys, dimensions have labels. |
| `02-dax/` | `DAX_*.md` | 30+ measures with comments: volumes, rates, time intelligence, ranking, conditional-colour helpers. |
| `03-dashboard/` | PNG + PDF | The rendered report pages, built from the project's own data. |
| `04-build-sheet.md` | | Numbered build instructions, plus the modelling trap to avoid in each project. |
| `05-theme/` | `.json` | Power BI theme file with that project's palette. |

## The three projects

### fraudscope-banking-fraud-investigation
PaySim mobile money, 6.36M transactions, 8,213 confirmed frauds, 31 days.
Model: `fact_transactions_by_type_day_hour` (2,730 rows, full population) with
`dim_type`, `dim_hour`, `dim_day`, plus `fact_alert_sample` (26,213 rows,
case-control) with `dim_risk_tier`.

Page 1, overview: fraud rate by hour (peaks at 04:00 with 22.3%), fraud rate by
transaction type, where the fraud money sits by amount band, fraud value by day.
Page 2, investigation: the "investigate in score order" cumulative curve, fraud
signal precision/recall, the top of the alert queue, risk tier performance.

### online-retail-sales-analytics
UCI Online Retail II, £19.6M gross over 25 months, 39,516 orders, 5,852
customers. Model: `fact_sales_by_invoice` with `dim_date`, `dim_customer`
(RFM), `dim_country`, and `fact_product_month` with `dim_product`.

Page 1, sales: monthly net revenue and the autumn peak, revenue by country (UK
holds 85.4%), top products, revenue by RFM segment. Page 2, customers: Pareto
concentration (top 10% of customers hold 63.9% of revenue), segment size vs
value, order frequency, an At Risk win-back list.

### supplychain-iq-dashboard
DataCo supply chain, 180,519 order lines, $36.78M sales, Jan 2015 to Jan 2018.
Model: `fact_order_lines` with `dim_date`, `dim_product`, `dim_region`,
`dim_shipping_mode`.

Page 1, operations: monthly sales, late delivery by shipping mode, sales by
market, delivery status mix. Page 2, risk and profit: margin by discount band,
promised vs actual shipping days, model risk tiers, high-risk lines worth
chasing.

## Where the numbers come from

Every figure in the rendered pages is computed from the data already in this
repository - the same extracts the Excel workbooks were built on:

- FraudScope: the workbook's `Cube_Data` (aggregated over all 6.36M rows) and
  `Txn_Data` (the 26,213-row case-control sample).
- Online Retail II: the workbook's `InvoiceData` (46,921 invoice rows),
  `RFM Customers` and `Product x Month`.
- SupplyChain IQ: the workbook's `Data` sheet (180,519 rows).

Nothing is illustrative and no number was typed by hand.

## Two things worth knowing before presenting these

- The FraudScope sample page is case-control, so its fraud rate is 31%, not the
  population rate of 0.129%. Page 1 measures the population, page 2 measures the
  sample, and both pages say so in the footer. Mixing them in one visual is the
  one way to get a wrong answer out of this model.
- In SupplyChain IQ, lateness is a shipping-mode problem, not a geography
  problem: First Class is late 95% of the time and Standard Class 38%, and the
  rate moves less than one point across the five markets.
