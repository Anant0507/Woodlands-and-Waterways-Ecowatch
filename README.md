# Haliburton Lake Water Quality Analysis & Dashboard

Analysis of water quality across **36 lakes** in the Haliburton region, Ontario (2023-2025), from raw monitoring files to an interactive Power BI dashboard that helps stakeholders see which lakes need attention and why.

Completed as part of the MSc Applied Modelling and Quantitative Methods program at Trent University, in collaboration with **U-Links** and the **Woodlands and Waterways Ecowatch (WWEW)**.

<table>
  <tr>
    <td align="center"><b>Overview</b></td>
    <td align="center"><b>Lake Scorecard for 2025</b></td>
    <td align="center"><b>Trend in Parameter by Year</b></td>
  </tr>
  <tr>
    <td><img src="powerbi/Overview.png" alt="Dashboard overview" width="100%"></td>
    <td><img src="powerbi/Lakescorecard-2025 condition.png" alt="Lake Scorecard" width="100%"></td>
    <td><img src="powerbi/Lakescorecard-YearlyLine.png" alt="Lake Scorecard" width="100%"></td>
  </tr>
  <tr>
    <td align="center"><b>Raw Data for Yearly Trend</b></td>
    <td align="center"><b>Water Quality Explorer</b></td>
    <td align="center"><b>Methodology</b></td>
  </tr>
  <tr>
    <td><img src="powerbi/Lakescorecard-rawdata.png" alt="Lake Scorecard" width="100%"></td>
    <td><img src="powerbi/WaterQualityExplorer.png" alt="Water Quality Explorer" width="100%"></td>
    <td><img src="powerbi/Methodology.png" alt="Methodology" width="100%"></td>
  </tr>
  
</table>

<!-- Add 2-3 screenshots exported from Report.pdf: Overview map, Lake Scorecard, Water Quality Explorer -->

## Key Findings

- **16 of 36 lakes (44%) were flagged** as having potential water quality concerns in 2025, based on WWEW guideline thresholds.
- **Secchi depth (water clarity) was the most frequently exceeded threshold (30.6% of lakes)**, followed by **ammonia (16.7%)** and **conductivity (5.6%)**. No lake exceeded thresholds for dissolved oxygen, nitrate, TKN or total phosphorus.
- **Head Lake had by far the highest risk score (0.73)**, driven almost entirely by ammonia (99% of its score), followed by Little Straggle (0.21), Stocking (0.10), Long (0.10) and Spruce (0.09).
- **Seasonal differences are statistically significant** (Kruskal-Wallis) for Secchi depth, ammonia, nitrate, dissolved oxygen and temperature. Effect sizes were small for Secchi depth, ammonia and dissolved oxygen, and moderate for nitrate and temperature.
- **No significant long-term trend** was detected after accounting for seasonality (Mann-Kendall / Seasonal Kendall), though with only three years of data the tests have limited power.
- **Impact:** stakeholders used the dashboard to identify at-risk lakes and the factors driving their risk, which supports planning for lake quality improvement in the coming year.

## Project Objectives

1. Assess water quality conditions across 36 lakes.
2. Identify lakes of concern using parameter-specific thresholds.
3. Examine seasonal variation in water quality measurements.
4. Investigate long-term trends while accounting for seasonality.
5. Build an interactive Power BI dashboard for exploring lake-level conditions.

## Data

| Dataset | Description | Records (after cleaning) |
|---|---|---|
| **Limnology** | Lab-based measurements: nutrients (ammonia, nitrate, total phosphorus, TKN), conductivity, water clarity (Secchi depth) | 313 |
| **DOTemps** | Dissolved oxygen and temperature readings at different depths | 9,281 |

The source data arrived as about **26 Excel files** (one per lake association), each with Limnology and DOTemps sheets and inconsistent column names and counts across files.

Study period: 2023-2025 | Coverage: 36 lakes

## Tools & Technologies

- **Python:** pandas, NumPy, SciPy, statsmodels, `scikit-posthocs` (Dunn's test), `pymannkendall` (Mann-Kendall), Matplotlib, Seaborn, regex (`re`)
- **Power BI:** Power Query, data modelling (star schema), DAX, drill-through reporting
- **Jupyter Notebook:** reproducible workflows

## Analytical Approach

### 1. Data Cleaning & Preparation (automated)
- A Python script merges all ~26 files in a single pass: it standardizes mismatched column names, drops unneeded columns, and combines the sheets.
- DOTemps column names such as `Jul232023_BOB_WQ_01_TEMP` were parsed with regex to extract date, lake name and measure type, then unpivoted into a tidy Date / Lake Name / DO / Temperature format.
- Missing nutrient values were imputed with the median of the same lake and same season.
- The script runs in about 10-15 seconds, replacing a manual process that would have taken more than a month.

### 2. Exploratory Data Analysis
- Examined parameter distributions across lakes and seasons.
- Evaluated data availability and coverage by lake, parameter and season.

### 3. Statistical Analysis
- **Mann-Kendall and Seasonal Kendall** tests for long-term trends (no significant trend found).
- **Kruskal-Wallis** test for differences across seasons, with effect sizes (eta squared).
- **Dunn's post-hoc test** for pairwise seasonal comparisons after significant Kruskal-Wallis results.

<img src="Poster and Report/Water Quality Bar Chart.png" alt="Water Quality Bar Chart" width="800">
*Scaled values for each parameter by season (winter, spring, fall), supporting the Dunn's test comparisons.*

### 4. Water Quality Risk Assessment
- 2025 lake-level median readings were compared against parameter-specific thresholds taken from past WWEW reports.
- Seven parameters have an established reference range and are scored: ammonia, nitrate, total phosphorus, TKN, conductivity, dissolved oxygen and Secchi depth. Temperature has no established reference, so it is shown but not scored.
- Each scored parameter has its own DAX measure that calculates the relative distance of the lake's median from the acceptable range. A reading within the range scores 0, and the logic handles whether higher, lower, or either side of a range is a concern:

  `deviation = distance outside the acceptable limit / that limit`

  *Example (Head Lake, 2025): ammonia 0.115 mg/L vs a limit of 0.019 gives (0.115 - 0.019) / 0.019 ≈ 5.05, and Secchi depth 2.85 m vs a 3 m lower limit gives (3 - 2.85) / 3 = 0.05.*
- The risk score is the average deviation across the 7 scored parameters (Head Lake: (5.05 + 0.05) / 7 ≈ 0.73), and lakes are ranked by it. Deviations are not capped, so an extreme exceedance can push a score above 1.
- **Risk Contribution** shows each parameter's share of a lake's total deviation (Head Lake: ammonia 99%, Secchi depth 1%), so users can see what is driving a score.

## Power BI Dashboard

| Page | Purpose |
|---|---|
| **Overview** | Map of all lakes with risk indicators. Right-click a lake to drill through to its scorecard. |
| **Lake Scorecard** | Individual lake conditions, parameter contributions to risk, and changes over the year. |
| **Water Quality Explorer** | Explore measurements by lake, parameter, season and year range. |
| **Data Quality & Methodology** | Data coverage, quality considerations and methods. |

**Data model:** a single Lake table connects both source sheets (removing repeated lake name, coordinates and association columns), climate conditions sit in a separate Climate table linked by a climate ID, and a Date table supports time analysis.

The full report is available as a PDF (`powerbi/Report.pdf`), and the interactive file is `powerbi/Report.pbix`.

## Repository Structure

```
Haliburton-Lake-Water-Quality-Analysis/
├── Poster and report/
│   ├── AMOD-5610-20-40 Final Report.docx
│   ├── Poster.png
|   ├── Overview.png
|   ├── QA_QC Logs DOTEMPS.docx
|   └── QA_QC Logs Limnology.docx
├── data/
│   ├── Cleaned_DOTemps.csv
│   └── Cleaned_Limnology.csv
├── notebooks/
│   ├── Cleaning_DOTemps.ipynb
│   ├── Cleaning_Limnology.ipynb
│   ├── Analysis_DOTemps.ipynb
│   └── Analysis_Limnology.ipynb
├── powerbi/
│   ├── Report.pbix
│   ├── Report.pdf
|   ├── Overview.png
|   ├── Lakescorecard-2025 condition.png
|   ├── Lakescorecard-YearlyLine.png
|   ├── Lakescorecard-rawdata.png
|   ├──Methodology.png
|   └── WaterQualityExplorer.png
└── README.md
```

## How to Run

1. Install the dependencies: `pip install pandas numpy scipy statsmodels scikit-posthocs pymannkendall matplotlib seaborn python-dateutil jupyter`
2. Run the cleaning notebooks first (`Cleaning_*.ipynb`), then the analysis notebooks (`Analysis_*.ipynb`).
3. Open `powerbi/Report.pbix` in Power BI Desktop to explore the dashboard.

## Limitations

- Data availability varies across lakes, parameters and seasons, and some lakes have limited winter or fall observations.
- Seasonal and trend comparisons are influenced by differences in sampling frequency and coverage, and the absence of a detected trend may partly reflect the short 2023-2025 record.
- Risk thresholds are analytical reference values taken from WWEW reports and do not replace formal environmental or regulatory assessments.

## Author

**Anant Patel**
MSc Applied Modelling and Quantitative Methods, Big Data Analytics, Trent University

[LinkedIn](https://linkedin.com/in/anant-patel-a88054266) | [GitHub](https://github.com/Anant0507/)

*Special thanks to the project stakeholders at U-Links and WWEW for their guidance and support.*
