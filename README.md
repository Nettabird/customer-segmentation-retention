# Customer Segmentation, Retention Modeling, and Marketing Allocation

## Summary

This project uses household transaction and demographic data from the dunnhumby *Complete Journey* data set (R package `completejourney`) to answer three business questions:

1.  What kinds of customers does the retailer have?
2.  Which customers are likely to return and purchase again?
3.  How should a \$1,000,000 marketing budget be allocated across those customers?

Methods:

- **Feature construction:** one row per household, built from January to September 2017 transactions (recency, frequency, monetary value, basket size, product breadth, demographics).
- **PCA:** summarizes correlated behavioral variables into a few interpretable dimensions.
- **K-means clustering:** groups similar households, which are then profiled and labeled as business segments.
- **Logistic regression:** predicts whether a household purchases again from October to December 2017.
- **Budget allocation:** combines segment value, predicted return, and growth potential into a \$1,000,000 plan.

Key findings:

- Households fall into four segments: VIP customers (38%), high-value large-basket shoppers (27%), growth customers (23%), and low-value occasional customers (13%). 

- Logistic regression predicts which households return (test ROC-AUC 0.93).

- The recommended budget:

  - The largest share (55%) goes to growth customers, whose spending has the most room to increase.

  - Highest-value segments (VIP and high-value large-basket customers) receive 35% of the budget (VIP 15%, high-value 20%).

  - 10% goes to lowest-value customers, who spend little and are least likely to return.

## Report

- Source: [report.qmd](report.qmd)
- Rendered report: [report.](report.html)[html](https://nettabird.github.io/customer-segmentation-retention/report.html) (GitHub Pages link)

## How to reproduce

1.  Install R packages:

    ``` r
    install.packages(c("completejourney", "tidyverse", "tidymodels", "factoextra"))
    ```

2.  Clone the repository and open it in RStudio.

3.  Render the report:

    ``` bash
    quarto render report.qmd
    ```

All analysis code is inside `report.qmd`. The data loads from the `completejourney` package, so no separate data files are needed.

## Repository structure

```         
.
├── README.md                  project summary and instructions
├── report.qmd                 Quarto report and all analysis code
├── report.html                rendered report
└── cust_data_proj.Rproj       RStudio project file
```

## Git workflow

All work is committed to the `main` branch. Each commit covers one completed report section (for example, "Add customer-level features" or "Add PCA"), so the history follows how the analysis was built.

## Use of AI

I used Claude (Anthropic) as a coding and troubleshooting assistant, and to define terms and explain the basics of business and marketing, which I then checked against proven sources. Claude also drafted the structure of the report and this README, and much of the written text, which I reviewed, selected from, and edited. All analysis decisions, including the choice of k, the segment labels, the cutoff and the budget allocation, are my own (refined through discussion with Claude). I reviewed and tested all code before using it.
