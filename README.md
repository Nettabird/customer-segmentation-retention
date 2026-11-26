# Customer Segmentation, Retention Modeling, and Marketing Allocation

Math 167R, Project 3

## Summary

This project uses household transaction and demographic data from the dunnhumby *Complete Journey* data set (R package `completejourney`) to answer three business questions:

1. What kinds of customers does the retailer have?
2. Which customers are likely to return and purchase again?
3. How should a \$1,000,000 marketing budget be allocated across those customers?

Methods:

- **Feature construction:** one row per household, built from January to September 2017 transactions (recency, frequency, monetary value, basket size, product breadth, demographics).
- **PCA:** summarizes correlated behavioral variables into a few interpretable dimensions.
- **K-means clustering:** groups similar households, which are then profiled and labeled as business segments.
- **Logistic regression:** predicts whether a household purchases again from October to December 2017.
- **Budget allocation:** combines segment value, predicted return, and growth potential into a \$1,000,000 plan.

**TODO** Key findings: *to be added.*

## Report

- Source: [report.qmd](report.qmd)
- Rendered report: [report.html](report.html) (download and open in a browser; GitHub shows HTML files as source code)

## How to reproduce

1. Install R packages:

   ```r
   install.packages(c("completejourney", "tidyverse", "tidymodels", "factoextra"))
   ```

2. Clone the repository and open it in RStudio.
3. Render the report:

   ```bash
   quarto render project3_report.qmd
   ```

All analysis code is inside `report.qmd`. The data loads from the `completejourney` package, so no separate data files are needed.

## Repository structure

```
.
├── README.md         project summary and instructions
├── report.qmd        Quarto report and all analysis code
├── report.html       rendered report
└── project3.Rproj    RStudio project file
```

## Git workflow

All work is committed to the `main` branch. Each commit covers one completed report section (for example, "Add customer-level features" or "Add PCA"), so the history follows how the analysis was built.

## Use of AI

**TODO** 
