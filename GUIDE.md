[Matrix Plus](README.md) / Report design

# Build a matrix

[First matrix](#first-matrix) · [Format pane reference](#format-pane-reference) · [Column widths](#resize-columns) · [Dividers](#style-header-dividers) · [Numbers](#format-a-numeric-field) · [Interactions](#report-interactions)

## First matrix

1. Add Matrix Plus to your report. If your organization supplied a trusted `.pbiviz` file, use **Visualizations → … → Import a visual from a file** in Power BI Desktop. Follow [Microsoft's import instructions](https://learn.microsoft.com/en-us/power-bi/developer/visuals/import-visual) if the option is unavailable.
2. Select the Matrix Plus icon. The welcome example uses built-in data and adds no records to your model. Adding the first field replaces it. Remove all fields to return to the welcome screen.
3. Start with [Ratings.csv](samples/Ratings.csv?raw=true) or use your own fields. Add a label to **Rows** and a number to **Values**. Check the aggregation before applying any formatting.

![The welcome screen shows sample data, field instructions, the user guide and the issue reporting link](images/welcome.png)

| Field well | What goes here | Example |
|---|---|---|
| Rows | Labels in outer-to-inner order | Region, then Province |
| Columns | Optional groups repeated across the table | Year, then Quarter |
| Values | Measures or summarized numeric fields | Revenue, then Growth % |

## Format pane reference

Select Matrix Plus and open **Format visual → Visual**. The cards below follow the English pane from top to bottom. If you are reading a shared report, see [Read a report](reading.md) for actions available without editing.

| Card | Jump to a setting |
|---|---|
| [Layout](#layout-and-scrolling) | [Row layout and freezing](#layout-and-scrolling) · [Column sizing](#resize-columns) · [Row number style](#format-row-numbers) |
| [Pagination](#pagination) | [Pager style and page size](#pagination) |
| [Column headers](#column-headers) | [Header style](#column-headers) · [Dividers](#style-header-dividers) |
| [Table body](#table-body) | [Gridlines, alternating rows and blanks](#table-body) |
| [Totals style](#totals-style) | [Group header, Subtotal and Grand total](#totals-style) |
| [Subtotals](#subtotals) | [Levels, position and labels](#subtotals) |
| [Fields and measure groups](#fields-and-measure-groups) | [Display label](#fields-and-measure-groups) · [Number format](#format-a-numeric-field) · [Conditional formatting](formatting.md) |

## Layout and scrolling

Open **Layout**. For a table with one row per province, put **Region** and **Province** in **Rows**, in that order. Try both row layouts.

| Setting | When to use it |
|---|---|
| **Row layout** | **Flat** keeps details in a continuous table. **Outline** gives each parent a group row when you have two or more row levels. |
| **Expand and collapse** | In Outline, show arrows so readers can open a region. Turn it off to show all loaded details. |
| **Repeat parent labels** | In Outline, repeat the region on each province row. |
| **Merge adjacent row labels** | In Flat, let one region label span neighboring rows in the same group. |
| **Enable header filters** | Let readers select members or filter rows by a numeric value. [Try two filters](reading.md#compare-two-years). |
| **Row numbers** | Add a numbered column on the left and reveal [Row number style](#format-row-numbers). |
| **Freeze headers** | Keep headings visible as you scroll down. |
| **Freeze row dimensions** | Keep labels such as Region and Province visible as you scroll right. |
| **Freeze first N visible columns** | Count from the left, including the row number column. Use 0 for no extra pinned columns. |
| **Minimum row height (px)** | Start at 30 px. Increase it to make room for larger type or marks. |

![Northeast and North expanded in Outline, each with three provinces and a subtotal below them](images/layout.png)

To reproduce this view, use the fields in [Orders by year](examples.md#orders-by-year). Choose **Outline**, turn on **Row subtotals** under **Subtotals** and set **Row subtotal position** to **Bottom**. Expand **Northeast** to see three provinces and a subtotal of 36,000 for each year.

### Resize columns

Choose **Layout → Column sizing → Auto**. Matrix Plus uses the header, formatted values and charts to size each column. The width saved under **Fixed width** has no effect in Auto.

| Task | Mouse | Keyboard with focus on the column header |
|---|---|---|
| Adjust one column | Drag its right edge | Alt+Left or Alt+Right |
| Restore one automatic width | Double-click its right edge | Alt+Home |
| Restore all automatic widths | Shift+double-click a right edge | Alt+Shift+Home |

Use a row field header or the lowest header for a data column. For instance, drag the edge of **2014 → Variance** to widen that column. **2015 → Variance** keeps its own width setting. Other automatic columns share the remaining space. Save the report in edit mode to keep your changes. Adjustments in reading mode are temporary.

Press Esc during a drag to cancel it. After resizing a column, hover over the first resizable header to find **Reset all column widths**.

**Fit to canvas** distributes the available width. For a uniform width, choose **Fixed width** and enter **Column width (px)**. Use **Auto** for manual adjustments.

After **Column sizing**, use **Wrap text** for long names. **Row label vertical alignment** places merged labels at the top, middle or bottom. **Row label horizontal alignment** places them left, center or right. Row labels start on the left. To align values separately, use [Table body](#table-body).

### Format row numbers

Turn on **Layout → Row numbers** and expand **Row number style** in the same card. Enter a **Column header** such as `Row No.` or `Line`. Clear it to restore `#`. The title uses the **Column headers** style.

Use the font picker, size, bold, italic, underline, horizontal alignment and text color controls to format the numbers independently. Numbers start at 1, continue across pages and skip group headers, subtotals and grand totals. **Auto** and **Fit to canvas** allow space for the title and digits. Turning off **Row numbers** hides the column and its settings while retaining your choices.

## Pagination

Turn on **Enable pagination** to reveal **Pager style**. A new report starts at 20 detail rows per page. Subtotals and grand totals do not use up that allowance. With pagination off, readers can scroll through all loaded rows.

| Pager style | How to change the page size |
|---|---|
| **Regular** | At the bottom right of the matrix, select 1, 5, 10, 20, 50 or 100 rows per page. For another size choose **Custom…**, enter a positive whole number and select **Apply**. |
| **Compact** | Only the previous and next arrows appear. Switch to **Regular**, choose the size at the bottom right, then switch back. Compact keeps that size. |

![Five products numbered 1 through 5, with the Regular pager set to 5 rows per page at bottom right](images/pager.png)

With [Ratings.csv](samples/Ratings.csv?raw=true), choose 5 rows per page. Page 2 starts at row 6. For a compact report, switch to **Compact** and save in edit mode. Changes in reading mode last for the current view. [Pager controls](reading.md#change-pages)

## Headers and totals

### Column headers

Under **Header style**, set **Font** (family, size, bold, italic and underline), **Horizontal alignment**, **Text color**, **Background** and **Border**.

Turn off **Show measure name** when one measure is visible. With Variance in **Values** and Shipping method in **Columns**, you see only the shipping methods, such as Truck, Rail and Air. The measure name takes up no extra row. With several visible measures, names stay visible to distinguish them.

### Style header dividers

Open **Column headers → Dividers**. Each switch works independently, even when gridlines are off.

- **Column group dividers** run from each group heading through the detail rows and totals. Choose a **Column field** to edit its line. The selector appears only when multiple column fields are visible.
- **Header level dividers** use one style between all header rows and skip merged labels. This switch appears only for multirow headers.
- **Header bottom border** spans the whole table, including row labels and row numbers.

Choose a **Line style** and set **Color**, **Transparency** (0% opaque to 100% transparent) and **Width (px)**. **Solid**, **Dashed** and **Dotted** lines support 1–4 px. **Double** lines require 3–6 px.

For Year → Quarter → Month, try a 4 px double line for Year, a 1 px dashed line for Quarter and **None** for Month. **None** hides only that field’s divider. Where boundaries coincide, the outer field takes priority. Each field keeps its settings when you switch fields, reorder columns or turn **Column group dividers** off and back on.

By default, turning on column group dividers draws a 2 px solid line for the outermost field. Other fields start with **None**.

![A vertical line separates 2014 and 2015. A dashed horizontal line separates the years from their measures.](images/dividers.png)

To match this view, use a **Solid** divider for Year, **Dashed** for header levels and **Solid** for the bottom border. The dashed line stops before Region and Province because their headings span both levels.

**Three column fields.** Give Year a solid divider, Quarter a dashed divider and Channel no divider. At the start of 2025, the Year divider takes priority. [Build this view](operations.md#build-the-store-view).

![A solid divider separates the years while dashed lines separate quarters. The two channels within each quarter stay together.](images/hierarchy.png)

### Choose fonts, labels and blank values

Set the default appearance of detail cells in **Table body**. Give summaries their own styles in **Totals style**, then use **Subtotals** to choose the levels and shared captions.

### Table body

| Setting | What to try |
|---|---|
| **Font**, **Horizontal alignment**, **Text color** | Align amounts to the right so readers can compare digits. Change individual fields under [Fields and measure groups](#fields-and-measure-groups). |
| **Background**, **Border**, **Gridlines** | Choose **Both**, **Horizontal**, **Vertical** or **None**. For a wide report, try Horizontal to help readers follow each row. |
| **Alternate row color**, **Alternate background** | Turn on alternating rows and choose a subtle shade with the color picker. |
| **Show blanks as** | Enter `N/A` or a dash for missing values. Leave it empty to show blanks. Zero stays visible. |

### Totals style

**Group header**, **Subtotal** and **Grand total** each have independent font, horizontal alignment, text color, background and divider color controls. Try a pale background on group headers and bold type on the grand total.

For a row-specific caption, enter **Subtotal row label** under **Subtotal** or **Grand total row label** under **Grand total**. Clear the row label to inherit the shared caption below.

### Subtotals

| Setting | What it controls |
|---|---|
| **Row subtotals**, **Column subtotals** | Request totals for the row and column hierarchies separately. The model supplies the values. |
| **Per row level**, **Per column level** | Turn either on to reveal field names below the shared settings. Expand a field and choose **Include subtotal** for that level. |
| **Row subtotal position** | Choose **Top** or **Bottom**. In Outline, Top shows the subtotal on the group row. |
| **Subtotal label**, **Grand total label** | Set captions shared by rows and columns. Row-specific captions in **Totals style** take priority. Clear both to restore the default names. |

For example, set **Grand total label** to `Total` and **Grand total row label** to `All regions`. The last row reads **All regions** and the total column reads **Total**. The calculation stays the same.

If a value filter is active, clear it to restore row totals. [Check a percentage total](examples.md#sales-and-targets)

In this [store comparison](operations.md#compare-sales-and-margin), each subtotal follows two states. The grand total uses all eight states. The model calculates the margin for each group from its total profit and revenue.

![State sales and margins with four regional subtotals and a grand total](images/performance.png)

## Fields and measure groups

Expand a field by name. Its settings follow that field wherever it appears. For instance, formatting Revenue once affects every year. You can still [resize the years separately](#resize-columns).

1. Enter a **Display label** to shorten a heading, or turn on **Hide field** to hide it in this matrix.
2. For measures, give adjacent fields the same **Measure group** name. Try `Sales` on Revenue and Units to add a shared header above them.
3. Choose **Font**, **Horizontal alignment** and **Text color** to override the defaults for this field.
4. For numeric fields, choose a **Number format**. Then use the [field settings guide](formatting.md) to add color rules, comparisons, icons, charts or gradients.

The controls follow the Power BI display language in English and Simplified Chinese. Field names, custom labels and measure group names keep the text saved in the report.

### Format a numeric field

Under **Fields and measure groups**, choose a numeric row field, column field or measure and open **Number format**. The following examples use US English.

| Selection | Settings | Example |
|---|---|---|
| Auto | Keep the default display, including a measure's model format | A model percentage retains its precision |
| Whole number | Turn on **Thousands separator** | 12,345 |
| Decimal number | Set **Decimal places** to 2 | 12,345.60 |
| Percentage | Set **Decimal places** to 1 | 0.126 displays as 12.6% |
| Currency | Choose **$** and 2 decimal places | $12,345.60 |
| Accounting | Choose **$** and 2 decimal places | −12345.6 displays as ($12,345.60) |
| Custom | Enter a **Format code** only if a preset doesn't fit | `0.000%` displays 0.126 as 12.600% |

To show years as 2026, choose **Whole number** with **Thousands separator** off. A currency symbol changes the display only. It does not convert currencies. Existing custom formats appear under **Custom**.

![Cascade Pro shows $528,400 in revenue, 1,830 units, a 41.7% gross margin and a 4.8 customer rating](images/numbers.png)

To match these [sample products](samples/Ratings.csv?raw=true), use **Currency** with zero decimal places for Revenue, **Whole number** for Units, **Percentage** with one decimal place for Gross margin and **Decimal number** with one decimal place for Customer rating.

If the model stores 12.6% as `0.126`, choose **Percentage** with one decimal place. If it stores `12.6`, Percentage would display 1,260%. Check the source value before changing the format.

## Report interactions

With **Layout → Enable header filters** on, select the down arrow beside a heading. A funnel marks an active filter.

When **Show measure name** is off for a single measure, a column heading may support two actions. Open its menu and choose **Members** to select labels or **Values** to filter rows by the amounts in that column. For example, under Truck you could select shipping methods or find rows where truck shipments lost money.

Select **×** beside one condition in the summary above the table to remove it. Choose **Clear header filters** to remove them all. [See the two-year walkthrough](reading.md#compare-two-years)

To filter Matrix Plus from a chart on the same page, select the source chart in Power BI Desktop, open **Format → Edit interactions**, and select the **Filter** (funnel) icon on Matrix Plus. Selecting a region in the chart shows the matrix rows and totals in that filter context. Clear the selection to restore the data under any remaining filters. Choose **None** to disable that chart’s effect on the matrix. In the Power BI service, open the report in Editing view and enable **Edit interactions** under **Visual interactions**. [Power BI visual interactions](https://learn.microsoft.com/en-us/power-bi/create-reports/service-reports-visual-interactions)

[Choose a conditional format](formatting.md) · [Worked examples](examples.md) · [Home](README.md)
