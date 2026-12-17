/* ============================================================================
   SupplyChain IQ - Power BI DAX measure library
   Project: github.com/jpoojaj/supplychain-iq-dashboard
   Model:   star schema, 5 tables (see 04-build-sheet.md)

   HOW TO USE
   Model view > select the table named in the heading > New measure > paste the
   expression after the "=" sign > set the format string noted above it.
   dim_date[Date] must be marked as the date table (Table view > dim_date >
   Date > Mark as date table).
   ============================================================================ */


/* ----------------------------------------------------------------------------
   1. VOLUME AND MONEY - table: fact_order_lines (180,519 rows)
   ---------------------------------------------------------------------------- */

-- Format: Currency, 2 decimals
Total Sales = SUM ( fact_order_lines[Sales] )

-- Format: Currency, 2 decimals
Total Profit = SUM ( fact_order_lines[Profit] )

-- Format: Percentage, 2 decimals
Profit Margin = DIVIDE ( [Total Profit], [Total Sales] )

-- Format: Whole number
Order Lines = COUNTROWS ( fact_order_lines )

-- Format: Whole number
Unique Orders = DISTINCTCOUNT ( fact_order_lines[OrderId] )

-- Format: Currency, 2 decimals. Sales per order, not per line.
Avg Order Value = DIVIDE ( [Total Sales], [Unique Orders] )

-- Format: Whole number
Units = SUM ( fact_order_lines[Quantity] )

-- Format: Percentage, 1 decimal
Avg Discount = AVERAGE ( fact_order_lines[DiscountRate] )


/* ----------------------------------------------------------------------------
   2. DELIVERY PERFORMANCE
   ---------------------------------------------------------------------------- */

-- Format: Whole number
Late Lines = CALCULATE ( [Order Lines], fact_order_lines[LateFlag] = 1 )

-- Format: Percentage, 2 decimals
Late Delivery % = DIVIDE ( [Late Lines], [Order Lines] )

-- Format: Whole number
Canceled Lines = CALCULATE ( [Order Lines], fact_order_lines[DeliveryStatus] = "Shipping canceled" )

-- Format: Percentage, 2 decimals
Canceled % = DIVIDE ( [Canceled Lines], [Order Lines] )

-- Format: Percentage, 2 decimals
On Time % = 1 - [Late Delivery %] - [Canceled %]

-- Format: Fixed decimal, 2 places. Negative means early.
Avg Delay Days = AVERAGE ( fact_order_lines[DelayDays] )

-- Format: Fixed decimal, 2 places
Avg Days Promised = AVERAGE ( fact_order_lines[DaysScheduled] )

-- Format: Fixed decimal, 2 places
Avg Days Actual = AVERAGE ( fact_order_lines[DaysReal] )

-- Format: Fixed decimal, 2 places. The promise-versus-reality gap: positive
-- means the service actually takes longer than it advertises.
Promise Gap Days = [Avg Days Actual] - [Avg Days Promised]

-- Format: Percentage, 2 decimals. Late rate against the whole dataset, so a
-- filter on one mode shows how much worse it is than normal.
Late % vs Overall = [Late Delivery %] - CALCULATE ( [Late Delivery %], ALLSELECTED ( fact_order_lines ) )

-- Format: Whole number. Rank of the mode or market in view by lateness.
Late Rank =
IF (
    HASONEVALUE ( dim_shipping_mode[Shipping Mode] ),
    RANKX ( ALL ( dim_shipping_mode[Shipping Mode] ), [Late Delivery %], , DESC, DENSE )
)


/* ----------------------------------------------------------------------------
   3. RISK - RiskProb comes from the project's gradient-boosting model
   ---------------------------------------------------------------------------- */

-- Format: Percentage, 0 decimals. Threshold is 0.75, matching the workbook.
High-Risk Lines = CALCULATE ( [Order Lines], fact_order_lines[RiskProb] >= 0.75 )

-- Format: Percentage, 1 decimal
High-Risk Share = DIVIDE ( [High-Risk Lines], [Order Lines] )

-- Format: Currency, 2 decimals. Sales weighted by risk - the exposure number.
At-Risk Sales = SUMX ( fact_order_lines, fact_order_lines[Sales] * fact_order_lines[RiskProb] )

-- Format: Currency, 2 decimals. Only the lines the model is confident about.
High-Risk Sales = CALCULATE ( [Total Sales], fact_order_lines[RiskProb] >= 0.75 )

-- Format: Fixed decimal, 3 places
Avg Risk = AVERAGE ( fact_order_lines[RiskProb] )

-- Format: Whole number
Suspected Fraud Lines = CALCULATE ( [Order Lines], fact_order_lines[OrderStatus] = "SUSPECTED_FRAUD" )


/* ----------------------------------------------------------------------------
   4. PROFIT QUALITY
   ---------------------------------------------------------------------------- */

-- Format: Whole number
Loss-Making Lines = CALCULATE ( [Order Lines], fact_order_lines[Profit] < 0 )

-- Format: Percentage, 1 decimal
Loss-Making % = DIVIDE ( [Loss-Making Lines], [Order Lines] )

-- Format: Currency, 2 decimals
Loss Value = CALCULATE ( SUM ( fact_order_lines[Profit] ), fact_order_lines[Profit] < 0 )

-- Format: Currency, 2 decimals
Profit per Line = DIVIDE ( [Total Profit], [Order Lines] )

-- Format: Currency, 2 decimals
Profit per Unit = DIVIDE ( [Total Profit], [Units] )

-- Format: Currency, 2 decimals. Margin on late lines only - proves whether
-- lateness is where the money leaks.
Late Line Margin = CALCULATE ( [Profit Margin], fact_order_lines[LateFlag] = 1 )

-- Format: Currency, 2 decimals
On Time Line Margin = CALCULATE ( [Profit Margin], fact_order_lines[LateFlag] = 0 )


/* ----------------------------------------------------------------------------
   5. TIME INTELLIGENCE - dim_date[Date]
   ---------------------------------------------------------------------------- */

-- Format: Currency, 2 decimals
Sales PM = CALCULATE ( [Total Sales], DATEADD ( dim_date[Date], -1, MONTH ) )

-- Format: Percentage, 1 decimal
Sales MoM % = DIVIDE ( [Total Sales] - [Sales PM], [Sales PM] )

-- Format: Currency, 2 decimals
Sales PY = CALCULATE ( [Total Sales], SAMEPERIODLASTYEAR ( dim_date[Date] ) )

-- Format: Percentage, 1 decimal
Sales YoY % = DIVIDE ( [Total Sales] - [Sales PY], [Sales PY] )

-- Format: Currency, 2 decimals
Sales YTD = TOTALYTD ( [Total Sales], dim_date[Date] )

-- Format: Currency, 2 decimals
Sales 3M =
CALCULATE (
    [Total Sales],
    DATESINPERIOD ( dim_date[Date], MAX ( dim_date[Date] ), -3, MONTH )
)

-- Format: Percentage, 2 decimals
Late % 3M =
CALCULATE (
    [Late Delivery %],
    DATESINPERIOD ( dim_date[Date], MAX ( dim_date[Date] ), -3, MONTH )
)


/* ----------------------------------------------------------------------------
   6. RANKING AND TOP N
   ---------------------------------------------------------------------------- */

-- Format: Whole number
Market Rank by Sales =
IF (
    HASONEVALUE ( dim_region[Market] ),
    RANKX ( ALL ( dim_region[Market] ), [Total Sales], , DESC, DENSE )
)

-- Format: Whole number
Category Rank by Profit =
IF (
    HASONEVALUE ( dim_product[Category] ),
    RANKX ( ALL ( dim_product[Category] ), [Total Profit], , DESC, DENSE )
)

-- Format: Text. Best market by margin, for a KPI card.
Best Market =
VAR t = TOPN ( 1, VALUES ( dim_region[Market] ), [Profit Margin], DESC )
RETURN
    CONCATENATEX ( t, dim_region[Market], ", " )

-- Format: Whole number. Rows in the top N of the visual's own filter context.
Top N Flag =
IF (
    RANKX ( ALLSELECTED ( dim_product[Product] ), [Total Sales], , DESC, DENSE )
        <= [Top N Parameter Value],
    1,
    0
)


/* ----------------------------------------------------------------------------
   7. CALCULATED COLUMNS (Table view, not measures)
   ---------------------------------------------------------------------------- */

/* fact_order_lines - discount band, drives the "discounts eat the margin" chart
   Discount Band =
   VAR p = fact_order_lines[DiscountRate] * 100
   RETURN
       SWITCH ( TRUE (), p >= 20, "20%+", p >= 15, "15-20%",
                p >= 10, "10-15%", p >= 5, "5-10%", "0-5%" )
*/

/* fact_order_lines - risk tier label
   Risk Tier =
   SWITCH ( TRUE (), fact_order_lines[RiskProb] >= 0.75, "High",
            fact_order_lines[RiskProb] >= 0.5, "Medium", "Low" )
*/

/* fact_order_lines - sorting helper for the discount band
   Discount Band Order =
   SWITCH ( fact_order_lines[Discount Band], "0-5%", 1, "5-10%", 2,
            "10-15%", 3, "15-20%", 4, 5 )
*/

/* dim_date - financial year starting April
   FY =
   IF ( dim_date[MonthNum] >= 4, dim_date[Year] & "/" & RIGHT ( dim_date[Year] + 1, 2 ),
        ( dim_date[Year] - 1 ) & "/" & RIGHT ( dim_date[Year], 2 ) )
*/


/* ----------------------------------------------------------------------------
   8. FORMATTING HELPERS
   ---------------------------------------------------------------------------- */

-- Format: Text. Conditional font colour for the late-delivery card.
Late Colour =
SWITCH ( TRUE (), [Late Delivery %] >= 0.75, "#EF4444",
         [Late Delivery %] >= 0.5, "#F97316", "#14B8A6" )

-- Format: Text
Operations Subtitle =
"Sales " & FORMAT ( [Total Sales], "$#,##0" ) & "  ·  margin "
    & FORMAT ( [Profit Margin], "0.0%" ) & "  ·  late "
    & FORMAT ( [Late Delivery %], "0.0%" )

-- Format: Text
Risk Subtitle =
FORMAT ( [High-Risk Lines], "#,0" ) & " high-risk lines  ·  exposure "
    & FORMAT ( [At-Risk Sales], "$#,##0" )


/* ----------------------------------------------------------------------------
   9. PARAMETER - top N for the "chase these first" table
   Modelling > New parameter > Numeric range: 5 to 25, increment 5, default 10.
   Power BI creates a table called Parameter; rename the measure to
   [Top N Parameter Value] so the Top N Flag measure above resolves.
   ---------------------------------------------------------------------------- */
