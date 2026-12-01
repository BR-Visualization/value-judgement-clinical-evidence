# Clinical Reference Scales for MCDA

A named list of clinical reference levels used to normalize each
criterion in the
[`mcda_data`](https://br-visualization.github.io/value-judgement-clinical-evidence/reference/mcda_data.md)
example dataset. Each element specifies the minimum value, maximum
value, and direction of benefit for the corresponding criterion.

## Usage

``` r
data(clinical_scales)
```

## Format

A named list with 5 elements (one per criterion):

- Primary Efficacy:

  list(min = 0, max = 1, direction = "increasing")

- Secondary Efficacy:

  list(min = 0, max = 100, direction = "decreasing")

- Quality of Life:

  list(min = 0, max = 100, direction = "increasing")

- Recurring AE:

  list(min = 0, max = 0.5, direction = "decreasing")

- Rare SAE:

  list(min = 0, max = 0.3, direction = "decreasing")

## Details

Example clinical scales for MCDA normalization

## See also

[`mcda_data`](https://br-visualization.github.io/value-judgement-clinical-evidence/reference/mcda_data.md),
[`weights`](https://br-visualization.github.io/value-judgement-clinical-evidence/reference/weights.md),
[`create_mcda_barplot_comparison`](https://br-visualization.github.io/value-judgement-clinical-evidence/reference/create_mcda_barplot_comparison.md)
