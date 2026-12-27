[Matrix Plus](README.md) / Privacy

# How Matrix Plus handles data

The welcome screen uses local sample data and graphics. Only when you activate a help link does the visual ask Power BI to open a fixed URL. Matrix Plus adds no report data, fields, filters or user information to the URL. The destination site's privacy policy applies when you visit the page.

Matrix Plus processes fields, hierarchies and measures supplied by Power BI inside the visual. Selections, sorting, tooltips, saved formatting and requests for additional rows use Power BI host services. The visual does not send report data to third parties, maintain accounts, track usage or store a persistent copy of business records. Report storage, sharing and native export follow Power BI and organizational settings.

Dimension filters send selected fields and member values to Power BI, which may save them in reports or bookmarks. Search terms and numeric column comparisons stay inside the visual. Matrix Plus asks the Power BI host for the current user's service plans for this visual. The license request contains no report fields or rows. The access decision stays in memory for the lifetime of the visual instance.

## Public support

GitHub issues and their attachments are public. Reproduce the problem with [sample data](examples.md) and check screenshots for names, report links and account details before posting.
