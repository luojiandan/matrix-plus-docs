[Matrix Plus](README.md) / [Examples](examples.md) / Store operations

# Compare store performance across years and channels

How can a region finish just below plan when some stores beat their targets? Start with the regional subtotal, expand the states, then follow one column down to the stores. Use a second matrix to check whether strong sales also meant strong margins.

## Build the store view

![Year, quarter and channel above four stores grouped by region and state. In Q1 2024, online sales finished 104 dollars below plan in the Midwest.](images/hierarchy.png)

The illustration focuses on the **Midwest** and **Q1–Q2** of each year. It shows variance in US dollars. Use the following field order with [these measures](#prepare-your-data) or their equivalents in your own model.

| Field well | Fields in order |
|---|---|
| **Rows** | Region → State → Store |
| **Columns** | Year → Quarter → Channel |
| **Values** | Variance |

1. In **Layout**, choose **Outline** and enable **Expand and collapse**. Turn on **Freeze headers** and **Freeze row dimensions** so the labels stay in view as you scroll.
2. Under **Column headers**, turn off **Show measure name**. Only one measure is present, so Channel becomes the last header row.
3. In [Dividers](GUIDE.md#style-header-dividers), turn on **Column group dividers**. Select Year and set a 3 px solid line. Switch to Quarter and set a 1 px dashed line. Leave Channel at **None**. Look for a single strong line where the year changes.
4. In [Subtotals](GUIDE.md#subtotals), show **Row subtotals** for Region and State and set **Row subtotal position** to **Bottom**.
5. Under **Fields and measure groups → Variance**, turn on **Gradient background**. Pick **Positive and negative** and **Across all columns**. To emphasize the largest changes within each channel and period, try [Per column](formatting.md#gradients-and-bubbles).

**Check one column.** Start at **2024 → Q1 → Online**. Ashford sold $29,214 against a $28,090 plan, beating it by $1,124. Lakeview met plan exactly. Illinois contributed $1,124 and Ohio came in $1,228 short. Together they explain the **−$104** Midwest subtotal. Collapse Illinois to focus on Ohio, then expand it again.

## Compare sales and margin

Remove the region and quarter filters to include all 256 records. In a second matrix, put **Region → State** in **Rows** and leave **Columns** empty. Choose **Flat** and merge adjacent row labels. Add the five measures below to **Values** in order.

![Florida beats its sales target but misses the margin threshold. Oregon misses its sales target and earns a green margin check.](images/performance.png)

| Measure | Setting | What to look for |
|---|---|---|
| Revenue and Target | Currency, zero decimal places | Actual and planned sales side by side |
| Variance | [Bar](formatting.md#bars-and-lollipops), **Right**, **Attach labels to chart** on | Bars start at zero. Labels follow the end of each bar. |
| Variance % | [Compare with zero](formatting.md#compare-with-zero), positive green and negative red with symbols | A triangle shows which side of plan the state finished on. |
| Margin % | [Status icons](formatting.md#icon-sets), Percent units, upper threshold 35 and lower threshold 30, both inclusive | A check means at least 35%. An exclamation mark means 30% to below 35%. A cross means below 30%. |

**Read across two rows.** Florida beat its sales target by **8.2%**, yet its margin was only **29.4%**. Oregon missed its sales target by **5.4%**, yet its margin reached **38.6%**. The two indicators answer different questions.

**Check the total.** Revenue of $15,369,535 less a target of $14,968,512 gives **$401,023** above plan, or **2.7%**. The total margin of **34.8%** uses total profit divided by total revenue. This gives higher-revenue stores more weight.

## Prepare your data

The fictional example covers 4 regions with 2 states in each and 2 stores per state. Each of the 16 stores has one record for each combination of year (2024 or 2025), quarter (Q1–Q4) and channel (Online or Retail). Use one row per combination and three numeric columns for Sales, Plan and Cost.

| Region | State | Store | Year | Quarter | Channel | Sales | Plan | Cost |
|---|---|---|---|---|---|---:|---:|---:|
| Midwest | Illinois | Ashford | 2024 | Q1 | Online | 29214 | 28090 | 18113 |
| Midwest | Illinois | Ashford | 2024 | Q1 | Retail | 99590 | 99590 | 58758 |

Create each measure separately with **New measure**. Replace `Operations` with your table name if needed. Format the last two measures as percentages with one decimal place.

```dax
Revenue = SUM('Operations'[Sales])

Target = SUM('Operations'[Plan])

Variance = [Revenue] - [Target]

Variance % = DIVIDE([Variance], [Target])

Margin % = DIVIDE([Revenue] - SUM('Operations'[Cost]), [Revenue])
```

[Back to the store view](#build-the-store-view) · [Explore a smaller example](examples.md#product-ratings) · [Find a setting](GUIDE.md#format-pane-reference)
