[Matrix Plus](README.md) / [Format pane](GUIDE.md#format-pane-reference) / Fields and measure groups

# Choose a conditional format

Select Matrix Plus, open **Format visual → Visual → Fields and measure groups** and expand one field. For a measure such as Revenue, the choices apply to every year in the matrix.

## Find your field

Start with **Display label** and **Hide field**. For measures, use **Measure group** to [add a shared heading](GUIDE.md#fields-and-measure-groups). Set **Font**, **Horizontal alignment** and **Text color**, then choose a [Number format](GUIDE.md#format-a-numeric-field) if the field is numeric.

Follow the remaining settings in the order shown for your field.

| Field | Settings in pane order |
|---|---|
| Numeric measure in **Values** | [Color rule 1](#color-rules) → [Compare with zero](#compare-with-zero) → [Icon sets](#icon-sets) → [In-cell charts](#in-cell-charts) → [Gradient background](#gradients-and-bubbles) |
| Numeric field in **Rows** or **Columns** | [Gradient background](#gradients-and-bubbles) → [Member highlighting](#member-highlighting) → [Color rule 1](#color-rules) |
| Text field in **Rows** or **Columns** | [Member highlighting](#member-highlighting) · [Match several names](#match-several-names) |

**Missing a control?** Turn off **Gradient background** to restore rules and other conditional styles. Turning on **Icon sets** pauses sign comparisons and charts, but the number and its background can still use color rules. Turn off icons to restore the saved chart and sign settings. [About the preview strip](troubleshooting.md#premium-preview)

## Color rules

Use fixed thresholds when the same value should always receive the same color. [Gradients](#gradients-and-bubbles) are useful for comparing values within the loaded data.

For a completion rate stored as a fraction, set **Number format → Percentage**. Then follow these steps.

1. Set **Color rule 1** to **Greater than or equal to**. This reveals the threshold and color controls.
2. Under **Threshold units**, choose **Percent (90 = 90%)** and enter `90` in **Threshold**. In **Number** mode you would enter `0.9`. The units apply to all numeric rules set with the pickers for this field.
3. Under **Apply color to**, choose **Background** and pick a light green **Matching background**. Choose **Text** or **Text and background** to set **Matching text color**.
4. Leave **Number of color rules** at 3 and add the next two rules.

| Control | Comparison | Threshold | Suggested background | Result |
|---|---|---|---|---|
| Color rule 1 | Greater than or equal to | 90 | Light green | 90% and above |
| Color rule 2 | Greater than or equal to | 80 | Light yellow | 80% to below 90% |
| Color rule 3 | Less than | 80 | Light red | Below 80% |

The first match wins. Exactly 90% gets green because Matrix Plus compares the original, unrounded value with the first rule. **Between (inclusive)** uses **Threshold** as its lower limit and includes both endpoints. Set **Number of color rules** to 1–5. Reducing the count pauses the extra rules. Choose **Off** to skip one rule. [Optional advanced rules](#optional-advanced-rules)

## Compare with zero

Choose a **Compare with zero** preset for a numeric measure. For growth, try **Positive green, negative red · with symbols**. For costs, choose the opposite colors. Symbols give readers a second cue. For plain text next to a chart, choose **Off** and check any saved numeric color rules.

![The same growth values shown without formatting, with color only and with color and triangles](images/compare.png)

Follow **Aspen Lite** across all three columns. Its growth stays at −1.3%. The last column makes the decline visible even without color.

## Icon sets

Use one icon per value to show whether a target was met. On a numeric measure, turn on **Icon sets**.

| Setting | Example for an adoption rate |
|---|---|
| **Icon style** | Choose **Status** for a check, exclamation mark or cross. Other choices include **Traffic lights**, **Directional arrows**, **Triangles** and **Flags**. |
| **Icon position**, **Icon only**, **Icon size (px)** | Place the icon left or right of the number. **Icon only** hides the number and position control. Set the size from 8 to 32 px. |
| **Threshold units** | Choose **Percent (75 = 75%)** when the source stores 75% as 0.75. Choose **Number** to compare a raw score of 75 against 75. |
| **Upper comparison**, **Upper threshold**, **High icon color** | Start with **Greater than or equal to**, 75 and green. |
| **Lower comparison**, **Lower threshold**, **Middle icon color** | Use **Greater than or equal to**, 50 and amber. |
| **Low icon color** | Use red for values below 50%. |
| **Reverse order** | Swap the high and low icons and colors for measures where lower is better, such as return rate. |
| **Apply to totals** | Turn on to evaluate row and column subtotals and grand totals with the same thresholds. |

With the example settings, **75%** gets a check, **50%** gets an exclamation mark and **49.9%** gets a cross. The upper comparison runs first. Switch it to **Greater than** and 75% moves to the middle band. Keep the lower threshold at or below the upper one. Zero is evaluated normally and blanks have no icon.

![Status icons show a green check at 75.0% adoption, an amber exclamation mark at 61.8% and a red cross at 43.2%](images/renewals.png)

[Try this with renewal data](examples.md#renewal-status)

## In-cell charts

[Bars and lollipops](#bars-and-lollipops) · [Dots](#dots) · [Star ratings](#star-ratings)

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

![The same growth values are shown with Bar and Lollipop, each with Right labels at the tips and Left labels beside zero](images/labels.png)

The four columns show the same **YoY growth** values. Follow **Aspen Lite** (−1.3%) across the row. **Right** follows the mark to its left tip. **Left** keeps the number on the other side of the zero line. Turn off **Attach labels to chart** to align the numbers in a separate column on the selected side for both signs.

**Overlay** puts the number over a muted chart. **Hidden** keeps tooltips and accessible values. Zeros remain visible. Blanks have no mark.

| Setting | How to choose |
|---|---|
| **Bar thickness** or **Line width (px)** and **Marker size (px)** | For bars, set the percentage of row height. For lollipops, adjust the line and marker separately. |
| **Scale** | Choose **Across periods** for comparisons between years. Choose **Per column** to compare rows within each year. Filtering or loading more rows can change the range. Paging and collapsing groups preserve it. |
| **Zero axis** | For mixed signs, **Centered** gives each side equal space. **Proportional** gives more space to the side with the larger extreme. |
| **Chart colors** | Choose **Single color** or **Positive and negative**. Use the color pickers to distinguish gains and losses. |
| **Chart transparency** | 0% gives a solid mark. At 100%, numbers remain visible. |
| **Include row totals** | Turn on to chart row subtotals and grand totals and include them in the scale. A large total can make detail bars look shorter. |

Use [Auto column sizing](GUIDE.md#resize-columns) to leave room for the labels. A chart can move below its value in a narrow cell. If space is too tight, the number takes priority.

### Dots

Choose **Dot** to keep the number prominent. Set **Dot position** to **Left of value** or **Right of value**. Leave **Scale dot size by value** off for a fixed diameter, or turn it on to vary the area with the absolute value. **Dot size (px)** then sets the maximum diameter.

Choose **Chart colors** and enable **Gradient dots** to vary the shade. With **Single color**, try **Darker for lower values**. With two colors, use **Positive and negative limits** to compare magnitudes against separate limits or one absolute maximum. **Scale** appears when size or shade varies.

Zeros and blanks have no dot. For a similar effect on a numeric row or column label, use [Bubble](#gradients-and-bubbles).

![The same growth rates with fixed dots on the left, scaled dots on the right and scaled bubbles on the left](images/dots.png)

The first column keeps every dot the same size. The second varies dot size with the magnitude of the change. For the last column, switch to [Gradient background](#gradients-and-bubbles) and choose **Bubble**.

### Star ratings

1. Set **Maximum rating** to the raw score that earns every star. Use 5 for a score out of five, 100 for a score out of 100 and 1 for a percentage stored as a fraction.
2. Choose **Number of stars** (1–10), **Star size (px)** (8–32), **Filled color** and **Empty color**.
3. Leave **Partial stars** on for fractional fills. Turning it off rounds the graphic to the nearest whole star. The numeric score stays unchanged.
4. Set **Value position** to **Right**, **Left** or **Hidden**. Turn on **Apply to totals** to use the model's scores for row and column subtotals and grand totals.

![Product ratings with return flags, growth lollipops and partially filled stars for customer scores](images/ratings.png)

Find **Aspen Lite**. A rating of 3.4 out of 5 fills three stars and 40% of the fourth. A score of zero shows empty stars. A blank, negative or above-maximum score keeps the original cell display. Narrow columns and high contrast can restore the formatted number.

[Create a product leaderboard](examples.md#product-ratings)

## Gradients and bubbles

Turn on **Gradient background** for a numeric field.

1. Choose **Display as → Cell background** to fill the cell. Choose **Bubble** to keep the background and add a marker beside the value. Set **Bubble position** to the left or right and optionally enable **Scale bubble size by value**.
2. Under **Fill mode**, choose **Single color** and pick a **Fill color**, or choose **Positive and negative** and pick the two colors separately. With two colors, zero keeps its original background.
3. For measures, choose **Scale range** using the comparison below. For numeric row and column labels, the range comes from that field. With two colors on a numeric label, **Positive and negative limits** lets you share one absolute maximum or use separate limits.
4. Set **Transparency** from 0% for full color to 100% for the original background. In single-color mode, use **Darker for lower values** to reverse the shading.

| Scale range | Compare | What the strongest color means |
|---|---|---|
| **Across all columns** (default) | The same measure across all years and groups | An extreme for the entire measure |
| **Per column** | Each displayed column independently | An extreme within that column. Three years and three shipping methods produce nine scales. |

![Year-over-year growth for 2014 and 2015 with shared and independent color scales for the same values](images/gradients.png)

Each year shows the same **YoY %** twice with **Positive and negative** colors. Read the **Tianjin** row in the [orders example](examples.md#orders-by-year). Growth reached **200% in 2014** and **50% in 2015**. With **Across all columns**, the 2015 cell is lighter because 200% sets the positive limit. With **Per column**, both cells receive the strongest positive shade because Tianjin leads each year.

Both ranges use loaded detail rows across pages and exclude blanks and totals. Filtering or loading more rows can change the range. Paging and collapsing groups preserve it. In single-color mode, a column of identical values gets the middle shade when you choose **Per column**.

**Bubble size** uses one scale per field across loaded pages and years, even when color scales differ. Values of 16,000 and −16,000 have the same area. Use two colors to distinguish them. Zeros, blanks and totals have no bubbles.

## Member highlighting

Open a field in **Rows** or **Columns**. For numeric labels, turn off **Gradient background** first. A matching member rule takes priority over a numeric color rule.

**Color two sets of labels.** Open a row or column field such as State. Set **Member highlighting** to **Equals**, enter `California,Oregon` for **Member value to compare**, choose **Background** under **Apply color to**, then pick a pale blue swatch. For **Member rule 2**, choose **Equals**, enter `Texas,Florida` and choose a different swatch. To apply one color to several names, list them in the same rule. The rule colors the field's labels.

Use **Number of member rules** to choose one to five rules. Reducing the count pauses the extra rules. For numeric fields, [Color rule 1](#color-rules) follows member settings.

**Try two fields together.** In the [ratings example](examples.md#product-ratings), set Product to **Equals** and enter `Cascade Pro,Marina Plus`. Pick a pale blue background. For Gross margin, use [color rules](#color-rules) with Percent units. In order, set green for at least 35, amber for at least 30 and red for below 30.

![Two product names highlighted in blue. Marina Plus has a green 36.5% margin, Juniper One an amber 31.9% and Harbor Mini a red 29.8%.](images/rules.png)

### Match several names

In **Fields and measure groups**, open a row or column dimension, set **Member highlighting** to **Contains**, enter `East,West` under **Member value to compare**, and choose the text or background color. **Equals** and **Contains** highlight a match on any listed value. **Does not equal** and **Does not contain** exclude all listed values. These four comparisons are case-sensitive and skip model blanks. **Is blank** and **Is not blank** need no input.

Separate values with English or Chinese commas. Enclose any single name containing commas in straight double quotes, such as `"ACME, Inc."`. Use `\"` for a literal double quote inside a quoted name. For more colors, select **Member rule 2** and choose another swatch.

### Optional advanced rules

For additional rules, enable **Advanced member rules** or **Advanced color rules**. Matrix Plus checks picker-based rules first, then reads the extra lines from top to bottom until a rule matches.

- **Additional member color rules** accepts one line per rule, such as `eq | North,South | #17653b | #e0f5e9`.
- **Color ranges** accepts `minimum | maximum | text color | background` with inclusive bounds. Leave a limit empty to keep that side open. Enter raw ratios here, so 90% is always 0.9 regardless of the picker threshold units.
- Enter at least one three- or six-digit hex color per line. If the field flags an invalid line, correct it to restore that set of text rules.

[Number formats](GUIDE.md#format-a-numeric-field) · [Sample data](examples.md) · [Home](README.md)
