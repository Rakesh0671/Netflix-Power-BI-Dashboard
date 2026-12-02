# Business Problem, Analysis & Insights

## 1. Business Problem

Netflix's catalogue contains different content formats, genres, ratings, countries, and release years. Reviewing these dimensions in raw tabular data can make it difficult to understand the overall catalogue mix, geographic coverage, and release patterns.

This dashboard provides an interactive view of the catalogue so users can explore these dimensions and compare trends over time.

## 2. Project Objectives

- Summarize the catalogue using high-level KPIs.
- Compare Movies and TV Shows.
- Explore content distribution by genre and rating.
- Review country-level content distribution.
- Analyze release-year trends.
- Compare the release patterns of Movies and TV Shows.
- Present annual growth indicators through DAX measures.

## 3. Questions Addressed

1. How many titles are represented in the dataset?
2. How is the catalogue split between Movies and TV Shows?
3. Which genres and ratings appear in the catalogue?
4. How are titles distributed across countries?
5. How does the number of titles vary by release year?
6. How do Movies and TV Shows compare across release years?
7. What do the latest-year and annual-growth indicators show?

## 4. Dashboard-Based Analysis

### Content Overview
The first page brings together catalogue KPIs, content-type composition, genre distribution, country-level counts, release-year trends, and rating distribution.

### Global Content Distribution
The second page focuses on country-level analysis through a table and filled map. It allows users to explore geographic distribution and apply release-year, content-type, and rating filters.

### Content Growth & Trends
The third page focuses on release-year patterns and growth indicators. It includes separate Movies and TV Shows trends, an overall content trend, YoY growth, average annual growth, and peak growth year.

## 5. Key Findings — Fill In After Validating the Report

Use the following prompts to record actual results from the PBIX:

- **Catalogue mix:** [Enter the Movie and TV Show counts or percentages shown in the report.]
- **Leading genres:** [Enter the top genres and their title counts.]
- **Country distribution:** [Enter the leading countries and explain how multi-country titles are counted.]
- **Release trends:** [Describe the years with the highest/lowest release counts.]
- **Growth:** [Enter the latest YoY growth, average annual growth, and peak growth year, including the selected filter context.]

Do not publish this section with bracketed prompts. Replace them with values checked in Power BI.

## 6. Business Value

The dashboard makes catalogue analysis easier by bringing multiple dimensions into one interactive report. It can help a viewer quickly compare content formats, explore geographic representation, inspect genre and rating variety, and understand release patterns.

## 7. Interpretation Cautions

- A title may be associated with more than one country or genre. Confirm the data preparation and counting logic before treating category totals as mutually exclusive.
- `release_year` is not necessarily the date a title was added to Netflix.
- Growth metrics are sensitive to the year range, missing years, and DAX definitions.
- All numerical claims should be validated against the report and its active filters.
