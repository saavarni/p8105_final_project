Paired t test: summer vs winter rat reports
================

``` r
library(tidyverse)
```

## Data

``` r
rats_df =
  read_csv(
    "data/nyc_rats_housing_sanitation_2025.csv",
    col_types = cols(zip = col_character(), month = col_date())
  )
```

## Summer and winter rates for each ZIP

``` r
season_df =
  rats_df |>
  mutate(season = case_when(
    lubridate::month(month) %in% c(6, 7, 8) ~ "summer",
    lubridate::month(month) %in% c(12, 1, 2) ~ "winter")) |>
  filter(!is.na(season)) |>
  group_by(borough, zip, season) |>
  summarize(rat = sum(n_rat), req = sum(n_311), .groups = "drop") |>
  mutate(rate = 10000 * rat / req) |>
  filter(req >= 100) |>
  select(borough, zip, season, rate) |>
  pivot_wider(names_from = season, values_from = rate) |>
  drop_na()

season_df |>
  summarize(
    n_zips = n(),
    mean_summer = mean(summer),
    mean_winter = mean(winter),
    mean_difference = mean(summer - winter)
  ) |>
  knitr::kable(digits = 1)
```

| n_zips | mean_summer | mean_winter | mean_difference |
|-------:|------------:|------------:|----------------:|
|    183 |        67.2 |        36.1 |            31.1 |

Each ZIP is compared with itself, so a paired t test is appropriate.
ZIPs with fewer than 100 requests in a season are excluded because their
rates are unstable.

## Paired t test

``` r
t.test(season_df$summer, season_df$winter, paired = TRUE)
```

    ## 
    ##  Paired t-test
    ## 
    ## data:  season_df$summer and season_df$winter
    ## t = 10.082, df = 182, p-value < 2.2e-16
    ## alternative hypothesis: true mean difference is not equal to 0
    ## 95 percent confidence interval:
    ##  25.02289 37.20091
    ## sample estimates:
    ## mean difference 
    ##         31.1119

## Interpretation

We used a paired t test because each ZIP code contributes both a summer
rate (June to August) and a winter rate (December to February), so the
two measurements are not independent. Testing the within ZIP differences
removes the variation that comes from some neighborhoods always
reporting more rats than others.

Across 183 ZIP codes, rat reports made up a larger share of 311 requests
in summer than in winter. The mean summer rate was 67.2 rat reports per
10,000 requests, compared with 36.1 in winter, a mean difference of 31.1
(95% CI: 25.0 to 37.2). This difference was statistically significant (t
= 10.08, df = 182, p \< 0.001), so we reject the null hypothesis that
the mean summer and winter rates are equal.

This agrees with the seasonal pattern in our exploratory plots, where
rat reports peaked in the summer months in all five boroughs. One
limitation is that the paired t test assumes the differences are roughly
normally distributed. With 183 ZIP codes the test is fairly robust to
this, but a Wilcoxon signed rank test could be used as a check.
