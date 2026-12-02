# Netflix Data Analysis Dashboard | Power BI

An interactive, three-page Power BI dashboard built to explore Netflix's content library, geographic distribution, and release trends.

## Project Overview

This project uses Power BI to analyze Netflix content across content type, genre, country, rating, and release year. The report combines summary cards, charts, a country table, a filled map, and DAX-based growth indicators to support interactive exploration.

## Dashboard Pages

### 1. Content Overview
- KPI cards: Total Contents, Movies, TV Shows, Countries, and Total Directors.
- Content-type split using a donut chart.
- Genre analysis using a bar chart.
- Country-level content table.
- Release-year trend line chart.
- Content distribution by rating.

### 2. Global Content Distribution
- Summary KPI cards for the content library.
- Country-wise content table.
- Filled map to explore the geographic distribution of titles.
- Interactive filters for release year, content type, and rating.

### 3. Content Growth & Trends
- Latest release year and latest-year content indicators.
- Latest YoY growth, average annual growth, and peak growth year indicators.
- Year-wise trend analysis for Movies and TV Shows.
- Overall content trend and YoY growth comparison.
- Country-wise content comparison.
- Interactive filters for release year, country, content type, and rating.

## Business Problem

A large content catalogue can be difficult to evaluate using raw records alone. The objective of this dashboard is to organize the catalogue into clear views that help users explore:

- How the catalogue is distributed between Movies and TV Shows.
- Which genres, ratings, and countries are represented.
- How releases vary over time.
- How the Movies and TV Shows release patterns compare.
- How annual content growth changes over time.

## Key Analysis & Findings

The report is designed to support the following analysis:

1. **Catalogue mix:** Compare Movies and TV Shows and explore genre and rating distributions.
2. **Geographic coverage:** Examine title counts by country using a table and filled map.
3. **Release trends:** Track content by release year and compare Movies with TV Shows.
4. **Growth indicators:** Review latest-year content, YoY growth, average annual growth, and peak growth year.

> Note: Add specific numerical findings (such as the leading country, top genre, percentages, or growth rates) only after confirming the values in your own Power BI report. This repository intentionally avoids unverified figures.

## Tools & Technologies

- **Power BI Desktop** — report development and interactive visualizations
- **DAX** — measures and growth indicators
- **Power Query** — data preparation, if used in your workflow
- **Data visualization & exploratory analysis** — catalogue, geography, and time trends

## Data Fields Used in the Report

The report visuals reference these fields:

| Field | Analysis use |
|---|---|
| `Content Type` | Movies vs. TV Shows |
| `Genre` | Genre distribution |
| `Country` | Geographic distribution |
| `release_year` | Release trends and growth analysis |
| `rating` | Content rating distribution |
| Directors / director information | Director KPI |

The exact source dataset, source URL, licence, and any cleaning steps should be documented here once confirmed. Do not upload a dataset unless you have permission to redistribute it.

## DAX Measures Referenced

The report contains measures/indicators with these names:

- `Total Contents`
- `Movies`
- `TV Shows`
- `Countries`
- `Total Directors`
- `Latest Release year`
- `Latest Year Content`
- `Latest YOY Growth`
- `Average Annual Growth`
- `Peak Growth Year`
- `YOY Growth`

For the exact DAX definitions, open the model in Power BI Desktop and copy the measure expressions into [`docs/dax-measures.md`](docs/dax-measures.md). The measure names above are taken from the report visuals; formula definitions are not reproduced here because they have not been independently verified.

## Repository Structure

```text
netflix-powerbi-dashboard/
├── README.md
├── Netflix_dashboard.pbix
├── docs/
│   ├── business-problem-and-insights.md
│   ├── dashboard-guide.md
│   └── dax-measures.md
├── screenshots/
│   └── README.md
└── .gitignore
```

## How to Use

1. Download or clone this repository.
2. Open `Netflix_dashboard.pbix` using Power BI Desktop.
3. Refresh the data if the report prompts for a source path or credentials.
4. If prompted, update the source location in **Transform data → Data source settings**.
5. Use the slicers to filter by release year, country, content type, and rating.
6. Select chart elements to cross-filter other visuals where interactions are enabled.

## Screenshots

Add clear screenshots of each report page to the `screenshots/` folder and embed them below. Suggested filenames:

- `dashboard-1-content-overview.png`
- `dashboard-2-global-distribution.png`
- `dashboard-3-content-growth.png`

Example:

```markdown
![Content Overview](screenshots/dashboard-1-content-overview.png)
```

## Limitations & Notes

- Results depend on the source dataset and the selected filters.
- A country field may contain multiple countries for a single title; confirm how it was cleaned or split before interpreting country totals.
- Release year represents the title's release year in the source data; it should not automatically be treated as the date the title was added to Netflix.
- Growth calculations depend on the measure definitions and the years included in the model.
- The report's exact numerical results should be read from the PBIX after applying the required filters.

## Future Improvements

- Add a documented data-cleaning workflow and data-quality checks.
- Add a source-data citation and licence details.
- Document the exact DAX expressions and business definitions.
- Add tooltips and drill-through pages for title-level exploration.
- Add validated KPI values and concise, evidence-based insights.

## Author

**Your Name**  
Data Analyst | Power BI | SQL | Excel | Python

Update this section with your LinkedIn and portfolio links.

---

If you find this project useful, feel free to ⭐ the repository.
