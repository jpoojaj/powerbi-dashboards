/* ============================================================================
   Online Retail II - Power BI DAX measure library
   Project: github.com/jpoojaj/online-retail-sales-analytics
   Model:   star schema, 6 tables (see 04-build-sheet.md)

   HOW TO USE
   Model view > select the table named in the heading > New measure > paste the
   expression after the "=" sign > set the format string noted above it.
   Currency is GBP: set Format > Currency > £ English (United Kingdom).
   ============================================================================ */


/* ----------------------------------------------------------------------------
   1. SALES - table: fact_sales_by_invoice (one row per invoice)
   ---------------------------------------------------------------------------- */

-- Format: Currency, 2 decimals
Gross Revenue = SUM ( fact_sales_by_invoice[Sales] )

-- Format: Currency, 2 decimals
Returns = SUM ( fact_sales_by_invoice[Returns] )

-- Format: Currency, 2 decimals. Sales minus returns - the number to report.
Net Revenue = SUM ( fact_sales_by_invoice[NetSales] )

-- Format: Whole number. Invoices with a sale and no return.
Orders = DISTINCTCOUNT ( fact_sales_by_invoice[Invoice] )

-- Format: Whole number
Units Sold = SUM ( fact_sales_by_invoice[Units] )

-- Format: Currency, 2 decimals
Avg Order Value = DIVIDE ( [Gross Revenue], [Orders] )

-- Format: Percentage, 2 decimals
Return Rate = DIVIDE ( [Returns], [Gross Revenue] )

-- Format: Currency, 2 decimals
Avg Return Value = DIVIDE ( [Returns], CALCULATE ( DISTINCTCOUNT ( fact_sales_by_invoice[Invoice] ), fact_sales_by_invoice[Returns] > 0 ) )


/* ----------------------------------------------------------------------------
   2. TIME - dim_date[MonthStart] is a real date column, one row per month.
   In Power BI: Table view > dim_date > click MonthStart > Mark as date table.
   ---------------------------------------------------------------------------- */

-- Format: Currency, 2 decimals
Net Revenue PM =
CALCULATE ( [Net Revenue], DATEADD ( dim_date[MonthStart], -1, MONTH ) )

-- Format: Percentage, 1 decimal
Net Revenue MoM % =
VAR Prev = [Net Revenue PM]
RETURN
    DIVIDE ( [Net Revenue] - Prev, Prev )

-- Format: Currency, 2 decimals
Net Revenue YTD = TOTALYTD ( [Net Revenue], dim_date[MonthStart] )

-- Format: Currency, 2 decimals. Trailing three months, for smoothing the
-- autumn peak.
Net Revenue 3M =
CALCULATE (
    [Net Revenue],
    DATESINPERIOD ( dim_date[MonthStart], MAX ( dim_date[MonthStart] ), -3, MONTH )
)

-- Format: Percentage, 1 decimal. How much a month beats the average month.
Seasonal Index =
VAR MonthAvg = CALCULATE ( [Net Revenue], ALLSELECTED ( dim_date ) ) / COUNTROWS ( ALLSELECTED ( dim_date ) )
RETURN
    DIVIDE ( [Net Revenue], MonthAvg )

-- Format: Currency, 2 decimals. Revenue in the strongest month, used for the
-- "peak season" card.
Peak Month Revenue = MAXX ( VALUES ( dim_date[MonthName] ), [Net Revenue] )


/* ----------------------------------------------------------------------------
   3. CUSTOMERS - table: dim_customer. CustomerKey -1 is the guest row, so
   every customer measure excludes it.
   ---------------------------------------------------------------------------- */

-- Format: Whole number
Customers =
CALCULATE (
    DISTINCTCOUNT ( dim_customer[CustomerKey] ),
    dim_customer[CustomerKey] <> -1
)

-- Format: Whole number
Guest Invoices =
CALCULATE ( [Orders], dim_customer[CustomerKey] = -1 )

-- Format: Currency, 2 decimals. Lifetime value averaged over identified
-- customers.
Avg Customer Value =
DIVIDE (
    CALCULATE ( SUM ( dim_customer[Monetary] ), dim_customer[CustomerKey] <> -1 ),
    [Customers]
)

-- Format: Percentage, 1 decimal
Repeat Rate =
DIVIDE (
    CALCULATE ( [Customers], dim_customer[Frequency] > 1 ),
    [Customers]
)

-- Format: Percentage, 1 decimal. Share of net revenue held by the richest 10%
-- of customers - the concentration headline.
Top 10% Revenue Share =
VAR Scoped =
    FILTER ( ALLSELECTED ( dim_customer ), dim_customer[CustomerKey] <> -1 )
VAR n = COUNTROWS ( Scoped )
VAR topn = ROUNDUP ( n * 0.1, 0 )
VAR WithRev =
    ADDCOLUMNS ( Scoped, "@rev", CALCULATE ( [Net Revenue] ) )
VAR CutOff = MINX ( TOPN ( topn, WithRev, [@rev], DESC ), [@rev] )
VAR TopRev = SUMX ( FILTER ( WithRev, [@rev] >= CutOff ), [@rev] )
VAR AllRev = SUMX ( WithRev, [@rev] )
RETURN
    DIVIDE ( TopRev, AllRev )

-- Format: Percentage, 1 decimal. Share of a segment's revenue out of the total,
-- for the "segment size vs value" chart.
Segment Revenue Share =
DIVIDE ( [Net Revenue], CALCULATE ( [Net Revenue], ALLSELECTED ( dim_customer[Segment] ) ) )

-- Format: Currency, 2 decimals
Revenue at Risk =
CALCULATE ( [Net Revenue], dim_customer[Segment] IN { "At Risk", "Lost" } )

-- Format: Whole number
Customers at Risk =
CALCULATE ( [Customers], dim_customer[Segment] IN { "At Risk", "Lost" } )

-- Format: Currency, 2 decimals. Mean lifetime value inside a segment, useful
-- for comparing Champions with Loyal.
Avg Value per Segment Customer =
DIVIDE (
    CALCULATE ( SUM ( dim_customer[Monetary] ), dim_customer[CustomerKey] <> -1 ),
    [Customers]
)


/* ----------------------------------------------------------------------------
   4. COUNTRIES - table: dim_country
   ---------------------------------------------------------------------------- */

-- Format: Percentage, 1 decimal
UK Revenue Share =
CALCULATE ( DIVIDE ( [Net Revenue], CALCULATE ( [Net Revenue], ALLSELECTED ( dim_country ) ) ), dim_country[IsUK] = 1 )

-- Format: Whole number
Country Rank by Revenue =
IF (
    HASONEVALUE ( dim_country[Country] ),
    RANKX ( ALL ( dim_country[Country] ), [Net Revenue], , DESC, DENSE )
)

-- Format: Currency, 2 decimals. Revenue outside the UK, where growth has to
-- come from.
Non-UK Revenue =
CALCULATE ( [Net Revenue], dim_country[IsUK] = 0 )


/* ----------------------------------------------------------------------------
   5. PRODUCTS - table: fact_product_month, related to dim_product[StockCode]
   ---------------------------------------------------------------------------- */

-- Format: Currency, 2 decimals
Product Revenue = SUM ( fact_product_month[Revenue] )

-- Format: Whole number
Product Units = SUM ( fact_product_month[Units] )

-- Format: Whole number
Product Rank =
IF (
    HASONEVALUE ( dim_product[StockCode] ),
    RANKX ( ALL ( dim_product[StockCode] ), [Product Revenue], , DESC, DENSE )
)

-- Format: Currency, 2 decimals. Revenue of the single best product, for the
-- KPI card.
Top Product Revenue = MAXX ( VALUES ( dim_product[Description] ), [Product Revenue] )

-- Format: Text
Top Product Name =
VAR t = TOPN ( 1, VALUES ( dim_product[Description] ), [Product Revenue], DESC )
RETURN
    CONCATENATEX ( t, dim_product[Description], ", " )


/* ----------------------------------------------------------------------------
   6. CALCULATED COLUMNS
   ---------------------------------------------------------------------------- */

/* dim_customer - keeps the segment order stable in charts and slicers
   Segment Order =
   SWITCH ( dim_customer[Segment],
       "Champions", 1, "Loyal", 2, "Potential", 3, "At Risk", 4, "Lost", 5, 6 )
*/

/* fact_sales_by_invoice - a readable month label for tables
   Month Label = RELATED ( dim_date[MonthName] )
*/

/* dim_date - financial year, April to March, if she wants it for a UK client
   Financial Year =
   IF ( dim_date[MonthNum] >= 4, dim_date[Year] & "/" & RIGHT ( dim_date[Year] + 1, 2 ),
        ( dim_date[Year] - 1 ) & "/" & RIGHT ( dim_date[Year], 2 ) )
*/


/* ----------------------------------------------------------------------------
   7. FORMATTING HELPERS
   ---------------------------------------------------------------------------- */

-- Format: Text. Conditional font colour on the return-rate card.
Return Rate Colour =
SWITCH ( TRUE (), [Return Rate] > 0.05, "#FF6B8B",
         [Return Rate] > 0.03, "#F0A93B", "#12B981" )

-- Format: Text
Sales Subtitle =
"Net revenue " & FORMAT ( [Net Revenue], "£#,##0" ) & "  ·  "
    & FORMAT ( [Orders], "#,0" ) & " orders  ·  AOV "
    & FORMAT ( [Avg Order Value], "£#,##0" )

-- Format: Text
Customer Subtitle =
FORMAT ( [Customers], "#,0" ) & " customers  ·  top 10% hold "
    & FORMAT ( [Top 10% Revenue Share], "0.0%" ) & " of revenue"
