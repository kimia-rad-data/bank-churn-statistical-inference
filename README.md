# DATA 602 Project — Statistical Inference on Bank Customer Churn

Group coursework project for **DATA 602**, Master of Data Science and Analytics, University of Calgary, Fall 2026.

Using the same bank customer dataset (imported from Kaggle), this project applies statistical inference in R: summary statistics, normal probability plots and histograms, hypothesis tests (t-tests, proportion tests, and permutation tests) comparing churned vs. retained customers, and bootstrap confidence intervals.

## Contents

- `Data602_Project.Rmd` — Main project notebook: summary stats, categorical counts, normal probability plots, histograms, hypothesis testing code.
- `analysis/Hypothesis-Testing.Rmd` — T-tests and proportion tests comparing churned and non-churned customers.
- `analysis/Hypothesis-Testing-Plots.Rmd` — Plots supporting the hypothesis tests.
- `analysis/Bootstrap-Confidence-Intervals-and-Plots-v3.Rmd` — Bootstrap confidence intervals (final version) with plots.
- `analysis/bootstrap_confidence_intervals.csv` — Bootstrap confidence interval results.

## Tools

R / R Markdown, RKaggle.

*Group project — shared here as part of Kimia Rad's coursework portfolio.*

## Key Findings

- The bootstrap 95% confidence interval for the mean age difference between churned and retained customers was **6.28–9.32 years**: churned customers were on average roughly 6–9 years older.

## Data Source

[Bank Customer Churn dataset on Kaggle](https://www.kaggle.com/datasets/radheshyamkollipara/bank-customer-churn) (same dataset as the DATA 601 project).

## How to Run

1. Download `Customer-Churn-Records.csv` from the Kaggle dataset linked under Data Source.
2. In R, install the main packages used: `dplyr`, `ggplot2`, `tidyr`, `tibble`, `mosaic`, `knitr`, `rmarkdown`, and `RKaggle` (the notebooks also load a shared course package list; only the packages above are needed for the analysis itself).
3. Run `Data602_Project.Rmd` first, then the files in `analysis/` (hypothesis testing, plots, and the final bootstrap notebook). `analysis/bootstrap_confidence_intervals.csv` holds the final bootstrap results reported in the final report (e.g. Age 95% CI 6.28–9.32 years).

## Documentation

- [Project proposal](docs/Data-602-Project-Proposal.docx)
- [Final report](docs/Data-602-Project-Final-Report.docx)
- [Project presentation](docs/Data-602-Project-Presentation.pptx)

## My Contribution

This was a collaborative group project. My direct contribution included the bootstrap confidence intervals and plots analysis; I also contributed to the shared coding, statistical analysis, and interpretation across the project.

> Note: `Data602_Project.Rmd` loads a shared course package list (49 packages); only the main packages above are required for the analysis itself. Install any missing package if execution stops on a `library()` call.
