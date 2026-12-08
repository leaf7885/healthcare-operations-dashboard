# Healthcare Operations Intelligence

An interactive R Shiny portfolio project exploring simulated hospital encounters, 30-day readmission indicators, length of stay and encounter costs. Designed to demonstrate reproducible data preparation, reactive filtering, KPI reporting and visual analytics.

## Run locally

```r
install.packages(c('shiny','bslib','dplyr','ggplot2','scales'))
shiny::runApp()
```

Run from the repository directory. Filter by department, date and age-based risk segment; export the filtered records as CSV.

## Data and methodology

The app generates 10,000 synthetic encounters using a fixed random seed. Each row represents an encounter, not a unique patient. Readmission is a simulated binary indicator, and the rate is its mean across selected encounters. Costs are simulated US dollars. Age-based risk segments and the probability model are illustrative only, not clinically validated. There are no real patient records or empirical clinical findings. This is a demonstration, not a clinical decision tool.

## Technology

R, Shiny, bslib, dplyr, ggplot2 and scales.
