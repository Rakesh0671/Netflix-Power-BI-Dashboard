# DAX Measures

## Measures Referenced by the Report

The report visuals reference the following measure/indicator names:

| Measure / indicator | Report usage |
|---|---|
| `Total Contents` | Overall title count |
| `Movies` | Movie count |
| `TV Shows` | TV Show count |
| `Countries` | Country KPI |
| `Total Directors` | Director KPI |
| `Latest Release year` | Latest release-year KPI |
| `Latest Year Content` | Latest-year content card |
| `Latest YOY Growth` | Latest YoY growth card |
| `Average Annual Growth` | Average annual growth card |
| `Peak Growth Year` | Peak growth-year KPI |
| `YOY Growth` | Year-over-year growth visual |

## Add the Exact Measure Definitions

The PBIX report layout exposes the names and visual usage of these measures, but this document does not claim to reproduce their exact DAX formulas.

To document them accurately:

1. Open `Netflix_dashboard.pbix` in Power BI Desktop.
2. In the **Data** or **Model** pane, select each measure.
3. Copy its formula from the formula bar.
4. Paste the formula below and explain its business definition.
5. Validate the result against the dashboard before committing the documentation.

## Measure Documentation Template

Use this template for every measure:

```DAX
-- Measure name:
-- Business definition:
-- Assumptions / filter behavior:
Measure Name = 
    /* Paste the verified DAX expression here */
```

## Validation Checklist

- Confirm whether the measure counts rows, distinct titles, or nonblank values.
- Confirm how blank release years are handled.
- Confirm how multiple countries or genres per title are treated.
- Confirm whether YoY growth is calculated against the previous available year or the previous calendar year.
- Confirm how the first year in the series is handled.
- Confirm whether slicers affect each KPI as expected.
- Confirm the aggregation and formatting of percentage measures.
