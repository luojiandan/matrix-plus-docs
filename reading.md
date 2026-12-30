[Matrix Plus](README.md) / Reading a report

# Read and filter a matrix

[Clear filters](#restore-rows) · [Change pages](#change-pages) · [Keyboard shortcuts](#navigate-the-table)

In a browser, the funnel in the **Power BI visual toolbar** shows filters affecting the visual. To narrow the table in Matrix Plus, select the **down arrow inside a column heading**. An active filter replaces that arrow with a funnel. The report author can turn these buttons on under **Layout → Enable header filters**. [Microsoft's guide to filters in reading view](https://learn.microsoft.com/en-us/power-bi/explore-reports/end-user-report-filter)

![An order table with six provinces. Region and Province have member filters. Each year's Order amount and YoY % have separate value filters.](images/orders.png)

## Choose members

1. In the [orders example](examples.md#orders-by-year), select the arrow beside **Region**. Type `North`. Both **North** and **Northeast** match.
2. Choose **Select only matches**, then uncheck **Northeast** to keep **North** alone.
3. Choose **Apply** or press Ctrl+Enter. You should see **Hebei**, **Shanxi** and **Tianjin**. To close the menu without applying changes, press Esc.

![Region menu after searching for North. North is selected and Northeast is unchecked.](images/menu.png)

Power BI applies member filters and can save them with the report. When a single heading represents both a category and a measure, open its menu and choose **Members** to select categories or **Values** to filter numbers.

## Compare two years

In the [orders example](examples.md#orders-by-year), find provinces where growth turned negative. If you tried the previous exercise, select **Clear header filters** above the table first. Start with all six provinces visible.

1. Under **2014**, select the arrow next to **YoY %**. Choose **Greater than**, enter `0` and select **Apply**.
2. Under **2015**, select the arrow next to **YoY %**. Choose **Less than**, enter `0` and select **Apply**.
3. Check the result. **Heilongjiang** is the only match. Growth went from **20.0%** to **−25.0%**. The two highlighted buttons show which columns have conditions.

![Clear header filters (2) and one matching row for Heilongjiang, with both YoY % funnels highlighted](images/filtered.png)

All value conditions must match. Matrix Plus tests unrounded numbers across loaded rows before splitting them into pages. Enter `20%` or `0.2` for a ratio of twenty percent. An inclusive range accepts both endpoints. Use a blank check for missing values.

Value filters apply to the current visual session. Row subtotals and grand totals disappear while a value filter is active. Clear those conditions to restore the totals.

## Restore rows

- **Remove one condition** — select **×** next to the condition above the table. You can also open its funnel and choose **Clear column**. Other conditions stay in effect.
- **Remove all Matrix Plus header filters** — select **Clear header filters** above the table. The count tells you how many are active. You can use this even when there are no matches.
- **Still missing rows?** Check slicers, selections in other charts and the Power BI Filters pane. Expand collapsed groups. If a partial-data message appears, use **Load more rows** when available. Power BI's **Reset to default** can also change other report settings.

## Change pages

The report author chooses **Pagination → Enable pagination** and **Pager style**. With pagination off, you can scroll through all loaded rows.

- **Regular** shows page buttons, a size selector and a page number input. At the bottom right, choose **1, 5, 10, 20, 50, or 100** rows per page. For another size, choose **Custom…**, enter a positive whole number and select **Apply**. Changing the size takes you to the top of page 1.
- **Compact** shows only the previous and next arrows. Report authors can adjust the size. Switch to **Regular**, set the size at the bottom right, then switch back. Changing styles keeps your page and page size.
- In edit mode, save the report to keep the new default. In reading mode, changes apply only to the current view. Select **↶** to restore the report default.
- New reports start with 20 detail rows per page. Subtotals and grand totals do not count.

![Regular pager showing five of eight products, two pages and the rows per page selector](images/pager.png)

## Navigate the table

Use the arrow keys to navigate cells. Press Enter or Space to activate, Escape to clear selection and Shift+F10 for the context menu. In an outline, select a group arrow or press Enter on a group label to expand or collapse its details.

[Build a report](GUIDE.md) · [Troubleshooting](troubleshooting.md) · [Home](README.md)
