[Matrix Plus](README.md) / Report design

# Build a matrix

[First matrix](#first-matrix) · [Layout](#layout-and-scrolling) · [Column widths](#resize-columns) · [Dividers](#style-header-dividers) · [Numbers](#format-a-numeric-field) · [Interactions](#report-interactions)

## First matrix

1. Add Matrix Plus to your report. If your organization supplied a trusted `.pbiviz` file, use **Visualizations → … → Import a visual from a file** in Power BI Desktop. Follow [Microsoft's import instructions](https://learn.microsoft.com/en-us/power-bi/developer/visuals/import-visual) if the option is unavailable.
2. Select the Matrix Plus icon. The welcome example uses built-in data and adds no records to your model. Adding the first field replaces it. Remove all fields to return to the welcome screen.
3. Start with [Ratings.csv](samples/Ratings.csv?raw=true) or use your own fields. Add a label to **Rows** and a number to **Values**. Check the aggregation before applying any formatting.

| Field well | What goes here | Example |
|---|---|---|
| Rows | Labels in outer-to-inner order | Region, then Province |
| Columns | Optional groups repeated across the table | Year, then Quarter |
| Values | Measures or summarized numeric fields | Revenue, then Growth % |

Select Matrix Plus and open the Format pane. For a single field, go to **Fields and measure groups** and expand its name. Format each measure once for all periods. You can still resize the same measure's columns independently across years.

## Layout and scrolling

- Choose **Layout → Row layout → Flat** for a continuous table. **Merge adjacent row labels** groups repeated labels.
- Choose **Outline** with two or more row fields to show a hierarchy. Turn **Expand and collapse** on for interactive groups or off to show all loaded details. Use **Repeat parent labels** when each row needs context.
- Turn on **Freeze headers** for vertical scrolling. **Freeze row dimensions** keeps labels in view during horizontal scrolling. **Freeze first N visible columns** counts from the left, including row numbers. Leave room for scrolling on narrow screens.
- If a long name gets cut off, try **Wrap text** and adjust **Minimum row height (px)**.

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

### Format row numbers

Turn on **Layout → Row numbers** and expand **Row number style** in the same card. Enter a **Column header** such as `Row No.` or `Line`. Clear it to restore `#`. The title uses the **Column headers** style.

Use the font picker, size, bold, italic, underline, horizontal alignment and text color controls to format the numbers independently. Numbers start at 1, continue across pages and skip group headers, subtotals and grand totals. **Auto** and **Fit to canvas** allow space for the title and digits. Turning off **Row numbers** hides the column and its settings while retaining your choices.

## Headers and totals

For a single visible measure, turn off **Column headers → Header style → Show measure name** to hide the measure name completely. For example, a variance matrix grouped by shipping method shows only **Region | Truck | Rail | Air**. The name takes up no extra row. When header filters are enabled, use the funnel to filter members and the number sign to filter values. Turn the switch back on to restore the measure name. With multiple visible measures, names stay visible to distinguish the columns.

### Style header dividers

Open **Column headers → Dividers**. Each switch works independently, even when gridlines are off.

- **Column group dividers** run from each group heading through the detail rows and totals. Choose a **Column field** to edit its line. The selector appears only when multiple column fields are visible.
- **Header level dividers** use one style between all header rows and skip merged labels. This switch appears only for multirow headers.
- **Header bottom border** spans the whole table, including row labels and row numbers.

Choose a **Line style** and set **Color**, **Transparency** (0% opaque to 100% transparent) and **Width (px)**. **Solid**, **Dashed** and **Dotted** lines support 1–4 px. **Double** lines require 3–6 px.

For Year → Quarter → Month, try a 4 px double line for Year, a 1 px dashed line for Quarter and **None** for Month. **None** hides only that field’s divider. Where boundaries coincide, the outer field takes priority. Each field keeps its settings when you switch fields, reorder columns or turn **Column group dividers** off and back on.

By default, turning on column group dividers draws a 2 px solid line for the outermost field. Other fields start with **None**.

### Choose fonts, labels and blank values

- **Column headers**, **Table body** and **Totals style** each have a font picker, size, bold, italic, underline and alignment buttons. In **Totals style**, adjust **Group header**, **Subtotal** and **Grand total** separately. Field settings override the corresponding defaults for individual labels or detail values.
- Set **Table body → Show blanks as** to `N/A` or a dash to label missing values. Zero remains zero. Leave the setting empty to show blank cells.
- In **Subtotals**, set **Subtotal label** and **Grand total label** for rows and columns. To rename only a row, use **Totals style → Subtotal → Subtotal row label** or **Totals style → Grand total → Grand total row label**. Clear the row override to use the shared label. Clear both to restore default captions. Renaming a total keeps the model's calculation.

In **Layout**, **Row label horizontal alignment** appears directly below **Row label vertical alignment**. Choose **Left**, **Center**, or **Right** for row labels such as Region and Province. The default is **Left**. Use **Column headers**, **Table body**, and **Totals style** to align headers, measure values, and totals independently.

Parameter names and dropdown options follow the Power BI display language and support English and Simplified Chinese. Model field names, aliases, measure group names, and custom total labels retain the text saved in the report.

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

## Report interactions

- **Header filters** — turn on **Layout → Enable header filters** to let readers choose members and compare amounts. [See the two-year walkthrough](reading.md#compare-two-years).
- **Pagination** — turn on **Enable pagination**. Choose **Regular** to set the page size at the bottom right. Switch to **Compact** to keep the same size with only two arrows. Save the report. [Pager controls](reading.md#change-pages)

To filter Matrix Plus from a chart on the same page, select the source chart in Power BI Desktop, open **Format → Edit interactions**, and select the **Filter** (funnel) icon on Matrix Plus. Selecting a region in the chart shows the matrix rows and totals in that filter context. Clear the selection to restore the data under any remaining filters. Choose **None** to disable that chart’s effect on the matrix. In the Power BI service, open the report in Editing view and enable **Edit interactions** under **Visual interactions**. [Power BI visual interactions](https://learn.microsoft.com/en-us/power-bi/create-reports/service-reports-visual-interactions)

[Choose a conditional format](formatting.md) · [Worked examples](examples.md) · [Home](README.md)
