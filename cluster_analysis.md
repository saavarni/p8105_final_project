Cluster analysis of NYC ZIP codes
================

``` r
library(tidyverse)
library(dendextend)

knitr::opts_chunk$set(
  message = FALSE,
  warning = FALSE,
  dpi = 300,
  fig.align = "center"
)

cluster_colors = c(
  "1" = "#D1495B",
  "2" = "#00798C",
  "3" = "#EDAE49",
  "4" = "#30638E"
)

theme_set(
  theme_minimal(base_size = 13) +
    theme(
      plot.title = element_text(face = "bold", size = 16),
      plot.subtitle = element_text(color = "grey35"),
      plot.caption = element_text(color = "grey50", size = 9),
      panel.grid.minor = element_blank(),
      legend.position = "bottom"
    )
)
```

## Data

``` r
rats_df =
  read_csv(
    "data/nyc_rats_housing_sanitation_2025.csv",
    col_types = cols(zip = col_character(), month = col_date())
  )
```

## ZIP level rates for 2025

``` r
zip_df =
  rats_df |>
  group_by(borough, zip) |>
  summarize(
    n_311 = sum(n_311),
    n_rat = sum(n_rat),
    sanitation = sum(illegal_dumping + missed_collection + dumpster_complaints),
    housing = sum(n_hpd_nonpest),
    n_initial = sum(n_initial),
    n_positive = sum(n_positive),
    .groups = "drop"
  ) |>
  filter(n_311 >= 500, n_initial >= 20) |>
  mutate(
    rat_per_10000 = 10000 * n_rat / n_311,
    sanitation_per_10000 = 10000 * sanitation / n_311,
    housing_per_10000 = 10000 * housing / n_311,
    pct_positive = 100 * n_positive / n_initial
  )
```

ZIPs with fewer than 500 total 311 requests or fewer than 20 initial
inspections in 2025 are excluded because their rates are unstable. This
leaves 163 ZIP codes.

## Hierarchical clustering

``` r
cluster_vars =
  zip_df |>
  select(rat_per_10000, sanitation_per_10000, housing_per_10000, pct_positive) |>
  scale()

rownames(cluster_vars) = zip_df$zip

hc = hclust(dist(cluster_vars), method = "ward.D2")

zip_df =
  zip_df |>
  mutate(cluster = factor(cutree(hc, k = 4)))
```

The four variables are standardized so that each contributes equally to
the distance between ZIPs. Ward’s method joins the ZIPs whose merger
adds the least within cluster variation, and the tree is cut into four
clusters.

``` r
dend_order = cutree(hc, k = 4)[order.dendrogram(as.dendrogram(hc))]
branch_colors = unname(cluster_colors[as.character(unique(dend_order))])

dend =
  as.dendrogram(hc) |>
  color_branches(k = 4, col = branch_colors) |>
  set("branches_lwd", 0.8) |>
  set("labels", rep("", nobs(as.dendrogram(hc))))

dend_gg = as.ggdend(dend)

cluster_labels =
  tibble(x = seq_along(dend_order), cluster = as.character(dend_order)) |>
  group_by(cluster) |>
  summarize(x = mean(x), n = n()) |>
  mutate(label = paste0("Cluster ", cluster, "\n", n, " ZIPs"))

ggplot(dend_gg, labels = FALSE) +
  geom_label(
    data = cluster_labels,
    aes(x = x, y = -1.2, label = label, fill = cluster),
    color = "white", fontface = "bold", size = 4,
    label.size = 0, inherit.aes = FALSE
  ) +
  scale_fill_manual(values = cluster_colors, guide = "none") +
  scale_y_continuous(expand = expansion(mult = c(0.08, 0.02))) +
  labs(
    title = "NYC ZIP codes fall into four rat and sanitation profiles",
    subtitle = "Hierarchical clustering (Ward's method) on standardized 2025 rates",
    caption = "Data: NYC 311, HPD violations and DOHMH rodent inspections, 2025"
  ) +
  theme_void(base_size = 13) +
  theme(
    plot.title = element_text(face = "bold", size = 16),
    plot.subtitle = element_text(color = "grey35"),
    plot.caption = element_text(color = "grey50", size = 9),
    plot.margin = margin(10, 10, 10, 10)
  )
```

<img src="cluster_analysis_files/figure-gfm/dendrogram-1.png" alt="" style="display: block; margin: auto;" />

## What makes each cluster different

``` r
profile_df =
  as_tibble(cluster_vars) |>
  mutate(cluster = zip_df$cluster) |>
  group_by(cluster) |>
  summarize(across(everything(), mean)) |>
  pivot_longer(-cluster, names_to = "variable", values_to = "z") |>
  mutate(variable = recode(variable,
    rat_per_10000 = "Rat reports\nper 10,000 requests",
    sanitation_per_10000 = "Sanitation complaints\nper 10,000 requests",
    housing_per_10000 = "Housing violations\nper 10,000 requests",
    pct_positive = "Inspections\nfinding rats (%)"))

profile_df |>
  ggplot(aes(x = variable, y = fct_rev(cluster), fill = z)) +
  geom_tile(color = "white", linewidth = 1.5) +
  geom_text(aes(label = sprintf("%.1f", z)), size = 4.5, fontface = "bold") +
  scale_fill_gradient2(low = "#30638E", mid = "white", high = "#D1495B", midpoint = 0) +
  labs(
    title = "Cluster profiles",
    subtitle = "Average standardized value (0 = average ZIP)",
    x = NULL, y = "Cluster", fill = "z score"
  ) +
  theme(panel.grid = element_blank(), legend.key.width = unit(1.5, "cm"))
```

<img src="cluster_analysis_files/figure-gfm/profile-heatmap-1.png" alt="" style="display: block; margin: auto;" />

``` r
zip_df |>
  group_by(cluster) |>
  summarize(
    n_zips = n(),
    across(c(rat_per_10000, sanitation_per_10000,
             housing_per_10000, pct_positive), mean)
  ) |>
  knitr::kable(
    digits = 1,
    col.names = c("Cluster", "ZIPs", "Rat reports per 10k",
                  "Sanitation per 10k", "Housing violations per 10k",
                  "% inspections positive")
  )
```

| Cluster | ZIPs | Rat reports per 10k | Sanitation per 10k | Housing violations per 10k | % inspections positive |
|:---|---:|---:|---:|---:|---:|
| 1 | 36 | 69.3 | 133.2 | 3715.3 | 22.6 |
| 2 | 71 | 43.2 | 242.3 | 1045.5 | 16.3 |
| 3 | 29 | 87.6 | 250.0 | 1217.3 | 43.9 |
| 4 | 27 | 33.6 | 558.1 | 805.1 | 6.3 |

## Where the clusters are

``` r
zip_df |>
  count(borough, cluster) |>
  mutate(borough = str_to_title(borough)) |>
  ggplot(aes(x = n, y = fct_rev(borough), fill = cluster)) +
  geom_col(width = 0.7) +
  scale_fill_manual(values = cluster_colors) +
  labs(
    title = "Cluster membership by borough",
    x = "Number of ZIP codes", y = NULL, fill = "Cluster"
  ) +
  theme(panel.grid.major.y = element_blank())
```

<img src="cluster_analysis_files/figure-gfm/borough-bar-1.png" alt="" style="display: block; margin: auto;" />

``` r
pca = prcomp(cluster_vars)
var_explained = round(100 * summary(pca)$importance[2, 1:2], 1)

as_tibble(pca$x[, 1:2]) |>
  mutate(cluster = zip_df$cluster) |>
  ggplot(aes(x = PC1, y = PC2, color = cluster, fill = cluster)) +
  stat_ellipse(geom = "polygon", alpha = 0.12, level = 0.9, color = NA) +
  geom_point(size = 2.4, alpha = 0.85) +
  scale_color_manual(values = cluster_colors) +
  scale_fill_manual(values = cluster_colors) +
  labs(
    title = "Each cluster occupies its own region",
    subtitle = "ZIP codes projected onto the first two principal components",
    x = paste0("PC1 (", var_explained[1], "% of variance)"),
    y = paste0("PC2 (", var_explained[2], "% of variance)"),
    color = "Cluster", fill = "Cluster"
  )
```

<img src="cluster_analysis_files/figure-gfm/pca-plot-1.png" alt="" style="display: block; margin: auto;" />

## Interpretation

Hierarchical clustering grouped the 163 ZIP codes into four distinct
profiles. Cluster 1 (36 ZIPs, mostly in the Bronx and Manhattan) stands
out for very high housing violations, about 3,700 per 10,000 requests,
with above average rat reports. Cluster 2 (71 ZIPs) is the typical group
and sits near the citywide average on every measure. Cluster 3 (29 ZIPs,
spread across Brooklyn, Manhattan and Queens) is the rat hot spot group,
with the most rat reports (87.6 per 10,000 requests) and 43.9% of
inspections finding rat activity. Cluster 4 (27 ZIPs, including all of
Staten Island and much of eastern Queens) has the most sanitation
complaints but the fewest rats, with only 6.3% of inspections positive.

These profiles suggest that sanitation complaints alone do not predict
rat activity. The ZIPs with the most dumping and missed collection
complaints actually had the lowest rat burden, possibly because these
lower density areas report sanitation problems more often. In contrast,
high rat activity appeared both alongside poor housing conditions
(Cluster 1) and independently of them (Cluster 3). The PCA plot shows
that the clusters occupy distinct regions, although Clusters 1 and 3
overlap somewhat. Because clustering is exploratory, these groups
describe patterns in the data rather than causal relationships.
