# College-town home sales near campus

An interactive report about home prices, days on market, property taxes, and sales activity across 18 college-town cities and 11 campus areas. The report includes ten questions, two written insights, a filterable Explore view, and a Data & Methods section.

**Live website:** [chloe0927.github.io/campustown-home-sales](https://chloe0927.github.io/campustown-home-sales/)

## What you can explore

- Q1–Q6 compare city prices, city rankings, year-over-year campus-area medians, days on market, and property-tax burden.
- Q7–Q10 update from visitor-selected bedroom counts, price ranges, city and year, campus area, budget, and bedroom minimums.
- Explore combines valid-price filters, a city map, distance and home-feature filters, shareable filter links, area comparisons, monthly counts, and a sortable sales table.
- Insights explains a data-quality decision and the process of working with a coding agent.

Categorical charts order results from highest to lowest where appropriate, monthly charts remain chronological, and highlighted marks call attention to the values answering each question. The Macaron-inspired page supports light and dark modes and adapts to mobile screens.

## How it was built

The analysis and site were developed iteratively with OpenAI Codex. The questions were added in pairs, with results reviewed along the way; Codex also investigated and improved slow data loading. The published site is plain HTML, CSS, and JavaScript. It loads and parses the CSV once in the browser, then calculates the summaries and charts from those rows. Browser checks used Chromium and Playwright, with independent calculations from the source CSV for review. GitHub Actions publishes the repository root to GitHub Pages.

## Data and calculation notes

The site reads [`data/college_town_home_sales.csv`](data/college_town_home_sales.csv), which contains 35,442 completed-sale rows. A row is a sale identified by `listing_id`; rows are never removed because street addresses repeat. City means the `city` and `state` together, and campus area means the `university` value.

The default valid-price scope is $10,000–$5,000,000 inclusive. Q2 uses every row and sale price with no price rule. Q3 shows both the all-row mean rankings and the valid-price mean rankings. Q9 counts every row with a valid `sale_date`, regardless of price, and shows all twelve months. Other graded price analyses use the valid-price scope. Medians are used unless a question asks for a mean.

Days on market is `contract_date` minus `list_date`; rows missing either date are excluded from those calculations. Q4’s year comes from `sale_date`. Q6 includes valid-price rows where `tax_annual_amount` is greater than zero and less than 10% of the sale price. Q7 and Q8 use their selected inputs within the valid-price scope; Q10 applies inclusive budget and bedroom limits. For Explore, blank feature values are Unknown, not No. Its city map positions use each city’s median latitude and longitude because campus coordinates are not supplied in the dataset.

Missing values are excluded from calculations that require them, rather than treated as zero. The Explore view also requires a recorded `sale_date` for its year and monthly summaries. Full rules and the source citation are in the website’s Data & Methods section.

## Citation

College-town home sales dataset, version 1.0 (2026). University of Illinois-Deloitte Foundation Center for Business Emerging Technologies. Data collected March 2026. Source values are as reported by the collection source and have not been verified against county records.
