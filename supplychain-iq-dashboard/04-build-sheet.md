# Build sheet - SupplyChain IQ in Power BI Desktop

Time: about 45 minutes. Needs the free Power BI Desktop (Windows only).
A .pbix cannot be produced outside Windows, so this pack ships the clean data,
the DAX and rendered pictures of both pages instead.

Keep `03-dashboard/SupplyChain_PowerBI_Operations.png` and
`SupplyChain_PowerBI_Risk.png` open while you build.

---

## 1. Load the files

Home > **Get data** > **Text/CSV** > `01-data/` > **Load**:

| File | Table | Rows |
|---|---|---|
| `fact_order_lines.csv` | fact_order_lines | 180,519 |
| `dim_date.csv` | dim_date | 1,127 |
| `dim_product.csv` | dim_product | 118 |
| `dim_region.csv` | dim_region | 23 |
| `dim_shipping_mode.csv` | dim_shipping_mode | 4 |

## 2. Data types

- `fact_order_lines`: DateKey = Text; Sales, Profit, DiscountRate, RiskProb =
  Fixed decimal; OrderId, ProductKey, RegionKey, ShipModeKey, LateFlag,
  DaysReal, DaysScheduled, DelayDays, Quantity, NewOrderFlag = Whole number.
- `dim_date`: Date = Date; Year, MonthNum, DayOfWeek, IsWeekend = Whole number.
- `dim_shipping_mode`: Shipping Mode = Text, ShipModeKey, SpeedRank,
  ScheduledDays = Whole number.

## 3. Relationships

All many-to-one, single direction:

| From | To |
|---|---|
| fact_order_lines[DateKey] | dim_date[DateKey] |
| fact_order_lines[ProductKey] | dim_product[ProductKey] |
| fact_order_lines[RegionKey] | dim_region[RegionKey] |
| fact_order_lines[ShipModeKey] | dim_shipping_mode[ShipModeKey] |

Then Table view > `dim_date` > select `Date` > **Mark as date table**.
Sort `dim_date[MonthName]` by `Date`, and `dim_product[Category]` by itself so
it lists alphabetically.

Hide the four key columns in `fact_order_lines` from Report view (right-click >
Hide in report view) so the field list stays readable.

## 4. Measures

Model view > right-click the table in the DAX section heading > **New measure** >
paste from `02-dax/DAX_SupplyChain.md`. Sections 1-3 are enough for page 1.

## 5. Theme and canvas

View > Themes > **Browse for themes** > `05-theme/SupplyChain_Teal.json`.
Canvas background `#F4F5F7`, page view Fit to page, 16:9.

## 6. Page 1 - Operations

**Six cards**: [Total Sales], [Total Profit] (subtitle = [Profit Margin]),
[Unique Orders], [Late Delivery %], [Avg Delay Days], [Canceled %].

Colour the late card with conditional formatting on [Late Colour].

**Line chart - monthly sales.** Axis = `dim_date[MonthStart]`; Values =
[Total Sales]. Colour `#14B8A6`, width 3, area on. Footnote the last month:
Jan 2018 is partial.

**Bar chart - late delivery by shipping mode.** Axis =
`dim_shipping_mode[Shipping Mode]`; Values = [Late Delivery %]. Sort descending.
Colour: `#EF4444` for First Class, `#C3CAD3` for the rest.

**Bar chart - sales by market.** Axis = `dim_region[Market]`; Values =
[Total Sales]. Colour `#3B82F6`.

**Bar chart - delivery status mix.** Axis = `fact_order_lines[DeliveryStatus]`;
Values = [Order Lines]. Use **% of grand total** (right-click the value >
Show value as > Percent of grand total). Colours: Late `#EF4444`, Advance
`#14B8A6`, On time `#3B82F6`, Canceled `#C3CAD3`.

**Slicers**: `dim_date[Year]`, `dim_region[Market]`,
`dim_shipping_mode[Shipping Mode]`.

## 7. Page 2 - Risk, profit and where to act

**Six cards**: [High-Risk Lines], [At-Risk Sales], [Loss-Making %],
[Suspected Fraud Lines], [Avg Discount], and a card using [Late Delivery %]
filtered to First Class.

**Column chart - discounts eat the margin.** Add the calculated column
`Discount Band` (section 7 of the DAX file), then Axis = `Discount Band`
(sorted by `Discount Band Order`), Values = [Profit Margin]. Colour positive
bars `#14B8A6`, negative `#EF4444` (conditional formatting on a
`IF ( [Profit Margin] >= 0, ... )` measure).

**Clustered bar chart - promised vs actual days.** Axis =
`dim_shipping_mode[Shipping Mode]`; Values = [Avg Days Promised] and
[Avg Days Actual]. Colours `#C3CAD3` and `#F97316`.

**Column chart - model risk tiers.** Axis = `Risk Tier` (calculated column);
Values = [Order Lines]. Colours `#14B8A6`, `#F97316`, `#EF4444`. Add
[Total Sales] as a tooltip.

**Table - high-risk lines worth chasing.** Source `fact_order_lines`, filtered
`RiskProb >= 0.75`, columns OrderId, Category, Sales, RiskProb, Profit. Sort
Sales descending, Top N = 8, data bars on Sales in `#EF4444` at 20%.

**Slicers**: `Risk Tier`, `dim_shipping_mode[Shipping Mode]`, `Discount Band`.

## 8. What the numbers on the pages actually say

Worth knowing before a recruiter asks, because these are the findings the report
is built around:

- Lateness is a **shipping-mode** problem, not a geography problem. First Class
  is late 95% of the time, Standard Class 38%, and the rate barely moves across
  the five markets (54.4% to 55.2%). The gap is the promise: First Class is sold
  as 1 day and takes 2.
- Margin falls steadily as the discount rises: 11.8% at 0-5% discount down to
  9.0% at 20%+. Discounting is buying revenue, not profit.
- 18.7% of order lines lose money, and the exposure figure ($20.2M of sales
  weighted by model risk) is the one to quote when someone asks why this matters.

## 9. Extra mile

- Publish to the Power BI Service (free tier) and embed in the project README.
- Add a What-if parameter for the risk threshold so the high-risk table responds
  to a slider: Modelling > New parameter > Numeric range 0.5 to 1.0, increment
  0.05, default 0.75, then use it in the filter instead of the hard 0.75.
