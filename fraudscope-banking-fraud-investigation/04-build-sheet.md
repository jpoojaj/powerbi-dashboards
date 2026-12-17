# Build sheet - FraudScope in Power BI Desktop

Time: about 35 minutes. Everything here can be done in the free Power BI Desktop
(Windows only - Microsoft Store, or the download from powerbi.microsoft.com).
A .pbix cannot be built on a Mac or in the browser, which is why this pack ships
the data, the DAX and a rendered picture of each page instead.

Read this with `03-dashboard/FraudScope_PowerBI_Overview.png` and
`FraudScope_PowerBI_Investigation.png` open beside you - they show exactly what
the two pages should look like when you are done.

---

## 1. Load the six CSV files (5 minutes)

Home > **Get data** > **Text/CSV** > pick each file from `01-data/` > **Load**.
Repeat for:

| File | Becomes the table |
|---|---|
| `fact_transactions_by_type_day_hour.csv` | fact_transactions_by_type_day_hour |
| `dim_type.csv` | dim_type |
| `dim_hour.csv` | dim_hour |
| `dim_day.csv` | dim_day |
| `fact_alert_sample.csv` | fact_alert_sample |
| `dim_risk_tier.csv` | dim_risk_tier |
| `fact_amount_bands.csv` | fact_amount_bands |

Do not click "Transform Data" - the files are already clean. Rename each table in
the **Data** pane to the name in the right-hand column if Power BI adds a suffix.

## 2. Set the data types

Data view (left rail, the table icon) > select the column > **Column tools** >
**Data type**:

- `fact_transactions_by_type_day_hour`: Txns, FraudTxns, FlaggedTxns = Whole
  number; Amount, FraudAmount = Fixed decimal number; Day, Hour = Whole number.
- `fact_alert_sample`: Amount, BalanceOrigBefore, BalanceOrigAfter,
  BalanceDestBefore, BalanceDestAfter = Fixed decimal; MLScore, RuleScore =
  Decimal number; Hour, Day, Step = Whole number; IsFraudActual,
  IsFlaggedByBank, Drained, DestZero, IsNight = Whole number.
- `dim_day`: SimDate = Date.

## 3. Build the relationships (Model view)

Drag from the fact column onto the dimension column. Every one is
**many-to-one, single direction**:

| From | To |
|---|---|
| fact_transactions_by_type_day_hour[Type] | dim_type[Type] |
| fact_transactions_by_type_day_hour[Hour] | dim_hour[Hour] |
| fact_transactions_by_type_day_hour[Day] | dim_day[Day] |
| fact_alert_sample[Type] | dim_type[Type] |
| fact_alert_sample[Hour] | dim_hour[Hour] |
| fact_alert_sample[Day] | dim_day[Day] |
| fact_alert_sample[RiskTier] | dim_risk_tier[RiskTier] |

`fact_amount_bands` stays unconnected on purpose: it is a pre-aggregated summary
of the same population and is used on its own visual only.

Then: select `dim_day` > **Table tools** > **Mark as date table** > SimDate.
Right-click `dim_risk_tier[TierOrder]` and `dim_hour[SortOrder]` > **Sort by
column** so the tiers and hours sort properly.

## 4. Add the measures

Open `02-dax/DAX_FraudScope.md`. For each measure: Model view > right-click the
table named in the section heading > **New measure** > paste the expression
after the `=` sign > set the format string from the comment above it.

Start with section 1 and 2 (nine measures). Sections 3-9 can wait until the
visual that needs them.

## 5. Apply the theme

View > **Themes** > **Browse for themes** > `05-theme/FraudScope_Teal.json`.
That sets the teal/red palette and the rounded white cards in one step.

Page background: click empty canvas > Format page > **Canvas background** >
`#F4F5F7`, transparency 0.

## 6. Page 1 - Overview

Page size: View > Page view > **Fit to page**; Format page > Canvas settings >
16:9.

**Six cards across the top**, in this order, each a Card visual (or New card):

| Card label | Field |
|---|---|
| TRANSACTIONS | [Txns] |
| CONFIRMED FRAUD | [Fraud Txns] |
| FRAUD VALUE | [Fraud Amount] |
| AVG FRAUD TICKET | [Avg Fraud Ticket] |
| PEAK HOUR | [Peak Fraud Hour] |
| NIGHT MULTIPLE | [Night Multiple] |

Card formatting: label 9 pt grey `#6B7280` upper case, value 24 pt bold
`#1B1F24`, background white, border `#E1E3E8` 1 px, rounded 8.

**Line chart - fraud rate by hour.** Axis = `dim_hour[Hour]`; Values =
[Fraud Rate]. Format: line colour `#0F7B8A`, width 3, area shading on, markers
on, data labels off. Title "Fraud rate by hour of day".

**Clustered bar chart - fraud rate by type.** Axis = `dim_type[Type]`; Values =
[Fraud Rate]. Sort descending by value. Add [Fraud Rate Colour] on **Columns >
fx > Format style = Field value** so TRANSFER and CASH_OUT turn red and the
others stay grey.

**Bar chart - fraud value by amount band.** Axis = `fact_amount_bands[Band]`;
Values = SUM(fact_amount_bands[FraudAmount]). Sort descending. Colour `#E67E22`.

**Area chart - fraud value by day.** Axis = `dim_day[Day]`; Values =
[Fraud Amount]. Colour `#E67E22`, transparency 20%.

**Three slicers down the left**: `dim_type[Type]`, `dim_hour[HourBand]`,
`dim_day[Week]`. Format > Slicer settings > Style = Tile, selected tile fill
`#0F7B8A`.

Footer: Insert > Text box with the source line from the PNG.

## 7. Page 2 - Alert queue

Right-click the page tab > **Duplicate page**, delete the visuals you do not
need, then build:

**Six cards**: [Queue Rows], [Value in Critical Tier] (label CRITICAL TIER),
[Queue Precision], [High-Risk Share] style count using
`CALCULATE([Queue Rows], dim_risk_tier[RiskTier] IN {"Critical","High"})`,
[Value at Risk], [Rule Flagged Txns].

**Line chart - the "investigate first" curve.** Power BI needs a bucket to plot
26,213 rows, so add two calculated columns to `fact_alert_sample`:

```
Score Rank = RANKX ( ALL ( fact_alert_sample ), fact_alert_sample[MLScore], , DESC, DENSE )
Queue Bucket = ROUNDUP ( DIVIDE ( fact_alert_sample[Score Rank], 262 ), 0 )
```

then these two measures:

```
Cumulative Fraud % =
VAR b = MAX ( fact_alert_sample[Queue Bucket] )
RETURN
DIVIDE (
    CALCULATE ( [Confirmed Fraud in Queue],
        FILTER ( ALL ( fact_alert_sample[Queue Bucket] ), fact_alert_sample[Queue Bucket] <= b ) ),
    CALCULATE ( [Confirmed Fraud in Queue], ALL ( fact_alert_sample ) )
)

Queue % = DIVIDE ( MAX ( fact_alert_sample[Queue Bucket] ), 100 )
```

Line chart: Axis = `fact_alert_sample[Queue Bucket]`; Values = [Cumulative
Fraud %]. Colour `#1F3864`, width 3.

**Bar chart - fraud signal strength.** Two measures on one bar chart is easiest
as a **clustered bar**: Axis = a small manual table (Enter data: Drained
account / Night window / Large ticket / Zero-balance destination), Values =
the precision and recall measures below. Or skip the manual table and use the
`Patterns` sheet from the Excel workbook as the source.

```
Drained Precision =
DIVIDE (
    CALCULATE ( [Queue Rows], fact_alert_sample[Drained] = 1, fact_alert_sample[IsFraudActual] = 1 ),
    CALCULATE ( [Queue Rows], fact_alert_sample[Drained] = 1 ) )
Drained Recall =
DIVIDE (
    CALCULATE ( [Queue Rows], fact_alert_sample[Drained] = 1, fact_alert_sample[IsFraudActual] = 1 ),
    [Confirmed Fraud in Queue] )
```

Repeat for `IsNight`, `Amount >= 1000000`, `DestZero`.

**Table - investigate first.** Columns: TxnID, Type, Amount, MLScore, RiskTier,
IsFraudActual. Sort by MLScore descending, Top N = 8. Data bars on MLScore
(Format > Cell elements > Data bars, colour `#C0392B` at 20% transparency).

**Bar chart - risk tier performance.** Axis = `dim_risk_tier[RiskTier]`;
Values = [Queue Precision]. Sort by TierOrder.

## 8. The one modelling trap to avoid

Page 1 measures the whole population (6.36M transactions). Page 2 measures a
**case-control sample**: all 8,213 frauds plus 18,000 random legitimate
transactions, so its fraud rate is 31%, not 0.129%. Keep the two facts on
separate pages and never put a page-1 rate card next to a page-2 table without
saying which population it is. The rendered page 2 says so in the footer.

## 9. If you want the extra mile

- Publish to the Power BI Service (needs a work or school account, free tier is
  fine), then File > Embed report > Website or portal to get an iframe link for
  the project README.
- Add the bank's `isFlaggedFraud` rule as a reference line: it catches 16 of the
  8,213 frauds, which is the whole reason the project exists.
