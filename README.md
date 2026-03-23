# Movie Box Office Revenue Analysis

Multiple linear regression analysis of movie box office revenue using the IMDb Movies Dataset.

## Project Summary
This project examines which movie characteristics are associated with higher box office revenue. Using a cleaned movie dataset, the analysis models box office revenue as a function of IMDb rating, runtime, popularity, release year, genre, and certification.

### Research Question
Which movie characteristics (IMDb rating, runtime, genre, certification, and popularity) are associated with higher box office revenue?

## Key Findings
- The regression model explains about **60% of the variation** in log box office revenue.
- The overall model is **statistically significant**.
- Popularity (log votes) is one of the strongest positive predictors.
- Some genres and certifications are associated with higher or lower revenue outcomes.
- Diagnostic checks suggest the regression assumptions are reasonably satisfied.

## Repository Structure
```text
movie-box-office-revenue-analysis/
├── README.md
├── .gitignore
├── data/
│   └── movies_clean.csv
├── report/
│   ├── Final_Project_Report.Rmd
│   ├── Project_Report_D.pdf
│   └── Final_Project_Report.docx
└── slides/
    └── Final Project Presentation.pptx
```

## Files
- `data/movies_clean.csv` — cleaned dataset used in the analysis
- `report/Final_Project_Report.Rmd` — source analysis in R Markdown
- `report/Project_Report_D.pdf` — final PDF report
- `report/Final_Project_Report.docx` — Word version of the report
- `slides/Final Project Presentation.pptx` — final class presentation

## Reproducibility
To reproduce the report, open the R Markdown file in RStudio and make sure these packages are installed:

```r
install.packages(c("tidyverse", "stringr", "car", "broom", "knitr", "rmarkdown"))
```

Then knit the report.

### Important path note
If you move `Final_Project_Report.Rmd` into the `report/` folder, update the data import line from:

```r
movies <- read.csv("movies_clean.csv")
```

to:

```r
movies <- read.csv("../data/movies_clean.csv")
```

## Methods
- Data cleaning and preprocessing
- Exploratory data analysis
- Log transformation of skewed variables
- Multiple linear regression
- Model diagnostics and interpretation

## Course Context
Created for **COMP 4441 — Probability and Statistics**.

## Authors
- Samuel Morgan
- Debasis Pani

## Data Source
Rajugc. IMDb movies dataset based on genre. Kaggle.

## Notes
This repository is intended to show the full workflow for a class statistics project, including the cleaned data, analysis source file, written report, and presentation.
