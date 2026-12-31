# Chocolate Ratings Dashboard

An interactive dashboard about 2,530 chocolate bar reviews, made in R for the MIS029 Data Visualization course.

**[Open the dashboard](https://mertefekurt.github.io/MIS029-Chocolate-Dashboard/)**

It looks at how expert ratings vary with cocoa percentage, manufacturer country, and bean origin, using histograms, box plots, and frequency tables.

## Build

You need R and Pandoc (included with RStudio). Install the packages in R:

```r
install.packages(c("rmarkdown", "flexdashboard", "tidyverse", "plotly", "DT", "knitr", "kableExtra", "scales"))
```

Then render the dashboard:

```bash
Rscript -e 'rmarkdown::render("MertEfeKurt_2307071061_Final.Rmd")'
```

## Files

- [chocolate.csv](chocolate.csv): the data
- [MertEfeKurt_2307071061_Final.Rmd](MertEfeKurt_2307071061_Final.Rmd): analysis and layout
- [docs/index.html](docs/index.html): the published page
