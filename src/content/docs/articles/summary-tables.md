---
title: "summary-tables"
pagefind: true
---

``` r
library(hyperion)
#> 
#> 
#> ── pharos configuration ────────────────────────────────────────────────────────
#> ✔ pharos CLI: 0.6.0 (/data/user-homes/matthews/.local/bin/pharos)
#> ✖ No pharos.toml config file found. Please call hyperion::init() to create one
#>     └ hyperion.config_dir : (unset)
#> ── hyperion options ────────────────────────────────────────────────────────────
#> ✔ hyperion.significant_number_display : 4
#> ── hyperion nonmem object options ──────────────────────────────────────────────
#> ✔ hyperion.nonmem_model.show_included_columns : FALSE
#> ✔ hyperion.nonmem_summary.rse_threshold : 50
#> ✔ hyperion.nonmem_summary.shrinkage_threshold : 30
library(hyperion.tables)

model_dir <- system.file("extdata", "models", "onecmt", package = "hyperion.tables")
options(hyperion.config_dir = system.file(package = "hyperion.tables"))
```

## Basic Summary Table

Summary tables display model run information across a project. Start by
loading the model lineage tree:

``` r
tree <- get_model_lineage()

tree
```

<strong>Hyperion Model Tree</strong>

ℹ️ <strong>Models:</strong> 8

- <strong style="color:blue">extdata/models/onecmt/run001</strong>
  <span style="color:teal">base</span>
  <span style="color:gray">\|</span> <span style="color:gray">Base
  model</span>
  - <span style="color:orange">extdata/models/onecmt/run002</span>
    <span style="color:gray">Adding COV step, unfixing eps(2)</span>
    - <span style="color:green">extdata/models/onecmt/run002a</span>
      <span style="color:gray">Some description about what makes run002a
      diffe…</span>
    - <span style="color:green">extdata/models/onecmt/run002b001</span>
      <span style="color:gray">Jittering initial sigma estimates, using
      theta/…</span>
    - <span style="color:orange">extdata/models/onecmt/run003</span>
      <span style="color:teal">key</span>
      <span style="color:gray">\|</span>
      <span style="color:gray">Jittering initial estimates</span>
      - <span style="color:green">extdata/models/onecmt/run003b1</span>
        <span style="color:gray">Updating run003 to 003b1 with jittered
        params. …</span>
      - <span style="color:green">extdata/models/onecmt/run003b2</span>
        <span style="color:gray">Updating run003 with mod object</span>
  - <span style="color:green">extdata/models/onecmt/run004</span>
    <span style="color:gray">Updating run001 to run004 with jittered
    params …</span>

Create a summary table with default columns:

``` r
tree |>
  apply_summary_spec(SummarySpec()) |>
  make_summary_table() |>
    render_to_image()
```

![](/figures/summary-tables/unnamed-chunk-3-1.png)

## Customizing Columns

Use `set_spec_columns()` to control which columns appear:

``` r
spec <- SummarySpec() |>
  set_spec_columns(
    "description",
    "estimation_method",
    "ofv",
    "dofv",
    "condition_number"
  )

tree |>
  apply_summary_spec(spec) |>
  make_summary_table() |>
    render_to_image()
```

![](/figures/summary-tables/unnamed-chunk-4-1.png)

Available columns include: `based_on`, `description`, `n_parameters`,
`problem`, `number_data_records`, `number_subjects`, `number_obs`,
`estimation_method`, `estimation_time`, `covariance_time`, `ofv`,
`dofv`, `condition_number`, `termination_status`, `pvalue`, `df`.

## Filtering Models

Filter to specific models by name:

``` r
spec <- SummarySpec(models_to_include = c("run002", "run003"))

tree |>
  apply_summary_spec(spec) |>
  make_summary_table() |>
    render_to_image()
```

![](/figures/summary-tables/unnamed-chunk-5-1.png)

Or use custom filter rules:

``` r
spec <- SummarySpec() |>
  set_spec_summary_filter(ofv < -104)

tree |>
  apply_summary_spec(spec) |>
  make_summary_table() |>
    render_to_image()
```

![](/figures/summary-tables/unnamed-chunk-6-1.png)

## P-value Formatting

Control p-value display with thresholds or scientific notation:

``` r
spec <- SummarySpec() |>
  set_spec_pvalue(threshold = 0.001)

tree |>
  apply_summary_spec(spec) |>
  make_summary_table() |>
    render_to_image()
```

![](/figures/summary-tables/unnamed-chunk-7-1.png)

``` r
spec <- SummarySpec() |>
  set_spec_pvalue(scientific = TRUE)

tree |>
  apply_summary_spec(spec) |>
  make_summary_table() |> 
    render_to_image()
```

![](/figures/summary-tables/unnamed-chunk-8-1.png)

## Table Title

``` r
spec <- SummarySpec() |>
  set_spec_title("PK Model Development Summary")

tree |>
  apply_summary_spec(spec) |>
  make_summary_table() |>
    render_to_image()
```

![](/figures/summary-tables/unnamed-chunk-9-1.png)

## Stepwise Covariate Modeling

`scm_summary_spec()` summarizes a stepwise covariate modeling (SCM)
process, with a section per round. Apply it to the lineage from
`hyperion::get_scm_lineage()`. See the `scm-tables` vignette for its
options.

``` r
scm_root <- system.file(package = "hyperion")
scm <- file.path(scm_root, "scm-complete", "scm", "1001scm.toml")
options(hyperion.config_dir = scm_root)

scm |>
  hyperion::get_scm_lineage() |>
  apply_summary_spec(scm_summary_spec(title = "Covariate search")) |>
  make_summary_table() |>
  render_to_image()
```

![](/figures/summary-tables/scm-summary-1.png)
