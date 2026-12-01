---
title: "scm-tables"
pagefind: true
---

``` r
library(hyperion)
library(hyperion.tables)

untar(
  system.file("extdata", "scm-001.tar.gz", package = "hyperion.tables"),
  exdir = tempdir()
)
project_dir <- file.path(tempdir(), "scm-001")
options(hyperion.config_dir = project_dir)
scm <- read_scm(
  file.path(project_dir, "model", "nonmem", "PK", "scm", "scm-001scm.toml")
)
```

## SCM Lineage

``` r
lineage <- get_scm_lineage(scm)

lineage
```

<strong>Hyperion Model Tree</strong>

ℹ️ <strong>Models:</strong> 33

- <strong style="color:blue">model/nonmem/PK/scm/scm-001/base/scm-001_base</strong> <span style="color:teal">scm, reference</span> <span style="color:gray">|</span> <span style="color:gray">base model</span>
  - <span style="color:green">model/nonmem/PK/scm/scm-001/forward_round1/scm-001_wt_cl</span> <span style="color:teal">scm, forward_round1</span> <span style="color:gray">|</span> <span style="color:gray">add WT_CL</span>
  - <span style="color:green">model/nonmem/PK/scm/scm-001/forward_round1/scm-001_crcl_cl</span> <span style="color:teal">scm, forward_round1</span> <span style="color:gray">|</span> <span style="color:gray">add CRCL_CL</span>
  - <span style="color:green">model/nonmem/PK/scm/scm-001/forward_round1/scm-001_alb_cl</span> <span style="color:teal">scm, forward_round1</span> <span style="color:gray">|</span> <span style="color:gray">add ALB_CL</span>
  - <span style="color:orange">model/nonmem/PK/scm/scm-001/forward_round1/scm-001_wt_v2</span> <span style="color:teal">scm, forward_round1, selected</span> <span style="color:gray">|</span> <span style="color:gray">add WT_V2</span>
    - <span style="color:orange">model/nonmem/PK/scm/scm-001/forward_round2/scm-001_wt_cl</span> <span style="color:teal">scm, forward_round2, selected</span> <span style="color:gray">|</span> <span style="color:gray">add WT_CL</span>
      - <span style="color:orange">model/nonmem/PK/scm/scm-001/forward_round3/scm-001_crcl_cl</span> <span style="color:teal">scm, forward_round3, selected</span> <span style="color:gray">|</span> <span style="color:gray">add CRCL_CL</span>
        - <span style="color:green">model/nonmem/PK/scm/scm-001/forward_round4/scm-001_alb_cl</span> <span style="color:teal">scm, forward_round4</span> <span style="color:gray">|</span> <span style="color:gray">add ALB_CL</span>
        - <span style="color:green">model/nonmem/PK/scm/scm-001/forward_round4/scm-001_age_v2</span> <span style="color:teal">scm, forward_round4</span> <span style="color:gray">|</span> <span style="color:gray">add AGE_V2</span>
        - <span style="color:orange">model/nonmem/PK/scm/scm-001/forward_round4/scm-001_sex_v2</span> <span style="color:teal">scm, forward_round4, selected</span> <span style="color:gray">|</span> <span style="color:gray">add SEX_V2</span>
          - <span style="color:orange">model/nonmem/PK/scm/scm-001/forward_round5/scm-001_alb_cl</span> <span style="color:teal">scm, forward_round5, selected</span> <span style="color:gray">|</span> <span style="color:gray">add ALB_CL</span>
            - <span style="color:green">model/nonmem/PK/scm/scm-001/forward_round6/scm-001_age_v2</span> <span style="color:teal">scm, forward_round6</span> <span style="color:gray">|</span> <span style="color:gray">add AGE_V2</span>
            - <span style="color:green">model/nonmem/PK/scm/scm-001/backward_round1/scm-001_wt_v2</span> <span style="color:teal">scm, backward_round1</span> <span style="color:gray">|</span> <span style="color:gray">drop WT_V2</span>
            - <span style="color:green">model/nonmem/PK/scm/scm-001/backward_round1/scm-001_wt_cl</span> <span style="color:teal">scm, backward_round1</span> <span style="color:gray">|</span> <span style="color:gray">drop WT_CL</span>
            - <span style="color:green">model/nonmem/PK/scm/scm-001/backward_round1/scm-001_crcl_cl</span> <span style="color:teal">scm, backward_round1</span> <span style="color:gray">|</span> <span style="color:gray">drop CRCL_CL</span>
            - <span style="color:green">model/nonmem/PK/scm/scm-001/backward_round1/scm-001_sex_v2</span> <span style="color:teal">scm, backward_round1</span> <span style="color:gray">|</span> <span style="color:gray">drop SEX_V2</span>
            - <span style="color:orange">model/nonmem/PK/scm/scm-001/backward_round1/scm-001_alb_cl</span> <span style="color:teal">scm, backward_round1, selected</span> <span style="color:gray">|</span> <span style="color:gray">drop ALB_CL</span>
              - <span style="color:green">model/nonmem/PK/scm/scm-001/backward_round2/scm-001_wt_v2</span> <span style="color:teal">scm, backward_round2</span> <span style="color:gray">|</span> <span style="color:gray">drop WT_V2</span>
              - <span style="color:green">model/nonmem/PK/scm/scm-001/backward_round2/scm-001_wt_cl</span> <span style="color:teal">scm, backward_round2</span> <span style="color:gray">|</span> <span style="color:gray">drop WT_CL</span>
              - <span style="color:green">model/nonmem/PK/scm/scm-001/backward_round2/scm-001_crcl_cl</span> <span style="color:teal">scm, backward_round2</span> <span style="color:gray">|</span> <span style="color:gray">drop CRCL_CL</span>
              - <span style="color:green">model/nonmem/PK/scm/scm-001/backward_round2/scm-001_sex_v2</span> <span style="color:teal">scm, backward_round2</span> <span style="color:gray">|</span> <span style="color:gray">drop SEX_V2</span>
          - <span style="color:green">model/nonmem/PK/scm/scm-001/forward_round5/scm-001_age_v2</span> <span style="color:teal">scm, forward_round5</span> <span style="color:gray">|</span> <span style="color:gray">add AGE_V2</span>
      - <span style="color:green">model/nonmem/PK/scm/scm-001/forward_round3/scm-001_alb_cl</span> <span style="color:teal">scm, forward_round3</span> <span style="color:gray">|</span> <span style="color:gray">add ALB_CL</span>
      - <span style="color:green">model/nonmem/PK/scm/scm-001/forward_round3/scm-001_age_v2</span> <span style="color:teal">scm, forward_round3</span> <span style="color:gray">|</span> <span style="color:gray">add AGE_V2</span>
      - <span style="color:green">model/nonmem/PK/scm/scm-001/forward_round3/scm-001_sex_v2</span> <span style="color:teal">scm, forward_round3</span> <span style="color:gray">|</span> <span style="color:gray">add SEX_V2</span>
    - <span style="color:green">model/nonmem/PK/scm/scm-001/forward_round2/scm-001_crcl_cl</span> <span style="color:teal">scm, forward_round2</span> <span style="color:gray">|</span> <span style="color:gray">add CRCL_CL</span>
    - <span style="color:green">model/nonmem/PK/scm/scm-001/forward_round2/scm-001_alb_cl</span> <span style="color:teal">scm, forward_round2</span> <span style="color:gray">|</span> <span style="color:gray">add ALB_CL</span>
    - <span style="color:green">model/nonmem/PK/scm/scm-001/forward_round2/scm-001_age_v2</span> <span style="color:teal">scm, forward_round2</span> <span style="color:gray">|</span> <span style="color:gray">add AGE_V2</span>
    - <span style="color:green">model/nonmem/PK/scm/scm-001/forward_round2/scm-001_sex_v2</span> <span style="color:teal">scm, forward_round2</span> <span style="color:gray">|</span> <span style="color:gray">add SEX_V2</span>
  - <span style="color:green">model/nonmem/PK/scm/scm-001/forward_round1/scm-001_age_v2</span> <span style="color:teal">scm, forward_round1</span> <span style="color:gray">|</span> <span style="color:gray">add AGE_V2</span>
  - <span style="color:green">model/nonmem/PK/scm/scm-001/forward_round1/scm-001_sex_v2</span> <span style="color:teal">scm, forward_round1</span> <span style="color:gray">|</span> <span style="color:gray">add SEX_V2</span>
  - <span style="color:green">model/nonmem/PK/scm/scm-001/forward_final/scm-001_scm_forward_final</span> <span style="color:teal">scm, forward_final</span> <span style="color:gray">|</span> <span style="color:gray">forward model</span>
  - <span style="color:green">model/nonmem/PK/scm/scm-001/final/scm-001_scm_final</span> <span style="color:teal">scm, final</span> <span style="color:gray">|</span> <span style="color:gray">final model</span>

## Base SCM Summary Table

``` r
lineage |>
  apply_summary_spec(scm_summary_spec()) |>
  make_summary_table() |>
  render_to_image()
```

![](/figures/scm-tables/unnamed-chunk-3-1.png)

## Choosing Rounds

Use the `rounds` argument to control which rounds appear. Name the rounds
to show, here the first forward round (The base, working full and reduced covariate models always show):

``` r
spec <- scm_summary_spec(rounds = "forward_round1")

lineage |>
  apply_summary_spec(spec) |>
  make_summary_table() |>
  render_to_image()
```

![](/figures/scm-tables/unnamed-chunk-4-1.png)

## Marking the Selected Candidates

Use the `selected` argument to show which covariate candidate was most significant in each round, if applicable.
It takes `ScmSelectedOptions()`, which has multiple flags. The Round Result
column is there by default; `column = FALSE` leaves it out:

``` r
spec <- scm_summary_spec(
  rounds = "forward_round1",
  selected = ScmSelectedOptions(column = FALSE)
)

lineage |>
  apply_summary_spec(spec) |>
  make_summary_table() |>
  render_to_image()
```

![](/figures/scm-tables/unnamed-chunk-5-1.png)

`bold = TRUE` renders the selected covariate candidate's row in bold:

``` r
spec <- scm_summary_spec(
  rounds = "forward_round1",
  selected = ScmSelectedOptions(bold = TRUE)
)

lineage |>
  apply_summary_spec(spec) |>
  make_summary_table() |>
  render_to_image()
```

![](/figures/scm-tables/unnamed-chunk-6-1.png)

The same specifications on the full table:

``` r
spec <- scm_summary_spec(
  selected = ScmSelectedOptions(bold = TRUE)
)

lineage |>
  apply_summary_spec(spec) |>
  make_summary_table() |>
  render_to_image()
```

![](/figures/scm-tables/unnamed-chunk-7-1.png)

## Selected Candidates Only

`selected_only = TRUE` leaves out the covariate candidates the rounds did not select.
The steps that remain are grouped under "Forward" and "Backward":

``` r
spec <- scm_summary_spec(
  selected = ScmSelectedOptions(selected_only = TRUE)
)

lineage |>
  apply_summary_spec(spec) |>
  make_summary_table() |>
  render_to_image()
```

![](/figures/scm-tables/unnamed-chunk-8-1.png)

## Rounds by Direction

`rounds` also takes a direction, `"forward"` or `"backward"`, for every
round that ran in it:

``` r
spec <- scm_summary_spec(rounds = "backward")

lineage |>
  apply_summary_spec(spec) |>
  make_summary_table() |>
  render_to_image()
```

![](/figures/scm-tables/unnamed-chunk-9-1.png)

## Milestones Only

`rounds = "none"` shows no round at all, only the base, working full and
reduced covariate models:

``` r
spec <- scm_summary_spec(rounds = "none")

lineage |>
  apply_summary_spec(spec) |>
  make_summary_table() |>
  render_to_image()
```

![](/figures/scm-tables/unnamed-chunk-10-1.png)

## Descriptions

The Description column shows what each fit added or dropped.
`show_all_covariates = TRUE` adds all of the covariates a model has:

``` r
spec <- scm_summary_spec(
  show_all_covariates = TRUE,
  selected = ScmSelectedOptions(bold = TRUE)
)

lineage |>
  apply_summary_spec(spec) |>
  make_summary_table() |>
  render_to_image()
```

![](/figures/scm-tables/unnamed-chunk-11-1.png)

With `selected_only = TRUE`, the descriptions show the model growing and
shrinking step by step:

``` r
spec <- scm_summary_spec(
  show_all_covariates = TRUE,
  selected = ScmSelectedOptions(selected_only = TRUE)
)

lineage |>
  apply_summary_spec(spec) |>
  make_summary_table() |>
  render_to_image()
```

![](/figures/scm-tables/unnamed-chunk-12-1.png)

## Table Title

``` r
spec <- scm_summary_spec(
  title = "Forward Selection",
  rounds = "forward",
  selected = ScmSelectedOptions(selected_only = TRUE)
)

lineage |>
  apply_summary_spec(spec) |>
  make_summary_table() |>
  render_to_image()
```

![](/figures/scm-tables/unnamed-chunk-13-1.png)

## Summary Table Modifiers

An SCM summary spec is a `SummarySpec`, so summary table modifiers
apply to it:

``` r
spec <- scm_summary_spec(
  title = "Covariate Search",
  selected = ScmSelectedOptions(selected_only = TRUE)
) |>
  set_spec_columns("description", "ofv", "dofv", "pvalue") |>
  set_spec_pvalue(scientific = TRUE)

lineage |>
  apply_summary_spec(spec) |>
  make_summary_table() |>
  render_to_image()
```

![](/figures/scm-tables/unnamed-chunk-14-1.png)
