# Build sheet - Online Retail II in Power BI Desktop

Time: about 40 minutes. Needs the free Power BI Desktop (Windows only).
A .pbix cannot be generated outside Windows, so this pack ships the clean data,
the DAX and rendered pictures of both pages instead.

Keep `03-dashboard/OnlineRetail_PowerBI_Sales.png` and
`OnlineRetail_PowerBI_Customers.png` open while you build.

---

## 1. Load the files

Home > **Get data** > **Text/CSV** > `01-data/` > **Load**, for each file:

| File | Table |
|---|---|
| `fact_sales_by_invoice.csv` | fact_sales_by_invoice |
| `dim_date.csv` | dim_date |
| `dim_customer.csv` | dim_customer |
| `dim_country.csv` | dim_country |
| `dim_product.csv` | dim_product |
| `fact_product_month.csv` | fact_product_month |

## 2. Data types

- `fact_sales_by_invoice`: Invoice, DateKey, Country = Text; Sales, Returns,
  NetSales = Fixed decimal; Units, CustomerKey = Whole number.
- `dim_date`: MonthStart = Date; Year, MonthNum, SortOrder = Whole number.
- `dim_customer`: CustomerID, CustomerKey, Recency, Frequency = Whole number;
  Monetary = Fixed decimal; Segment = Text.
- `fact_product_month`: StockCode, DateKey = Text; Revenue = Fixed decimal;
  Units = Whole number.

`fact_sales_by_invoice[Invoice]` is text on purpose: invoice numbers are
identifiers, not quantities.

## 3. Relationships

All many-to-one, single direction:

| From | To |
|---|---|
| fact_sales_by_invoice[DateKey] | dim_date[DateKey] |
| fact_sales_by_invoice[CustomerKey] | dim_customer[CustomerKey] |
| fact_sales_by_invoice[Country] | dim_country[Country] |
| fact_product_month[DateKey] | dim_date[DateKey] |
| fact_product_month[StockCode] | dim_product[StockCode] |

`dim_customer` row `CustomerKey = -1` is the "Guest (no ID)" bucket: 3,045
invoices have no customer id, and this keeps them in the sales totals without
creating a blank row.

Then: Table view > `dim_date` > select `MonthStart` > **Mark as date table**.
Sort `dim_date[MonthName]` by `dim_date[SortOrder]`, and
`dim_customer[Segment]` by `Segment Order` (calculated column, section 6 of the
DAX file).

## 4. Measures

Model view > right-click the table in the DAX file's section heading > **New
measure** > paste. Sections 1-3 cover both pages; the rest is optional polish.

## 5. Theme and canvas

View > Themes > **Browse for themes** > `05-theme/Online_Retail_Blue.json`.
Canvas background `#F4F5F7`. Page view = Fit to page, 16:9.

## 6. Page 1 - Sales

**Six cards**: [Gross Revenue], [Net Revenue], [Orders], [Avg Order Value],
[Units Sold], [UK Revenue Share].

Format the currency cards as £ English (United Kingdom), 0 decimals.

**Line chart - monthly net revenue.** Axis = `dim_date[MonthName]` (sorted by
SortOrder); Values = [Net Revenue]. Colour `#5B8CFF`, width 3, area on.
Turn on markers and add a data label only on the max point (Format > Data
labels > Custom > Series = max).

**Bar chart - revenue by country.** Axis = `dim_country[Country]`; Values =
[Net Revenue]. Filter to Top N = 8 by value. Sort descending. Colour the UK
`#26314F` with the rest `#C3CAD3` - either conditional formatting on
`dim_country[IsUK]`, or a plain grey and a separate highlight measure.

**Bar chart - top products.** Axis = `dim_product[Description]`; Values =
[Product Revenue]. Top N = 10. Colour `#5B8CFF`.

**Bar chart - revenue by segment.** Axis = `dim_customer[Segment]`; Values =
[Net Revenue]. Exclude the Guest row with a page-level filter. Colours:
Champions `#26314F`, Loyal `#5B8CFF`, Potential `#12B981`, At Risk `#F0A93B`,
Lost `#FF6B8B`.

**Slicers**: `dim_date[Year]`, `dim_country[Country]`, `dim_customer[Segment]`.
Slicer style = Tile.

## 7. Page 2 - Customers

**Six cards**: [Customers], [Top 10% Revenue Share], [Repeat Rate],
[Avg Customer Value], Champions count =
`CALCULATE([Customers], dim_customer[Segment] = "Champions")`,
[Customers at Risk] with [Revenue at Risk] as the subtitle text.

**Line chart - Pareto.** Power BI cannot plot "customer percentile" without a
column, so add two calculated columns on `dim_customer`:

```
Revenue Rank = RANKX ( FILTER ( ALL ( dim_customer ), dim_customer[CustomerKey] <> -1 ), dim_customer[Monetary], , DESC, DENSE )
Customer % = DIVIDE ( dim_customer[Revenue Rank], 5852 )
```

and one measure:

```
Cumulative Revenue % =
VAR c = MAX ( dim_customer[Customer %] )
RETURN
DIVIDE (
    CALCULATE ( SUM ( dim_customer[Monetary] ), FILTER ( ALL ( dim_customer ), dim_customer[Customer %] <= c ) ),
    CALCULATE ( SUM ( dim_customer[Monetary] ), ALL ( dim_customer ) )
)
```

Line chart: Axis = `dim_customer[Customer %]`; Values = [Cumulative Revenue %].
Add a constant line at x = 0.10 (Analytics pane > Constant line) and label it
"top 10% of customers".

**Bar chart - segment size vs value.** Axis = `dim_customer[Segment]`; Values =
[Customers]. Add [Segment Revenue Share] as a tooltip, or put both numbers in a
card per segment.

**Column chart - order frequency.** Axis = `dim_customer[Frequency]` (filter to
1-10); Values = [Customers]. Highlight the 2-orders bar.

**Table - win-back list.** Filter `dim_customer[Segment] = "At Risk"`, columns
CustomerID, Recency, Frequency, Monetary; sort Monetary descending; Top N = 8.
Data bars on Monetary in `#FF6B8B`.

## 8. Notes worth keeping on the page

- Returns are already in the fact table as their own column, so net revenue is a
  plain subtraction, not a filter. That is why the return-rate card never
  disagrees with the total.
- The last month in the data (Dec 2011) is a partial month - the drop at the end
  of the monthly chart is the dataset ending, not a collapse in sales. Say so in
  a footnote, exactly as the rendered page does.
- Guest invoices carry £2.57M of net revenue and no customer, so any per-customer
  average must exclude them.

## 9. Extra mile

- Publish to the Power BI Service (free tier, work or school account) and embed
  the report in the project README with File > Embed report.
- Add a What-if parameter for the "top % of customers" so the Pareto chart
  responds to a slider: Modelling > New parameter > Numeric range 5-50.
