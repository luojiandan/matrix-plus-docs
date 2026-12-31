[Matrix Plus](README.md) / Sample files

# Build a sample report

Each example uses fictional data. Start on a blank report in Power BI Desktop. Choose **Get data → Text/CSV**, select the file and check the preview. Use a comma delimiter and a period as the decimal separator. Keep the first row as headers. Each download is also available in the file list on GitHub.

Ready for a larger model? [Follow a three-level store analysis](operations.md) with a worked example of regional subtotals, sales variance and margin.

| Example | Files to download | New measures required |
|---|---|---|
| [Product ratings](#product-ratings) | [Ratings.csv](samples/Ratings.csv?raw=true) | None |
| [Renewal status](#renewal-status) | [Renewals.csv](samples/Renewals.csv?raw=true) | None |
| [Orders by year](#orders-by-year) | [Orders.csv](samples/Orders.csv?raw=true) · [ReportPresets.dax](samples/ReportPresets.dax) | Four |
| [Quarterly statement](#quarterly-statement) | [Statement.csv](samples/Statement.csv?raw=true) · [ReportPresets.dax](samples/ReportPresets.dax) | Four |
| [Sales and targets](#sales-and-targets) | [Sales.csv](samples/Sales.csv?raw=true) · [Period.csv](samples/Period.csv?raw=true) · [Measures.dax](samples/Measures.dax) | Four |

## Product ratings

[View Ratings.csv](samples/Ratings.csv) · [Download CSV](samples/Ratings.csv?raw=true)

1. Put **Product** in **Rows**. Leave **Columns** empty. Add **Revenue**, **YoY growth**, **Return rate** and **Customer rating** to **Values**, in that order.
2. Choose **Sum** for Revenue and **Average** for the three other fields. This file has one row per product. Sort by Revenue, highest first.
3. Open **Fields and measure groups**. Expand each field and use the settings below. For a table without a summary, turn off the row grand total.

| Field | Number format | Setting |
|---|---|---|
| Revenue | Currency, $, 0 decimal places | Use right alignment |
| YoY growth | Percentage, 1 decimal place | **In-cell charts → Lollipop**. Choose **Proportional** for **Zero axis** and attach labels on the right |
| Return rate | Percentage, 1 decimal place | **Icon sets → Flags**. Choose **Percent** units, upper 5, lower 3 and **Reverse order**. Keep both comparisons inclusive |
| Customer rating | Decimal number, 1 decimal place | **In-cell charts → Star rating**. Use 5 stars, maximum 5 and **Partial stars** on |

![Cascade Pro leads at $528,400 with 16.3% growth and 4.8 stars. Aspen Lite has negative growth and a red flag.](images/ratings.png)

**Check your result.** Cascade Pro has a green flag at 1.8%. Harbor Mini has an amber flag at 3.6%. Aspen Lite has a red flag at 5.7%. If you see 180%, check that the imported Return rate for Cascade Pro is `0.018`. The screenshot also uses a dark header and alternating row backgrounds.

## Renewal status

[View Renewals.csv](samples/Renewals.csv) · [Download CSV](samples/Renewals.csv?raw=true)

Put **Account manager** in **Rows**. Add **ARR**, **Adoption** and **Renewal probability** to **Values**. Sum ARR and average the rates. Format both rates as percentages with one decimal place.

Under **Adoption**, enable **Icon sets → Status**. Choose **Percent** for the threshold units, **75** for the upper threshold and **50** for the lower threshold. Keep **Greater than or equal to** for both comparisons.

![Adoption status for the renewal portfolio, including Miguel Reyes at the 75% threshold](images/renewals.png)

**Check your result.** Miguel Reyes meets the upper threshold exactly at 75.0%. Avery Brooks is in the middle band at 61.8%. Switch the upper comparison to **Greater than** and Miguel moves to the middle band.

## Use the DAX files

For the next three examples, keep the imported table names shown below. Open the linked DAX file, choose **Modeling → New measure** and paste **one definition at a time**, including its name. Repeat in file order. For ReportPresets.dax, use only the block for the current example. Use separate reports because the two blocks both define **Prior year**.

## Orders by year

[View Orders.csv](samples/Orders.csv) · [Download CSV](samples/Orders.csv?raw=true) · [Measure definitions](samples/ReportPresets.dax)

1. Name the table **Orders**. [Create the measures](#use-the-dax-files) from the Orders block. Format **YoY %** as a percentage with one decimal place.
2. Add **Region** then **Province** to **Rows**, **Year** to **Columns**, and **Order amount** and **YoY %** to **Values**. Use the Year field without summarizing it. To match the region order, sort Region by Region order in the model.
3. Choose **Layout → Row layout → Flat**. Enable **Merge adjacent row labels** and **Enable header filters**. In **Column headers → Dividers**, turn on **Column group dividers**. For the six-row example, hide subtotals and grand totals.

![Order amount and year-over-year growth by region and province in 2014 and 2015](images/orders.png)

**Check your result.** Heilongjiang has order amounts of 12,000 and 9,000. [Filter the table to show only provinces where growth turned negative](reading.md#compare-two-years).

## Quarterly statement

[View Statement.csv](samples/Statement.csv) · [Download CSV](samples/Statement.csv?raw=true) · [Measure definitions](samples/ReportPresets.dax)

1. Name the table **Statement**. [Create the measures](#use-the-dax-files) from the Statement block. Amounts are in thousands of US dollars.
2. Put **Section** and **Line item** in **Rows**, **Quarter** in **Columns**, and **Actual**, **Prior year**, **Plan** and **vs. plan %** in **Values**. Sort Section by Section order and Line item by Line order.
3. Choose **Outline** with **Expand and collapse** off. Place row subtotals at the bottom. Use **Accounting** for amounts and **Percentage** for the variance.

![Quarterly statement with revenue and expense subtotals, actuals, plan and percentage variance](images/statement.png)

**Check your result.** In Q2 2026, Subscriptions shows 4,000 actual against 3,800 planned, or 5.3% above plan. Expenses are already signed in the file.

## Sales and targets

[Sales.csv](samples/Sales.csv) · [Period.csv](samples/Period.csv) · [Measure definitions](samples/Measures.dax)

1. Load **Sales** and **Period**. Relate `Period[PeriodKey]` on the one side to `Sales[PeriodKey]` on the many side. [Create the measures](#use-the-dax-files) from Measures.dax.
2. Add **Region**, **Brand** and **Spec** from Sales to **Rows**. Add **Year** then **Month** from Period to **Columns**. Use **Actual**, **Target**, **Customers** and **Completion** for **Values**.
3. Set **Completion** to **Percentage** with two decimal places. To group related measures under a header, give **Actual** and **Target** the same **Measure group** in **Fields and measure groups**.

![December and January results with actual sales, targets, completion and a distinct customer count](images/sales.png)

**Check your result.** Across both periods, Actual is **200**, Target is **300**, Completion is **66.67%** and Customers is **3**. Customer C01 occurs in both periods. The grand total counts that customer once. Completion divides the totals, so adding the displayed percentages would give the wrong result.

[Layout guide](GUIDE.md) · [Formatting recipes](formatting.md) · [Home](README.md)
