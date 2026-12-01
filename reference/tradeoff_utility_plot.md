# Trade-off plot with iso-utility curves

Draws the publication version of the trade-off plot: incremental benefit
and risk (with confidence intervals) for each treatment, the
acceptability boundaries MAB\\\_0\\ and MAR\\\_{max}\\, the trade-off
curve (TC), and dashed iso-utility curves that rank acceptable
treatments.

## Usage

``` r
tradeoff_utility_plot(
  data,
  benefit,
  risk,
  mab,
  mar,
  tc_benefit,
  tc_risk,
  utility_levels = c(0.1, 0.2, 0.3),
  x_limits = c(0, 0.5),
  y_limits = c(0, 0.5),
  filter = "None",
  category = "All",
  ci = TRUE,
  cl = 0.95,
  chartcolors = colfun()$fig7_colors,
  x_label = paste("Incremental", benefit),
  y_label = paste("Incremental", risk),
  label_treatments = TRUE,
  show_direction = TRUE,
  base_font_size = 9
)
```

## Arguments

- data:

  (`data.frame`) effects table, as used by
  [`generate_tradeoff_plot()`](https://br-visualization.github.io/value-judgement-clinical-evidence/reference/generate_tradeoff_plot.md).

- benefit, risk:

  (`character`) benefit and risk outcomes to plot.

- mab:

  (`numeric`) minimum acceptable benefit at zero incremental risk
  (MAB\\\_0\\).

- mar:

  (`numeric`) maximum acceptable risk at the maximum benefit evaluated
  (MAR\\\_{max}\\).

- tc_benefit, tc_risk:

  (`numeric`) points defining the trade-off curve, from MAB\\\_0\\ to
  MAR\\\_{max}\\. Linear interpolation is used between points.

- utility_levels:

  (`numeric`) utilities at which to draw iso-utility curves. Use `NULL`
  to omit them.

- x_limits, y_limits:

  (`numeric(2)`) axis limits.

- filter, category:

  (`character`) subgroup filter, as in
  [`generate_tradeoff_plot()`](https://br-visualization.github.io/value-judgement-clinical-evidence/reference/generate_tradeoff_plot.md).

- ci:

  (`logical`) draw confidence intervals.

- cl:

  (`numeric`) confidence level.

- chartcolors:

  (`character`) one colour per treatment.

- x_label, y_label:

  (`character`) axis titles. Default to "Incremental " and "Incremental
  ".

- label_treatments:

  (`logical`) label each treatment with its utility.

- show_direction:

  (`logical`) add the "Higher utility" arrow.

- base_font_size:

  (`numeric`) base font size in points.

## Value

A ggplot object. The treatment utilities are attached as the
`"utilities"` attribute.

## Details

Utility is measured as the vertical distance below the trade-off curve,
\\U = TC(\Delta B) - \Delta R\\, where \\TC(\Delta B)\\ is the largest
acceptable incremental risk at incremental benefit \\\Delta B\\ and
\\\Delta R\\ is the observed incremental risk. The trade-off curve is
therefore \\U = 0\\, and each iso-utility curve is the trade-off curve
shifted down by a constant amount. Each treatment is labelled with its
\\U\\.

## Examples

``` r
et <- effects_table[effects_table$Outcome %in%
  c("Primary Efficacy", "Recurring AE"), ]
tradeoff_utility_plot(
  et,
  benefit = "Primary Efficacy", risk = "Recurring AE",
  mab = 0.05, mar = 0.45,
  tc_benefit = c(0.05, 0.1, 0.15, 0.2, 0.25, 0.3, 0.35, 0.4, 0.45),
  tc_risk = c(0.09, 0.17, 0.24, 0.3, 0.35, 0.39, 0.42, 0.44, 0.45)
)
```
