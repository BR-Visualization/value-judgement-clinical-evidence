# Cumulative excess incidence plot with acceptability thresholds

Publication version of the cumulative excess plot. For one benefit and
one risk, the cumulative incidence in each arm is calculated with a
fixed denominator of all randomized patients, so patients who withdraw
without the event count as event-free for the rest of follow-up. Each
curve is the difference in cumulative incidence (active minus control)
in percentage points. Shaded bands are pointwise Wald confidence
intervals for that difference. The minimum acceptable benefit
(MAB\\\_0\\) and maximum acceptable risk (MAR\\\_{max}\\) are drawn on
the same scale. The benefit curve is grey until it first reaches
MAB\\\_0\\. A table of the number of patients remaining and the
cumulative number with each event is shown beneath the plot.

## Usage

``` r
cumexcess_incidence_plot(
  data,
  mab,
  mar,
  n_randomized = NULL,
  visits = 6,
  smooth = TRUE,
  conf_level = 0.95,
  ben_name = "Primary efficacy",
  risk_name = "AESI",
  fig_colors = colfun()$fig13_colors,
  base_font_size = 9
)
```

## Arguments

- data:

  A data frame in the format of
  [cumexcess](https://br-visualization.github.io/value-judgement-clinical-evidence/reference/cumexcess.md)
  with columns `effect` (arm name), `eff_code` (1 = active, 0 =
  control), `outcome` ("Benefit" or "Risk"), `eventtime`, `n`
  (cumulative number of patients with the event in that arm), `subjects`
  (patients remaining), `obsv_duration` and `obsv_unit`.

- mab, mar:

  Minimum acceptable benefit and maximum acceptable risk, in percentage
  points.

- n_randomized:

  Named numeric vector of the number randomized per arm (names matching
  `effect`). By default, the number of patients remaining at time 0 in
  each arm.

- visits:

  Interval between table columns and x-axis breaks.

- smooth:

  If `TRUE` (default), the weekly cumulative incidence in each arm is
  joined by a monotone spline; if `FALSE`, step functions are used.

- conf_level:

  Confidence level for the bands.

- ben_name, risk_name:

  Names of the benefit and risk outcomes.

- fig_colors:

  Colours for benefit and risk.

- base_font_size:

  Base font size in points.

## Value

A cowplot object combining the legend, plot and table. The plotted
differences and confidence limits are attached as the `"curves"`
attribute.

## Examples

``` r
cumexcess_incidence_plot(cumexcess, mab = 10, mar = 5)
```
