# Matrix Plus for Power BI

**[Format pane reference](GUIDE.md#format-pane-reference)** · [Quick start](#try-a-first-view) · [Read a report](reading.md) · [Sample files](examples.md) · [Troubleshooting](troubleshooting.md)

Use Matrix Plus to compare values, spot exceptions and explore groups of rows. In the sample below, **Aspen Lite** earned $253,300. Its lollipop points left because revenue fell 1.3%. The red flag marks a return rate above 5%.

![Eight products with revenue, year-over-year growth, return flags and five-star customer ratings](images/ratings.png)

[Recreate this table with Ratings.csv](examples.md#product-ratings) · [Learn about the preview strip](troubleshooting.md#premium-preview)

The screenshots show Matrix Plus running in a local test host with fictional data. Your Power BI theme and report settings may change how the table looks.

## Find a setting

Select Matrix Plus and open **Format visual → Visual**. Follow the cards in order or jump straight to a setting.

| Format pane card | What you can change |
|---|---|
| [Layout](GUIDE.md#layout-and-scrolling) | Row hierarchy, header filters, row numbers, frozen columns and widths |
| [Pagination](GUIDE.md#pagination) | Regular or Compact pager and where to change the page size |
| [Column headers](GUIDE.md#column-headers) | Header text, measure names and dividers |
| [Table body](GUIDE.md#table-body) | Gridlines, alternate row colors and blank values |
| [Totals style](GUIDE.md#totals-style) | Group headers, subtotal rows and grand totals |
| [Subtotals](GUIDE.md#subtotals) | Which levels show totals, where they appear and what to call them |
| [Fields and measure groups](GUIDE.md#fields-and-measure-groups) | Field labels, measure groups, number formats and [conditional formatting](formatting.md) |

## Try a first view

1. With Matrix Plus available in Power BI Desktop, [download Ratings.csv](samples/Ratings.csv?raw=true) and import it with **Get data → Text/CSV**.
2. Select Matrix Plus. Drag **Product** to **Rows** and **Revenue** to **Values**. Leave **Columns** empty.
3. Set Revenue to **Sum**. Look for **Cascade Pro** with a revenue of **528,400**. [Add the other columns](examples.md#product-ratings) when you're ready.

## Work with multiple levels

[Follow a store analysis](operations.md) from Region to State to Store. Read across Year, Quarter and Channel, then compare sales with margin in a second matrix.

![Two years of online and retail variances with separate subtotals for Illinois, Ohio and the Midwest](images/hierarchy.png)

## Where to start

| I want to… | Open |
|---|---|
| Get the full table back | [Clear filters](reading.md#restore-rows) |
| Find rows that grew one year and declined the next | [Filter two columns](reading.md#compare-two-years) |
| Show more rows or change pages | [Use the pager](reading.md#change-pages) |
| Set up my first report | [Add fields](GUIDE.md#first-matrix) |
| Keep labels visible and make columns fit | [Layout and widths](GUIDE.md#layout-and-scrolling) |
| Separate years or quarters | [Header dividers](GUIDE.md#style-header-dividers) |
| Add flags, stars, bars or a heat map | [Conditional formatting](formatting.md) |
| Check subtotals or a percentage | [Verify a total](examples.md#sales-and-targets) |

## Get help

[Search issues](https://github.com/luojiandan/matrix-plus-docs/issues) · [Report a bug](https://github.com/luojiandan/matrix-plus-docs/issues/new?template=bug_report.yml) · [Request a feature](https://github.com/luojiandan/matrix-plus-docs/issues/new?template=feature_request.yml) · [Privacy](PRIVACY.md)

Issues are public. Please use fictional examples and remove identifying details. Keep report files, private links and business data out of issue reports.
