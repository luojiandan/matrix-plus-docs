[Matrix Plus](README.md) / Troubleshooting

# Troubleshooting

## Missing data

| What you see | What to check |
|---|---|
| Sample data appears | Bind a field in Rows, Columns or Values. The sample disappears after the first binding. |
| A table has no matching rows | [Clear the header filters](reading.md#restore-rows), then check slicers and selections elsewhere on the page. |
| Rows are missing on another page | Check the pager, collapsed groups and any partial-data notice. Use **Load more rows** when available. |
| Totals disappeared after filtering | Clear the numeric conditions. Row totals are hidden during a value filter. |
| A grand total differs from the sum of the rows | Check the measure in the same filter context. Percentages and distinct counts can have different totals. [See an example](examples.md#sales-and-targets). |
| A zero appears where I expected a dash | **Table body → Show blanks as** replaces missing values only. Check whether your measure returns zero. |

**Only one row left?** Look above the column names. In this example, **Clear header filters (2)** shows that two filters are active. Select it to restore the other provinces.

![Heilongjiang is the only row that matches the two active year-over-year filters](images/filtered.png)

## Controls and layout

- **No filter button.** Ask the report author to check **Layout → Enable header filters**. Totals and columns without an unambiguous filter target have no button. Look for a down arrow or an active funnel. If the same heading supports both types of filter, select **Members** or **Values** inside its menu.
- **Only arrows in the footer.** The author chose **Compact**. In edit mode, switch to **Regular**, choose the size in the footer, switch back and save. [Pager details](reading.md#change-pages)
- **A column will not resize.** Select **Layout → Column sizing → Auto**. Drag the right edge of the lowest heading. [Reset widths](GUIDE.md#resize-columns)
- **No header level dividers.** They appear only with two or more header rows. For a single row, use **Header bottom border**.
- **A field is missing from the format pane.** Check whether the same field was added more than once. Try a distinct measure for each calculation.

## Formatting

- **I see numbers without charts.** Check **Gradient background**, **Icon sets**, chart transparency and high contrast. Widen the column. A blank value has no mark. [Chart settings](formatting.md#in-cell-charts)
- **Colors look inconsistent across years.** Switch to **Across all columns** for a shared gradient scale. **Per column** highlights the extremes within each column. [Compare gradient scales](formatting.md#gradients-and-bubbles)
- **A threshold misses 75%.** Check the raw value before rounding. For `0.75`, enter `75` in Percent units or `0.75` in Number units. Check whether the comparison includes equality.
- **The stars disappeared.** Verify that the rating is between zero and **Maximum rating**. Use a maximum of 1 for a score stored as `0.85`.

## Premium preview

You can use **Compare with zero**, **Icon sets**, **In-cell charts** and **Gradient background** on your own data. If an active license cannot be confirmed, a **Matrix Plus | Premium preview** strip appears above the matrix when a visible field uses any of these effects. It stays clear of the data as you scroll. Turn off all active premium effects or reopen the report with a valid trial or paid license to remove the strip. When a license expires, the strip returns and your formatting stays in place. Member highlighting, numeric color ranges and header filters remain free of watermarks.

## Get help

[Search existing issues](https://github.com/luojiandan/matrix-plus-docs/issues) before [reporting a bug](https://github.com/luojiandan/matrix-plus-docs/issues/new?template=bug_report.yml) or [requesting a feature](https://github.com/luojiandan/matrix-plus-docs/issues/new?template=feature_request.yml). Include the report environment, what you tried, what you expected and what happened. Use a [fictional sample](examples.md) and remove all personal and business details. GitHub issues are public.

[Privacy](PRIVACY.md) · [Home](README.md)
