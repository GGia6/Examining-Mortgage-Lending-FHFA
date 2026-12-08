# Examining-Mortgage-Lending-FHFA
D# Mortgage Lending Risk & Equity Analysis

## Project Overview

This project examines differences in borrower financial profiles across racial and ethnic groups within the conventional mortgage lending market. Using 2025 mortgage loan acquisition data from **Fannie Mae and Freddie Mac**, the analysis explores differences in borrower income relative to area median family income, debt-to-income (DTI) ratios, and loan-to-value (LTV) ratios.

The goal is to identify and compare patterns in borrower financial burden and mortgage leverage, while evaluating whether observed differences are consistent across the two mortgage enterprises.

## Research Questions

- How do borrower income ratios differ across racial and ethnic groups?
- Are there differences in debt-to-income (DTI) distributions across groups?
- How do loan-to-value (LTV) ratios vary across racial and ethnic groups?
- Are observed patterns consistent between Fannie Mae and Freddie Mac?

## Data

The analysis uses Federal Housing and Finance Agency's (FHFA) 2025 conventional mortgage loan acquisition data from:

- **Fannie Mae:** Enterprise-backed conventional mortgage data.
- **Freddie Mac:** Enterprise-backed conventional mortgage data.

The datasets are analyzed separately to compare patterns across the two enterprises.

## Statistical Methods

The project uses exploratory data analysis and several statistical techniques:

- **Exploratory Data Analysis (EDA):** Examining distributions, summary statistics, and group-level patterns.
- **Data Transformation:** Applying logarithmic transformations to address skewness and improve distributional behavior.
- **Analysis of Variance (ANOVA):** Evaluating differences in LTV and income ratios across racial and ethnic groups.
- **Tukey HSD:** Conducting pairwise group comparisons.
- **Median Polish:** Examining differences in DTI distributions across groups.
- **Bootstrap Confidence Intervals:** Assessing the variability and robustness of income ratio median differences.
- **Residual Analysis:** Evaluating patterns and deviations following statistical modeling.

## Tools & Technologies

- R
- R Markdown
- Statistical Analysis
- Data Visualization
- Data Cleaning and Transformation

## Repository Structure

```text
Mortgage-Lending-Analysis/
│
├── R Code/
│   └── R scripts and analysis code
│
└── README.md
```

**Final Report:** The complete PDF report is available under the repository's **Releases** section. Due to its large file size, it is published as a release asset rather than stored directly in the repository.

## Key Takeaways

This project provides a comparative statistical examination of borrower financial characteristics across racial and ethnic groups in the conventional mortgage market. By analyzing Fannie Mae and Freddie Mac separately, the project explores whether observed patterns in income ratios, DTI, and LTV are consistent across the two enterprises.

The findings are exploratory and descriptive, showing that minorities in this population sit in higher-risk positions than White borrowers. Observed group differences should not be interpreted as evidence of causation or, on their own, as proof of discriminatory lending practices.

## Author

**Gianna Gatling**  
Statistics | Data Analytics | Financial Analytics
