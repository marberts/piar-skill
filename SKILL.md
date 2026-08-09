---
name: piar
description: Use for any task involving the R package "piar" (Price Index Aggregation in R) — building CPI/PPI or other bilateral/multilateral price indexes from raw price data; calculating price relatives; making elementary (Jevons/Dutot/Carli) indexes; building a price index aggregation structure from a hierarchical classification and weights; aggregating elementary indexes up a hierarchy; chaining, rebasing, or splicing indexes over time; GEKS or other multilateral methods; imputing missing prices; outlier detection in price relatives; or working with piar's `piar_index` / `piar_aggregation_structure` objects (chain, aggregate, merge, stack, contrib, etc.). Trigger whenever the user mentions "piar", price index / index number construction in R, elementary aggregates, GEKS/splicing, or price relatives — even without naming the package, since this is the standard R package for this workflow.
---

# piar: Price Index Aggregation in R

`piar` builds standard bilateral and multilateral price indexes (CPI/PPI)
in R using the two-step procedure used by national statistical agencies:

1. Compute period-over-period **elementary indexes** for each elementary
   aggregate (e.g., a business, a narrow product category) at each point in
   time.
2. **Aggregate** those elementary indexes up a hierarchical classification
   using weights, producing higher-level index values that are
   **consistent in aggregation**.
3. **Chain** the period-over-period index into a fixed-base time series, and
   optionally **rebase** it.

It implements the methods in Balk (2008), von der Lippe (2007), the IMF/ILO
CPI Manual (2020), and PPI Manual (2004). It targets economists, statisticians,
and data scientists at statistical agencies, central banks, and financial
institutions.

Full reference docs (LLM-readable HTML): https://marberts.github.io/piar/reference/index.html
Get-started vignette: https://marberts.github.io/piar/articles/piar.html
Other vignettes (multiple baskets, multiple dimensions, matrix aggregation,
superlative aggregation, subperiods, imputation, index-number formulas,
adjust-weights): https://marberts.github.io/piar/articles/index.html

If a task needs details beyond what's below (an exact argument, an edge case,
a less-common function), fetch the relevant reference page rather than
guessing — the site is designed to be machine-readable.

## Installation

```r
install.packages("piar")
```

## Core workflow

This is the standard end-to-end pattern — walk through it in this order for
any "build me a price index" request.

### 1. Price relatives

Raw price data is usually in levels (one row per product/period/price), not
relatives. Convert with `price_relative()`:

```r
library(piar)

# price data: columns period, business (or ea/product grouping), product, price
elementals <- ms_prices |>
  transform(
    relative = price_relative(price, period = period, product = product)
  ) |>
  elementary_index(relative ~ period + business, na.rm = TRUE)
```

If prices are already fixed-base relatives (not period-over-period), skip
`price_relative()` and pass `chainable = FALSE` to `elementary_index()`.

### 2. Elementary indexes — `elementary_index()`

Makes period-over-period (chainable) or fixed-base (direct) elementary price
indexes from price relatives, grouped by time period and elementary
aggregate (`ea`).

```r
elementary_index(x, ...)
# data frame method:
elementary_index(x, formula, ..., weights = NULL, product = NULL)
# numeric method:
elementary_index(x, ..., period = NULL, ea = NULL, weights = NULL,
                  product = NULL, chainable = TRUE, na.rm = FALSE,
                  contrib = FALSE, order = 0)
```

- `formula`: `relative ~ period + ea` (relatives on the left, time period
  then elementary aggregate on the right).
- `order = 0` (default) → **Jevons** index (geometric mean, unweighted).
  `order = 1` → arithmetic (Carli). `order = -1` → harmonic (e.g.
  Paasche). Weighted generalized means are also possible — see `gmean()`.
- `na.rm = TRUE` ignores missing relatives, equivalent to overall-mean
  imputation for that elementary aggregate. This must be set explicitly;
  by default missing values propagate (R's usual contagion behavior).
- `contrib = TRUE` also computes percent-change contributions per product.
- `chainable = TRUE` (default) assumes relatives are period-over-period;
  set `FALSE` when relatives are already fixed-base.
- Returns a `piar_index` object (`chainable_piar_index` or
  `direct_piar_index`), which supports `[`, `[[`, `as.matrix()`,
  `as.data.frame()`, `merge()`, `stack()`/`unstack()`, `split()`, etc.
- Already have pre-computed index values (not relatives)? Use `as_index()`
  instead of `elementary_index()`.

### 3. Aggregation structure

Build the hierarchy that maps elementary aggregates to their parents, with
weights, using `aggregation_structure()`:

```r
aggregation_structure(x, weights = NULL)
```

- `x` is a **list of character vectors**, one per level, ordered from the
  top of the hierarchy down to the elementary aggregates (the last vector).
  All vectors same length, no `NA`s, no duplicate codes across levels.
- `weights` are aggregation weights for the elementary aggregates (last
  vector in `x`). Default is equal weights.
- If your data is a **digit-wise hierarchical classification code**
  (e.g. "111", "112", "121" implying levels "1" → "11"/"12" → "111" etc.),
  expand it first with `expand_classification()`:

```r
ms_weights[c("level1", "level2")] <- expand_classification(ms_weights$classification)
pias <- ms_weights[c("level1", "level2", "business", "weight")] |>
  as_aggregation_structure()
```

- `as_aggregation_structure()` coerces a data frame/tabular hierarchy (columns
  ordered top-level → elementary aggregate → weight) directly, as an
  alternative to calling `aggregation_structure()` on a list.
- `interact_classifications()` / `combine_classifications()` /
  `split_classification()` help build or manipulate hierarchical codes across
  multiple classification dimensions — use for the "aggregating across
  dimensions" case (e.g. region × product).

### 4. Aggregate — `aggregate()`

```r
aggregate(x, pias, ..., pias2 = NULL, na.rm = FALSE, contrib = TRUE,
          order = 1, include_ea = TRUE,
          duplicate_contrib = c("sum", "make.unique"), impute_rules = NULL)
```

- `x` is the elementary index object from step 2; `pias` is the aggregation
  structure from step 3.
- `order = 1` (default) → arithmetic mean aggregation (standard Young/Lowe
  index). `order = -1` → harmonic (Paasche). `order = 0` → geometric.
- `na.rm = TRUE` recursively imputes a missing level's value from its parent
  (needed because an aggregated index generally can't have gaps — it must be
  chainable and have weights that can be price-updated).
- Pass **two** aggregation structures via `pias`/`pias2` (e.g. base-period and
  current-period weights) to build a **superlative** index (e.g. Fisher):
  aggregation is then done with a quadratic mean of order `2*order`.
  See the "Superlative aggregation" vignette.
- For large indexes, converting `pias` to a matrix with `as.matrix()` and
  aggregating via matrix multiplication is much faster when there are no
  missing values (see the Note in the function's docs).
- The result is a new `piar_index` of the same chainable/direct class as `x`,
  covering both elementary and (by default) aggregated levels.

### 5. Chain, rebase, tabulate

```r
chained <- chain(index)                              # cumulative product -> fixed-base series
unchain(chained)                                      # inverse of chain()
rebase(chained, base = chained[, "202004"])           # rebase so 202004 = 1

as.matrix(chained)         # levels x time matrix
as.data.frame(chained)     # long-format period/level/value data frame
as.ts(chained)             # time-series object
update(pias, index)        # price-update the aggregation structure's weights
```

## Other important pieces

- **Missing prices**: impute with `impute_prices()` *before*
  computing relatives/indexes — don't rely on `na.rm` for anything beyond
  simple overall-mean imputation.
- **Outlier detection**: `outliers()` and `hb_transform()` flag/transform
  extreme price relatives.
- **Multilateral indexes** (comparing many periods simultaneously rather than
  strictly bilaterally): `geks_index()` builds a GEKS index;
  `splice_index()` splices a rolling-window multilateral series into a single
  continuous time series. Use these instead of chained bilateral indexes when
  the "chain drift" problem or product churn is a concern.
- **Averaging over subperiods** (e.g. monthly elementary indexes averaged to
  quarterly): `mean()` method for `piar_index` objects.
- **Combining index objects**: `merge()` combines indexes for the same
  periods/levels from different sources; `stack()`/`unstack()` reshape
  collections of indexes; `split()` splits an index into groups; `window()`
  subsets by time period; `head()`/`tail()` for first/last periods.
- **Percent-change contributions**: `contrib()`, `contrib2DF()`, `set_contrib()`,
  `set_contrib_from_index()` extract/attach per-product contributions to
  index change (requires `contrib = TRUE` when the index was built/aggregated).
- **Low-level math**: `gmean()` (generalized mean), `nested_gmean()`,
  `emean()` (extended mean), `transmute_weights()` / `transmute_weights2()`
  (reweight for a generalized/nested mean — needed for CSWD-type indexes or
  superlative weight construction), `scale_weights()`, `update_weights()`.
  Only reach for these directly when building a custom index formula that
  the higher-level functions don't already cover.

## Conventions and gotchas

- Missing values propagate by default everywhere (`na.rm = FALSE`); set
  `na.rm = TRUE` explicitly at each step (`elementary_index()`, `aggregate()`)
  if overall-mean/parental imputation is wanted — these are two different
  imputation points, not one global setting.
- `chainable_piar_index` (period-over-period) vs `direct_piar_index`
  (fixed-base) are different S3 classes with parallel methods; get this
  right via `chainable = TRUE/FALSE` up front since it affects how `chain()`,
  `aggregate()`, and weight-updating behave.
- Time period ordering follows factor level order (like `cut()`), not sort
  order of the raw values — make sure `period` is an ordered factor (or
  already sorts correctly as a plain vector) before building indexes.
- Product names must be unique within an elementary aggregate at each time
  period when computing contributions; duplicates get passed to
  `make.unique()` with a warning.
- `aggregate()` needs a properly nested nested hierarchy in `pias` —
  `aggregation_structure()` checks arguments but "there should be no
  expectation that the result... will make any sense if `x` does not
  represent a nested hierarchy" (from the package docs) — validate the
  classification codes going in.

## When you need more than this file

- Exact argument lists / defaults for a specific function not detailed above:
  fetch `https://marberts.github.io/piar/reference/<function_name>.html`.
- Worked examples for a specific advanced topic (multiple baskets, multiple
  dimensions, matrix aggregation, superlative indexes, subperiods,
  imputation, choosing an index-number formula, adjusting weights): fetch
  the matching vignette from
  `https://marberts.github.io/piar/articles/index.html`.
