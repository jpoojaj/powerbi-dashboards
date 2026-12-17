/* ============================================================================
   FraudScope - Power BI DAX measure library
   Project: github.com/jpoojaj/fraudscope-banking-fraud-investigation
   Model:   star schema, 8 tables (see 04-build-sheet.md)

   HOW TO USE
   Model view > select the table named in the heading > New measure > paste the
   expression (everything after the "=" sign) > set the format string noted in
   the comment above it.
   Column names are exactly the ones in 01-data/. Do not rename columns after
   pasting or the measures break.
   ============================================================================ */


/* ----------------------------------------------------------------------------
   1. VOLUME - table: fact_transactions_by_type_day_hour
   ---------------------------------------------------------------------------- */

-- Format: Whole number
Txns = SUM ( fact_transactions_by_type_day_hour[Txns] )

-- Format: Whole number
Fraud Txns = SUM ( fact_transactions_by_type_day_hour[FraudTxns] )

-- Format: Whole number
Rule Flagged Txns = SUM ( fact_transactions_by_type_day_hour[FlaggedTxns] )

-- Format: Fixed decimal, 0 places (values are in simulated currency units)
Total Amount = SUM ( fact_transactions_by_type_day_hour[Amount] )

-- Format: Fixed decimal, 0 places
Fraud Amount = SUM ( fact_transactions_by_type_day_hour[FraudAmount] )


/* ----------------------------------------------------------------------------
   2. RATES - same table
   ---------------------------------------------------------------------------- */

-- Format: Percentage, 2 decimals
Fraud Rate = DIVIDE ( [Fraud Txns], [Txns] )

-- Format: Percentage, 2 decimals. Share of money moved that is fraudulent.
Fraud Value Share = DIVIDE ( [Fraud Amount], [Total Amount] )

-- Format: Fixed decimal, 0 places. Mean value of a fraudulent transaction.
Avg Fraud Ticket = DIVIDE ( [Fraud Amount], [Fraud Txns] )

-- Format: Fixed decimal, 0 places. Mean value of any transaction.
Avg Ticket = DIVIDE ( [Total Amount], [Txns] )

-- Format: Fixed decimal, 0 places. Fraud cases per 10,000 transactions - the
-- number a fraud team actually quotes.
Fraud per 10K Txns = [Fraud Rate] * 10000

-- Format: Percentage, 2 decimals. How much of known fraud the bank's own
-- isFlaggedFraud rule catches.
Rule Catch Rate = DIVIDE ( [Rule Flagged Txns], [Fraud Txns] )


/* ----------------------------------------------------------------------------
   3. NIGHT vs DAY - uses dim_hour[IsNight] (1 = 00:00-07:59)
   ---------------------------------------------------------------------------- */

-- Format: Percentage, 2 decimals
Night Fraud Rate = CALCULATE ( [Fraud Rate], dim_hour[IsNight] = 1 )

-- Format: Percentage, 2 decimals
Day Fraud Rate = CALCULATE ( [Fraud Rate], dim_hour[IsNight] = 0 )

-- Format: Fixed decimal, 1 place. How many times riskier the night window is.
Night Multiple = DIVIDE ( [Night Fraud Rate], [Day Fraud Rate] )

-- Format: Percentage, 2 decimals. Share of all fraud that happens at night.
Night Share of Fraud =
DIVIDE (
    CALCULATE ( [Fraud Txns], dim_hour[IsNight] = 1 ),
    CALCULATE ( [Fraud Txns], ALL ( dim_hour ) )
)


/* ----------------------------------------------------------------------------
   4. PEAK HOUR AND CONCENTRATION - ignore slicers on the hour dimension so the
   headline number does not move when a user filters the chart.
   ---------------------------------------------------------------------------- */

-- Format: Whole number. The hour with the highest fraud rate, e.g. 4.
Peak Fraud Hour =
VAR RateByHour =
    ADDCOLUMNS (
        VALUES ( dim_hour[Hour] ),
        "@rate", CALCULATE ( [Fraud Rate], ALLSELECTED () )
    )
RETURN
    MINX ( TOPN ( 1, RateByHour, [@rate], DESC ), dim_hour[Hour] )

-- Format: Percentage, 2 decimals
Peak Hour Fraud Rate =
MAXX ( VALUES ( dim_hour[Hour] ), [Fraud Rate] )

-- Format: Percentage, 2 decimals. How much of all fraud sits in the single
-- worst hour.
Peak Hour Share =
DIVIDE (
    CALCULATE ( [Fraud Txns], dim_hour[Hour] = [Peak Fraud Hour] ),
    CALCULATE ( [Fraud Txns], ALL ( dim_hour ) )
)


/* ----------------------------------------------------------------------------
   5. TRANSACTION TYPE - dim_type[HasFraud] is 1 for TRANSFER and CASH_OUT
   ---------------------------------------------------------------------------- */

-- Format: Percentage, 2 decimals. Fraud rate on the two types that carry fraud.
Fraud-Capable Types Rate = CALCULATE ( [Fraud Rate], dim_type[HasFraud] = 1 )

-- Format: Percentage, 2 decimals
Clean Types Rate = CALCULATE ( [Fraud Rate], dim_type[HasFraud] = 0 )

-- Format: Whole number
Type Rank by Fraud Rate =
IF (
    HASONEVALUE ( dim_type[Type] ),
    RANKX ( ALL ( dim_type[Type] ), [Fraud Rate], , DESC, DENSE )
)


/* ----------------------------------------------------------------------------
   6. TIME - dim_day[SimDate] is the simulated calendar (2018-01-01 + Day - 1).
   Mark dim_day as the date table on SimDate, or build a real date table if you
   prefer; these measures assume dim_day[SimDate].
   ---------------------------------------------------------------------------- */

-- Format: Fixed decimal, 0 places. Running total of fraud value across the month.
Cumulative Fraud Value =
CALCULATE (
    [Fraud Amount],
    FILTER ( ALLSELECTED ( dim_day[Day] ), dim_day[Day] <= MAX ( dim_day[Day] ) )
)

-- Format: Percentage, 2 decimals
Fraud Rate vs Month Avg =
VAR MonthAvg = CALCULATE ( [Fraud Rate], ALLSELECTED ( dim_day ) )
RETURN
    DIVIDE ( [Fraud Rate] - MonthAvg, MonthAvg )

-- Format: Fixed decimal, 0 places
Fraud Amount Prev Day =
CALCULATE ( [Fraud Amount], DATEADD ( dim_day[SimDate], -1, DAY ) )

-- Format: Percentage, 2 decimals. Day-over-day change in fraud value.
Fraud Value DoD % =
DIVIDE ( [Fraud Amount] - [Fraud Amount Prev Day], [Fraud Amount Prev Day] )


/* ----------------------------------------------------------------------------
   7. ALERT QUEUE - table: fact_alert_sample (case-control sample: all 8,213
   confirmed frauds plus 18,000 legitimate transactions). Never mix these
   measures into page 1: the sample fraud rate is not the population rate.
   ---------------------------------------------------------------------------- */

-- Format: Whole number
Queue Rows = COUNTROWS ( fact_alert_sample )

-- Format: Whole number
Confirmed Fraud in Queue =
CALCULATE ( COUNTROWS ( fact_alert_sample ), fact_alert_sample[IsFraudActual] = 1 )

-- Format: Percentage, 1 decimal. Precision of the queue as currently filtered.
Queue Precision = DIVIDE ( [Confirmed Fraud in Queue], [Queue Rows] )

-- Format: Fixed decimal, 0 places. Expected exposure: amount weighted by the
-- model score. This is the number to prioritise investigation capacity on.
Value at Risk =
SUMX ( fact_alert_sample, fact_alert_sample[Amount] * fact_alert_sample[MLScore] )

-- Format: Fixed decimal, 0 places
Value in Critical Tier =
CALCULATE ( [Value at Risk], dim_risk_tier[RiskTier] = "Critical" )

-- Format: Percentage, 1 decimal
Critical Tier Precision =
CALCULATE ( [Queue Precision], dim_risk_tier[RiskTier] = "Critical" )

-- Format: Percentage, 1 decimal. Share of the queue that the model ranks above
-- the 90th percentile of scores.
Top 10% of Queue =
DIVIDE (
    CALCULATE (
        COUNTROWS ( fact_alert_sample ),
        FILTER (
            ALL ( fact_alert_sample[MLScore] ),
            fact_alert_sample[MLScore] >= PERCENTILE.INC ( ALL ( fact_alert_sample[MLScore] ), 0.9 )
        )
    ),
    CALCULATE ( COUNTROWS ( fact_alert_sample ), ALL ( fact_alert_sample ) )
)

-- Format: Percentage, 1 decimal. Of all fraud in the sample, how much sits in
-- the top 10% of scores. This is the "investigate in score order" pay-off.
Fraud Caught in Top 10% =
VAR Threshold = PERCENTILE.INC ( ALL ( fact_alert_sample[MLScore] ), 0.9 )
VAR FraudInTop =
    CALCULATE (
        [Confirmed Fraud in Queue],
        FILTER ( ALL ( fact_alert_sample[MLScore] ), fact_alert_sample[MLScore] >= Threshold )
    )
VAR FraudTotal = CALCULATE ( [Confirmed Fraud in Queue], ALL ( fact_alert_sample ) )
RETURN
    DIVIDE ( FraudInTop, FraudTotal )


/* ----------------------------------------------------------------------------
   8. CALCULATED COLUMNS (create in the Table view, not as measures)
   ---------------------------------------------------------------------------- */

/* fact_alert_sample - score band used by the distribution chart
   Score Band =
   VAR s = fact_alert_sample[MLScore]
   RETURN
       SWITCH ( TRUE (), s >= 0.99, "0.99-1", s >= 0.9, "0.9-0.99",
                s >= 0.7, "0.7-0.9", s >= 0.5, "0.5-0.7", "under 0.5" )
*/

/* fact_alert_sample - hourly band, so the fact table can slice without the
   hour dimension
   Hour Band =
   SWITCH ( TRUE (),
       fact_alert_sample[Hour] <= 3, "Night (00-03)",
       fact_alert_sample[Hour] <= 7, "Early morning (04-07)",
       fact_alert_sample[Hour] <= 11, "Morning (08-11)",
       fact_alert_sample[Hour] <= 16, "Afternoon (12-16)",
       "Evening (17-23)" )
*/

/* fact_transactions_by_type_day_hour - amount band when you do not want the
   separate fact_amount_bands table
   Amount Band =
   VAR a = fact_transactions_by_type_day_hour[Amount] / fact_transactions_by_type_day_hour[Txns]
   RETURN
       SWITCH ( TRUE (), a >= 5000000, "5M+", a >= 1000000, "1M-5M",
                a >= 200000, "200K-1M", a >= 50000, "50K-200K", "under 50K" )
*/


/* ----------------------------------------------------------------------------
   9. FORMATTING HELPERS - drive conditional colours without hard-coding them
   ---------------------------------------------------------------------------- */

-- Format: Text. Feed this into a card's conditional formatting (Font colour,
-- field value) to colour the fraud rate red once it crosses a threshold.
Fraud Rate Colour =
SWITCH ( TRUE (), [Fraud Rate] >= 0.05, "#C0392B",
         [Fraud Rate] >= 0.01, "#E67E22", "#27AE60" )

-- Format: Text. Dynamic subtitle for the overview page.
Overview Subtitle =
"FraudScope  ·  " & FORMAT ( [Fraud Txns], "#,0" ) & " confirmed frauds in "
    & FORMAT ( [Txns], "#,0" ) & " transactions  ·  rate "
    & FORMAT ( [Fraud Rate], "0.00%" )

-- Format: Text. Dynamic subtitle for the investigation page.
Queue Subtitle =
"Queue  ·  " & FORMAT ( [Queue Rows], "#,0" ) & " alerts  ·  "
    & FORMAT ( [Queue Precision], "0.0%" ) & " confirmed fraud in view"
