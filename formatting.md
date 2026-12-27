[Matrix Plus](README.md) / Conditional formatting

# Choose a conditional format

Select Matrix Plus, open the Format pane and expand **Fields and measure groups**. Choose the field by name. A measure's settings apply wherever it appears in the matrix.

| Question | Recommended setting |
|---|---|
| Did the amount increase or decrease? | [Compare with zero](#compare-with-zero) |
| Which products missed a target? | [Icon sets](#icon-sets) |
| How large was the change? | [Bars and lollipops](#bars-and-lollipops) |
| How high is the score out of five? | [Star ratings](#star-ratings) |
| Where are the highest values? | [Gradients and bubbles](#gradients-and-bubbles) |
| Can I highlight named items or fixed ranges? | [Color rules](#color-rules) |

If a switch is disabled, check **Gradient background** first, then **Icon sets**. They can pause other styles. Switching them off restores your earlier choices. [About the preview strip](troubleshooting.md#premium-preview)

## Compare with zero

Choose a **Compare with zero** preset for a numeric measure. For growth, try **Positive green, negative red · with symbols**. For costs, choose the opposite colors. Symbols give readers a second cue. For plain text next to a chart, choose **Off** and check any saved numeric color rules.

## Icon sets

In **Fields and measure groups**, select a numeric measure, turn off **Gradient background**, and turn on **Icon sets**. Choose **Status**, **Traffic lights**, **Directional arrows**, **Triangles**, or **Flags**. Use the three color pickers to customize the icons independently of the text. Place the icon to the left or right of the number, or select **Icon only**.

For an adoption rate stored as a fraction, choose **Percent (75 = 75%)** under **Threshold units**. Enter 75 for **Upper threshold** and 50 for **Lower threshold**. With the default comparisons, 75% gets a check, 50% gets an exclamation mark, and 49.9% gets a cross. Choose **Number** if the source already stores 75% as 75.

The upper comparison runs first, using the unrounded value. Each comparison can include or exclude the boundary. If the lower threshold exceeds the upper threshold, the numbers stay visible until you correct the settings. **Reverse order** swaps the top and bottom icons and their colors. Use it for measures where lower is better, such as return rate. Zero is evaluated normally. Blanks have no icon.

Icon sets pause **Compare with zero** and **In-cell charts** for that measure. Turn them off to restore the saved settings. Ordinary numeric color rules can still format the number and its background.

[Try this with renewal data](examples.md#renewal-status)

## In-cell charts

Open **Fields and measure groups**, select a numeric measure, turn off **Gradient background** and **Icon sets**, then turn on **In-cell charts**. The style applies to that measure across all years. A new chart starts with **Bar**, **Right** and **Attach labels to chart** on.

| Chart style | How to read it | Options |
|---|---|---|
| Bar | Length from zero | Bar thickness defaults to 60% of the row height |
| Lollipop | The line ends at the value | Line width defaults to 2 px and marker size to 7 px |
| Dot | A small marker beside the number | Use **Dot position** to choose the side. Fixed 8 px dots appear on the left by default |
| Star rating | Stars show the score as a fraction of its maximum | Five stars, partial fills and a label on the right by default |

### Bars and lollipops

For **Bar** and **Lollipop**, use **Data label position** with **Attach labels to chart**.

| Position | Positive value | Negative value |
|---|---|---|
| Right | After the right tip | Before the left tip |
| Left | Just left of zero | Just right of zero |

Turn off **Attach labels to chart** to keep the numbers in a separate lane on the selected side for both signs. **Overlay** places the number over a muted chart. **Hidden** keeps tooltips, selection and accessible values. Zeros remain visible. Blanks have no mark.

Use **Across periods** to compare amounts between years. For comparisons within each year, choose **Per column** and **Proportional**. Lengths then use a different scale for each year. Bars and lollipops extend left for negative values and right for positive values. Filtering or loading more rows may change the scale. Paging and folding preserve it.

Charts default to green for positive values, red for negative values and 0% transparency. The color pickers for **Chart colors** are independent of **Gradient background**. Use two colors for dots to distinguish signs. High contrast and 100% transparency restore numbers.

Auto gives extra space to chart columns. When a bar or lollipop and its label are too wide, the chart moves below the number. Very narrow cells show just the number.

### Dots

For **Dot**, the number stays next to the marker. **Scale dot size by value** makes area proportional to absolute value. The selected diameter becomes the maximum, limited by row height. **Gradient dots** uses the bubble color scale with the chart's own palette. You can combine size and shade. Zeros and blanks have no dot. If space runs out, the number takes priority. **Gradient background → Bubble** remains available for measures and numeric dimensions. Switching on **Gradient background** pauses in-cell charts.

### Star ratings

For **Star rating**, set **Maximum rating** to the highest possible raw score. With five stars, 3.4 out of 5 fills three stars and 40% of the fourth. A score of 85 out of 100 fills 4.25 stars. For a percentage stored as 0.85, set the maximum to 1. Changing **Number of stars** changes the display scale. Turning off **Partial stars** rounds the graphic to the nearest whole star. The numeric value stays unchanged.

Use **Value position** to put the number on the left, on the right or hide it. Pick the filled and empty colors separately. A zero score displays empty stars. A blank, negative or above-maximum score keeps the original cell display without stars.

Both icons and stars shrink to fit narrow columns. When space runs out or high contrast is active, the formatted number takes priority. Hidden values remain available through tooltips and screen readers. **Apply to totals** is off by default. Turn it on to use the model's scores for row and column subtotals and grand totals.

[Create a product leaderboard](examples.md#product-ratings)

## Gradients and bubbles

In **Fields and measure groups**, choose a measure and turn on **Gradient background**. Use **Scale range** to choose which values to compare.

- **Across all columns** (default) uses the same color scale for every column of this measure. Use it to compare the same amount across years or shipping methods.
- **Per column** calculates a separate color scale for each data column. Three years and three shipping methods give you nine scales. Use this to spot the highest and lowest values within each column. The same shade in two columns can represent different amounts.

Both settings use loaded detail rows across pages and exclude blanks, subtotals and grand totals. Filtering or loading more data can change the range. Paging and folding keep it stable. Numeric row and column labels use their own field's range.

Choose **Positive and negative** under **Fill mode**. The largest positive value and the most negative value in each range get the strongest colors. Click the **Positive color** and **Negative color** swatches to change the default green and red. Zero keeps its original background.

**Single color** remains the default. Click **Fill color** and optionally switch on **Darker for lower values**. The gradient runs from the minimum to the maximum in each range. A constant column uses the middle shade in **Per column** mode. Both modes support **Transparency** from 0% (full color) to 100% (original cell background). Turning the gradient off restores other conditional styles.

To keep the cell background and text color, turn on **Gradient background** for a numeric measure, row or column field. Change **Display as** from **Cell background** to **Bubble**. **Bubble position** defaults to **Left of value**. Choose **Right of value** to move it. The same gradient colors and transparency apply to the bubble.

By default, only the color varies. Turn on **Scale bubble size by value** to increase the area with the absolute value. For example, 16,000 and −16,000 have equal sizes. Choose **Positive and negative** to distinguish them by color. Size uses one scale per field across loaded pages and years, even with separate color scales. Switching back to **Cell background** keeps the bubble settings.

Zeros, blanks and totals have no bubbles. High contrast and 100% transparency hide bubbles. If space is tight, widen the column to see the bubble beside the number.

## Color rules

Start with **Gradient background** off. It pauses other conditional styles for that field. Member and numeric color rules are available without a preview watermark.

**Color two sets of labels.** Open a row or column field such as State. Set **Member highlighting** to **Equals**, enter `California,Oregon` for **Member value to compare**, choose **Background** under **Apply color to**, then pick a pale blue swatch. For **Member rule 2**, choose **Equals**, enter `Texas,Florida` and choose a different swatch. To apply one color to several names, list them in the same rule. The rule colors the field's labels.

**Color a completion rate.** For a measure whose value 0.9 means 90%, choose **Percentage** under **Number format**. Set **Color rule 1** first. Under **Threshold units**, choose **Percent (90 = 90%)**. This unit applies to all the field's picker-based numeric rules. Choose **Background** for each rule and click **Matching background** to pick the colors.

| Control | Comparison | Threshold | Suggested background | Result |
|---|---|---|---|---|
| Color rule 1 | Greater than or equal to | 90 | Light green | 90% and above |
| Color rule 2 | Greater than or equal to | 80 | Light yellow | 80% to below 90% |
| Color rule 3 | Less than | 80 | Light red | Below 80% |

Rules run from top to bottom. The first match wins, so exactly 90% gets the first color. The comparison uses the original value before rounding. If you choose **Number** for the threshold units, enter 0.9 for 90%. **Between (inclusive)** includes both limits.

After choosing the first comparison, use **Number of member rules** or **Number of color rules** to display one to five rules. Three are available by default. Reducing the count pauses the extra rules. Choose **Off** to skip a rule. A numeric dimension can have both types of rules. A matching member rule takes precedence. Measures use numeric rules.

### Match several names

In **Fields and measure groups**, open a row or column dimension, set **Member highlighting** to **Contains**, enter `East,West` under **Member value to compare**, and choose the text or background color. **Equals** and **Contains** highlight a match on any listed value. **Does not equal** and **Does not contain** exclude all listed values. These four comparisons are case-sensitive and skip model blanks. **Is blank** and **Is not blank** need no input.

Separate values with English or Chinese commas. Enclose any single name containing commas in straight double quotes, such as `"ACME, Inc."`. Use `\"` for a literal double quote inside a quoted name. For more colors, select **Member rule 2** and choose another swatch.

### Optional advanced rules

For additional rules, enable **Advanced member rules** or **Advanced color rules**. Matrix Plus checks picker-based rules first, then reads the extra lines from top to bottom until a rule matches.

- **Additional member color rules** accepts one line per rule, such as `eq | North,South | #17653b | #e0f5e9`.
- **Color ranges** accepts `minimum | maximum | text color | background` with inclusive bounds. Leave a limit empty to keep that side open. Enter raw ratios here, so 90% is always 0.9 regardless of the picker threshold units.
- Enter at least one three- or six-digit hex color per line. If the field flags an invalid line, correct it to restore that set of text rules.

[Number formats](GUIDE.md#format-a-numeric-field) · [Sample data](examples.md) · [Home](README.md)
