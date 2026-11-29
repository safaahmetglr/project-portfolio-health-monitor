# Project Portfolio Health Monitor

A Power BI report that looks at the UK Government Major Projects Portfolio from a PMO analyst's point of view: how many projects are at risk, which departments carry that risk, and where forecast spend differs from the baseline.

![Executive Overview](screenshots/01-executive-overview.png)

## Business problem

A portfolio management office (PMO) that oversees a large set of government projects needs one place to see where the portfolio stands. The information is spread across departments, delivery confidence ratings come from two different sources, and financial data is missing for some projects. That makes it hard to see where attention is needed.

This report brings these pieces together so the office can look at the portfolio from different angles. Depending on the question, it can show how delivery confidence is distributed, which departments hold most of the red projects, how much of the portfolio has financial data, or how forecast spend compares with the baseline budget overall, by department and for individual projects.

## Data source

NISTA Major Projects Annual Report 2025–26 (189 projects, data as reported on 31 March 2026). The CSV is in `data/raw/`. Source, licence and attribution are in [DATA_SOURCES.md](DATA_SOURCES.md).

## Data preparation

Done in Power Query, in the `Projects` table:

- The CSV is read from the `DataFolder` parameter, so no personal file path is stored in the report.
- Baseline, forecast, variance and whole life cost are parsed with the en-GB locale. Values that cannot be read become blank, not zero.
- `RiskStatus` is the IPA delivery confidence rating when it is RED, AMBER or GREEN. If not, the SRO rating is used. If neither is valid, the project is `NOT RATED`. `AssessmentSource` records which one was used.
- `BudgetVariance` is forecast minus baseline, so a positive value is a forecast overrun and a negative value is an underspend. `BudgetVariancePct` divides that by the baseline.
- Budget and forecast totals only include projects that have both values, so the two totals are always comparable.

## Dashboard

Three pages, each with Department and Risk Status filters:

- **Executive Overview:** total projects, red projects, red project rate, financial data coverage, delivery confidence split, and risk by department.
- **Financial Performance:** total baseline and forecast, net variance, baseline vs forecast by department, and the ten largest forecast overruns and underspends.
- **Project Explorer:** one table with every project, its rating, baseline, forecast and variance.

All money values are in £m, in 2024/25 real prices.

![Financial Performance](screenshots/02-financial-performance.png)
![Project Explorer](screenshots/03-project-explorer.png)

## Key findings

All figures come from the CSV and match the report.

- 189 projects. 109 are AMBER (57.7%), 34 are RED (18.0%), 29 are GREEN (15.3%) and 17 are not rated (9.0%).
- MOD has the most projects (44) and the most red projects (16). DfT has the next highest red count (4).
- 144 projects (76.2%) report both a baseline and a forecast. For these, the baseline is £43,575.2m and the forecast is £40,096.6m, a net difference of −£3,478.6m (−8.0%).
- Of those 144, 30 forecast above baseline, 96 below and 18 equal.
- The largest forecast overrun is the Future Border and Immigration System Programme (+£193.4m). The largest underspend is Emergency Services Mobile Communications (−£510.7m).

## Tools used

Power BI Desktop (Power BI Project format, PBIR report and TMDL model), Power Query, DAX.

## Limitations

- One annual snapshot, so the report shows no trend over time.
- The financial figures are in-year baseline and forecast. The forecast is not actual spend.
- 45 projects have no baseline or forecast and are left out of the financial totals. They are still counted in the project and risk figures.
- Delivery confidence mixes two sources (IPA for 81 projects, SRO for 91). The ratings are not directly comparable between the two.
- The department chart uses the abbreviations from the source data.

## How to open the report

1. Clone or download this repository.
2. Open `reports/ProjectPortfolioHealthMonitor.pbip` in a recent version of Power BI Desktop.
3. Go to Home → Transform data → Edit parameters. Set `DataFolder` to the full path of the `data/raw` folder on your computer, then click OK.
4. Click Refresh.

If the visuals are blank after opening, step 3 and 4 are the usual fix.

## Template attribution and licensing

The page layout was inspired by the Corporate Spend sample report in Microsoft's [powerbi-desktop-samples](https://github.com/microsoft/powerbi-desktop-samples) repository and by the Microsoft [Project Power BI templates](https://github.com/OfficeDev/Project-Power-BI-Templates). Both are published under the MIT licence. No files, data, logos or branding from those templates are included here. The report, theme and model were built for this project.

The data is © Crown copyright and used under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/).
