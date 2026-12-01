# Divergent Stacked Bar Chart

Divergent Stacked Bar Chart

## Usage

``` r
divergent_stacked_barchart(
  data,
  chartcolors,
  favcat,
  unfavcat,
  ylabel = "Visit",
  base_font_size = 9,
  fav_side = c("right", "left")
)
```

## Arguments

- data:

  `dataframe` a data frame with a minimum of 4 variables named the
  following:

  1.  usubjid: unique subject ID

  2.  visit: visit ID

  3.  trt: treatment group

  4.  brcat: composite benefit-risk category

- chartcolors:

  `vector` a vector of colors, the same number of levels as the brcat
  variable

- favcat:

  `vector` a vector of favorable categories in the desired plot order

- unfavcat:

  `vector` a vector of unfavorable categories in the desired plot order

- ylabel:

  `character` y label name, default is "Visit"

- base_font_size:

  Numeric; base font size in points for all text elements in the plot
  (default: 9).

- fav_side:

  `character` side of the zero line on which the favorable categories
  are drawn: `"right"` (default) or `"left"`. The unfavorable categories
  are drawn on the other side. Within each side, the last category
  listed in `favcat` or `unfavcat` is placed next to zero.

## Value

a ggplot object

## Examples

``` r
divergent_stacked_barchart(
  data = comp_outcome,
  chartcolors = colfun()$fig12_colors,
  favcat = c("Benefit larger than threshold, with AE",
  "Benefit larger than threshold, w/o AE"),
  unfavcat = c("Withdrew",
  "Benefit less than threshold, w/o AE",
  "Benefit less than threshold, with AE"),
  ylabel = "Study Week"
)

```
