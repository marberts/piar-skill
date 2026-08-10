---
name: piar-offline
description: Use for any task involving the R package "piar" (Price Index Aggregation in R) — building CPI/PPI or other bilateral/multilateral price indexes from raw price data; calculating price relatives; making elementary (Jevons/Dutot/Carli) indexes; building a price index aggregation structure from a hierarchical classification and weights; aggregating elementary indexes up a hierarchy; chaining, rebasing, or splicing indexes over time; GEKS or other multilateral methods; imputing missing prices; outlier detection in price relatives; or working with piar's piar_index / piar_aggregation_structure objects (chain, aggregate, merge, stack, contrib, etc.). Trigger whenever the user mentions "piar", price index / index number construction in R, elementary aggregates, GEKS/splicing, or price relatives. This is the fully self-contained, offline version with no internet-dependent links — supersedes any older "piar" skill built around fetch-based references.
---

# piar: Price Index Aggregation in R

`piar` builds standard bilateral and multilateral price indexes
(CPI/PPI) in R using the two-step procedure used by national statistical
agencies:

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

This file is self-contained for the standard workflow — no internet access
is needed to use it. `references/functions.md` has full argument lists for
every exported function, `references/index-formulas.md` maps ~25 named
index-number formulas (Laspeyres, Paasche, Fisher, Törnqvist, Walsh...) to
exact `gmean()`/`nested_gmean()` calls, and `references/vignettes.md` has
worked patterns for advanced topics (basket-linking, multi-dimensional
aggregation, matrix aggregation, superlative indexes, subperiods, merging
multiple data sources, contributions, decompositions, annual weight
adjustment). If the package is installed, everything here (and more) also
exists locally and fully offline via R itself: `?function_name`,
`vignette("piar")`, or `browseVignettes("piar")` — see the last section.

## Installation

```r
install.packages("piar")
```

## Core workflow

Walk through these five steps, in order, for any "build me a price index"
request.

### 1. Price relatives — `price_relative()`

Raw price data is usually in levels (one row per product/period/price), not
relatives.

```r
library(piar)

price_relative(x, ...)
# numeric method:
price_relative(x, period, product, ...)
# data frame method:
price_relative(x, formula, ...)   # price ~ period + product
```

`period` and `product` are factors (or coercible); time-period ordering
follows factor level order, like `cut()`. Returns a numeric vector of
relatives named by `product`. See `back_period()` under Conventions below
for fixed-base relatives or a raw back-period lookup.

```r
elementals <- ms_prices |>
  transform(
    relative = price_relative(price, period = period, product = product)
  ) |>
  elementary_index(relative ~ period + business, na.rm = TRUE)
```

If prices are already fixed-base relatives (not period-over-period), skip
`price_relative()` and pass `chainable = FALSE` to `elementary_index()`.

### 2. Elementary indexes — `elementary_index()`

Makes period-over-period (chainable) or fixed-base (direct) elementary
price indexes from price relatives, grouped by time period and elementary
aggregate (`ea`). `elemental_index()` is an identical alias.

```r
# numeric method
elementary_index(x, ..., period = NULL, ea = NULL, weights = NULL,
                  product = NULL, chainable = TRUE, na.rm = FALSE,
                  contrib = FALSE, order = 0)
# data frame method
elementary_index(x, formula, ..., weights = NULL, product = NULL)
```

- `formula`: `relative ~ period + ea` (relatives on the left, time period
  then elementary aggregate on the right). `weights`/`product` are
  evaluated inside `x` for the data-frame method.
- `order = 0` (default) → **Jevons** index (geometric mean, unweighted).
  `order = 1` → arithmetic (Carli-type). `order = -1` → harmonic
  (Coggeshall/Paasche-type). Any other finite value is a valid weighted
  generalized mean — see `gmean()` and `references/index-formulas.md`.
- `na.rm = TRUE` ignores missing relatives, equivalent to overall-mean
  imputation for that elementary aggregate. This must be set explicitly;
  by default missing values propagate (R's usual contagion behavior).
- `contrib = TRUE` also computes percent-change contributions per product
  (see `contrib()` below); `product` names should be unique within an
  elementary aggregate at each period.
- `chainable = TRUE` (default) assumes relatives are period-over-period;
  set `FALSE` when relatives are already fixed-base.
- Returns a `piar_index` object (`chainable_piar_index` or
  `direct_piar_index`) — a list-S3 class with components `index` (matrix
  of values), `contrib` (list-matrix or `NULL`), `levels`, `time`. It
  supports `[`, `[[`, `as.matrix()`, `as.data.frame()`, `merge()`,
  `stack()`/`unstack()`, `split()`, `window()`, `mean()`, etc.
- Already have pre-computed index values (not relatives)? Use `as_index()`
  instead — it coerces a matrix (rows = levels, columns = periods), a data
  frame (as reversed by `as.data.frame()`), or an `mts` object.

### 3. Aggregation structure — `aggregation_structure()`

Build the hierarchy that maps elementary aggregates to their parents, with
weights.

```r
aggregation_structure(x, weights = NULL)
```

- `x` is a **list of character vectors**, one per level, ordered from the
  top of the hierarchy down to the elementary aggregates (the last
  vector). All vectors same length, no `NA`s, no duplicate codes across
  levels. Names of `x` become level names; otherwise levels are named
  `level1`, `level2`, ..., `ea`.
- `weights` are aggregation weights for the elementary aggregates (last
  vector in `x`). Default is equal weights.
- Result is a `piar_aggregation_structure`: a list-S3 class with `child`,
  `parent`, `levels`, `weights` components.

If your data is a **digit-wise hierarchical classification code**
(e.g. "111", "112", "121" implying levels "1" → "11"/"12" → "111" etc.),
expand it first:

```r
ms_weights[c("level1", "level2")] <- expand_classification(ms_weights$classification)
pias <- ms_weights[c("level1", "level2", "business", "weight")] |>
  as_aggregation_structure()
```

- `expand_classification(x, width = 1L, pad = NA)` splits fixed-width
  digit codes (`width` can be a vector, e.g. `c(2, 1)` for a 2-digit then
  1-digit split, or recycled). Use for NAICS/NAPCS/SIC-style codes.
- `split_classification(x, split, ..., sep = ".", pad = NA)` does the same
  by splitting on a delimiter regex (e.g. COICOP codes like `"01.1.1"`
  split on `"."`).
- `as_aggregation_structure()` coerces a data frame/matrix (columns
  ordered top-level → ... → elementary aggregate → weight, weight always
  last) directly, as an alternative to calling `aggregation_structure()`
  on a list plus a separate weights vector.
- **Multiple classification dimensions** (e.g. industry × sampling
  stratum, or industry × region): two different tools, easy to conflate —
  - `combine_classifications(..., sep = ".")` **stacks/nests** one
    classification inside another into a single combined hierarchy (e.g.
    nest "sampling stratum" below "industry" so overall-mean imputation
    respects both).
  - `interact_classifications(..., sep = ":")` **crosses** classifications
    to get *every* combination as a separate aggregation structure — build
    one `aggregation_structure()` per combination (`lapply`), aggregate
    the same elementary/aggregated index against each with
    `include_ea = FALSE`, then `Reduce(merge, ...)` the results together
    to get index values for every dimension combination at once.

### 4. Aggregate — `aggregate()`

```r
# both chainable_piar_index and direct_piar_index methods:
aggregate(x, pias, ..., pias2 = NULL, na.rm = FALSE, contrib = TRUE,
          order = 1, include_ea = TRUE,
          duplicate_contrib = c("sum", "make.unique"), impute_rules = NULL)
```

- `x` is the elementary index object from step 2; `pias` is the
  aggregation structure from step 3.
- `order = 1` (default) → arithmetic mean aggregation (standard
  Young/Lowe index). `order = -1` → harmonic (Paasche-type). `order = 0`
  → geometric.
- `na.rm = TRUE` recursively imputes a missing level's value from its
  parent (an aggregated index generally can't have gaps — it must stay
  chainable and have weights that can be price-updated).
- `duplicate_contrib`: `"sum"` (default) adds contributions for the same
  product, `"make.unique"` treats duplicates as distinct products.
- `impute_rules`: a function `(elementary_indexes_for_period,
  updated_pias) -> elementary_indexes_for_period` applying custom
  imputation logic before aggregation, called once per time period.
- Pass **two** aggregation structures via `pias`/`pias2` (e.g. base-period
  and current-period weights) to build a **superlative** index: `pias` is
  aggregated with a generalized mean of order `order`, `pias2` with order
  `-order`, and the two combined geometrically into a quadratic-mean index
  of order `2*order` (order 1 → Fisher). This works directly when the same
  two weight sets apply to the whole series; when weights vary every
  period (the normal real-world case) use the unstack/Map/stack pattern in
  `references/vignettes.md` (§ Superlative aggregation).
- For large indexes, converting `pias` to a matrix with `as.matrix()` (or
  `as.matrix(pias, sparse = TRUE)`) and aggregating via matrix
  multiplication is much faster when there are no missing values —
  `as.matrix(pias) %*% as.matrix(elementary_index)`.
- Result is a new `piar_index` of the same chainable/direct class as `x`,
  covering elementary and (by default, `include_ea = TRUE`) aggregated
  levels.

### 5. Chain, rebase, tabulate

```r
chained <- chain(index)                              # cumulative product -> fixed-base series
unchain(chained)                                      # inverse of chain(); no-op on a period-over-period index
rebase(chained, base = chained[, "202004"])           # rebase so 202004 = 1; base can be a period name or a numeric vector

as.matrix(chained)         # levels x time matrix
as.data.frame(chained)     # long-format period/level/value data frame (add contrib = TRUE for contributions)
as.ts(chained)             # time-series object
update(pias, index)        # price-update the aggregation structure's weights (period defaults to the last one in index)
window(chained, start = "202002", end = "202004")     # subset (or replace, with window<-) by time period
```

`chain()`/`unchain()`/`rebase()` all drop percent-change contributions
(generally not possible to update them correctly through these
operations). `chain()` accepts an optional `link` vector to splice a new
basket onto an existing series (see `references/vignettes.md` §
Basket-linking).

## Choosing an index-number formula

`elementary_index()`/`aggregate()` cover any weighted generalized-mean
index via `order` + `weights`. Common named formulas as `order`/`weights`
choices (using `back_price`/`back_quantity` for the earlier period, plain
`price`/`quantity` for the later one):

| Formula | `order` | `weights` |
|---|---|---|
| Carli | 1 | none (equal) |
| Jevons | 0 (default) | none (equal) |
| Coggeshall | -1 | none (equal) |
| Dutot | 1 | `back_price` |
| Laspeyres | 1 | `back_price * back_quantity` |
| Paasche | -1 | `price * quantity` |
| Geometric Laspeyres | 0 | `back_price * back_quantity` |
| Harmonic Laspeyres | -1 | `back_price * back_quantity` |
| Palgrave | 1 | `price * quantity` |

Törnqvist, Fisher, Walsh, Sato-Vartia, and other formulas that mix two
periods' weights or aren't plain generalized means need weights built
with `gmean()`, `nested_gmean()`, `transmute_weights2()`, or
`scale_weights()` first — the full recipe for ~25 named formulas
(including these) is in `references/index-formulas.md`.

## Other important pieces

- **Missing prices**: impute with `impute_prices()` (methods
  `"overall-mean"` (default, self-correcting recursive mean imputation —
  see caveat below), `"carry-forward"`, `"carry-backward"`) *before* computing
  relatives/indexes. The
  overall-mean method recursively imputes a missing price from the same
  product's previous price times the elementary (optionally aggregated,
  via `pias`) index for that period; it assumes the product doesn't
  change over time, so prefer simply omitting missing relatives
  (`na.rm = TRUE`) when that assumption is shaky. Don't rely on `na.rm`
  for anything beyond simple overall-mean/parental imputation.
- **Outlier detection**: `outliers(x, upper, lower = upper, method =
  c("quartile", "resistant-fences", "kimber", "robust-z", "tukey"), scale
  = 0, quantile_type = 7)` flags price relatives outside
  `[b_l - c_l*l, b_u + c_u*u]`, built from quartiles (or median/MAD for
  `"robust-z"`). `scale > 0` puts a floor on minimum quartile dispersion
  (useful since relatives cluster around 1). `hb_transform()` applies the
  Hidiroglou-Berthelot transformation first.
- **Multilateral indexes**: `geks_index(price, quantity, period, product,
  index_formula = <Fisher by default>, window = <all periods>, n = window
  - 1L, order = 0, match_method = c("all", "back-price"))` builds a GEKS
  index over a rolling window (returns a list of period-over-period
  vectors, one per window); `splice_index(x, periods = NULL, initial =
  NULL, published = FALSE)` splices these into one continuous series
  (`periods` unset = mean splice, a single period = movement/window
  splice). Use these instead of chained bilateral indexes when chain
  drift or product churn (scanner/transactions data) is a concern.
- **Averaging over subperiods** (e.g. monthly → quarterly/annual):
  `mean(x, weights = NULL, window = NULL, na.rm = FALSE, contrib = TRUE,
  order = 1, duplicate_contrib = c("sum", "make.unique"))` for
  `piar_index` objects — non-overlapping windows of `window` periods,
  starting from period 1; an incomplete trailing window is dropped with a
  warning.
- **Combining index objects**: `merge(x, y)` combines indexes for the
  same periods from different sources/formulas (useful when one
  elementary aggregate is built differently — see
  `references/vignettes.md` § Multiple data sources); `stack()`/
  `unstack()` append/split index series by time period (core tool for
  period-varying weights — see § Superlative aggregation); `split()`
  splits an index into groups; `window()` subsets by period; `head()`/
  `tail()` for first/last periods.
- **Percent-change contributions**: `contrib(x, level = NULL, period =
  NULL, pad = 0)` (matrix, one column per period), `contrib2DF()` (long
  data frame, accepts multiple `levels`), `contrib(x, ...) <- value` /
  `set_contrib()` (replace), `set_contrib_from_index()` (set every
  contribution to `index value - 1`, useful for re-deriving index-level —
  not product-level — contributions after `cut()`-ing an aggregation
  structure). Requires `contrib = TRUE` when the index was built or
  aggregated. Contributions may not sum exactly to the index change if
  elementary aggregates were built from multiple merged sources.
- **Aggregation structure tools**: `weights(pias, ea_only = TRUE, na.rm =
  FALSE)` / `weights(pias) <- value` / `set_weights()` get/set elementary
  weights (or, with `ea_only = FALSE`, a list of aggregated weights per
  level); `cut(pias, level, ..., na.rm = FALSE, upper = TRUE)` truncates
  the hierarchy to keep only the part above (or, `upper = FALSE`, below)
  a given level, summing weights into the new bottom level; `update(pias,
  index, ..., period = NULL, order = 1)` price-updates weights using an
  aggregated fixed-base index (defaults to the last period);
  `is_aggregation_structure()` tests the class.
- **Low-level math**: `gmean(x, weights = NULL, order = 1, na.rm =
  FALSE)` (generalized/power/Hölder mean — the engine behind every index
  formula), `nested_gmean()` (outer generalized mean of two inner
  generalized means, e.g. Fisher = geometric mean of an arithmetic and a
  harmonic mean), `emean(x, y, order = c(0, 1))` (extended/Stolarsky
  mean, reduces to the logarithmic mean by default — underlies
  decompositions), `transmute_weights(x, weights, order = 0, to = 1)` /
  `transmute_weights2()` (reweight a generalized/nested-generalized mean
  of one order so it's numerically identical as a mean of another order —
  the tool behind percent-change contributions, Fisher-index weight
  construction, and any custom additive/multiplicative decomposition),
  `scale_weights(x)` (normalize to sum to 1), `update_weights(x, weights,
  order = 1)` (factor weights for chaining a generalized-mean index over
  time — the same mechanism `aggregate()` uses internally to
  price-update `pias`). Reach for these directly only when building a
  custom index formula or decomposition the higher-level functions don't
  already cover — see `references/index-formulas.md` and
  `references/vignettes.md` § Decomposing indexes for worked examples.

## Conventions and gotchas

- Missing values propagate by default everywhere (`na.rm = FALSE`); set
  `na.rm = TRUE` explicitly at each step (`elementary_index()`,
  `aggregate()`, `mean()`) if overall-mean/parental imputation is wanted —
  these are separate imputation points, not one global setting.
- `chainable_piar_index` (period-over-period) vs `direct_piar_index`
  (fixed-base) are different S3 classes with parallel methods; get this
  right via `chainable = TRUE/FALSE` up front since it affects how
  `chain()`, `aggregate()`, and weight-updating behave.
- Time period ordering follows factor level order (like `cut()`), not
  sort order of the raw values — make sure `period` is an ordered factor
  (or already sorts correctly as a plain vector) before building indexes.
- Product names must be unique within an elementary aggregate at each
  time period when computing contributions; duplicates get passed to
  `make.unique()` with a warning.
- `aggregate()` needs a properly nested hierarchy in `pias`.
- Indexing `x[i, j]` on a `piar_index` never drops dimensions (unlike a
  real matrix) — it always returns another index object, even for a
  single level/period. Subscripting with a matrix isn't possible; only a
  "submatrix" can be extracted.
- `back_period(period, product, match_first = TRUE, offset = 1L)` is the
  general tool behind price relatives and back-price columns: it returns
  *positions*, not prices, so index into your price vector with it. Set
  `offset = nlevels(period)` to get the base-period position instead of
  the back-period position (for fixed-base relatives or base prices in
  imputation). If multiple rows share a period-product pair, the back
  period always resolves to the *first* matching row in the previous
  period.

## When you need more than this file

- `references/functions.md` — every exported function grouped by
  category, with full argument lists and defaults.
- `references/index-formulas.md` — ~25 named index-number formulas
  (Carli, Dutot, Laspeyres, Paasche, Palgrave, Walsh, Marshall-Edgeworth,
  Geary-Khamis, CSWD, Martini, Jevons, geometric/harmonic Laspeyres,
  Walsh-2, Theil, Rao, Sato-Vartia, Coggeshall, Lloyd-Moulton, Drobisch,
  Törnqvist, Fisher, Balk-Walsh, AG mean...) as exact `gmean()`/
  `nested_gmean()` calls.
- `references/vignettes.md` — worked patterns for basket-linking,
  multi-dimensional aggregation, matrix/sparse aggregation, superlative
  (Fisher/Paasche) construction with time-varying weights, subperiod
  (monthly→annual) aggregation, merging multiple data sources, product-
  and index-level contributions, iteratively adjusting annual weights,
  and decomposing indexes into additive/multiplicative contributions.
- If the package is installed, all of the above (plus the Imputation and
  Spatial price indexes vignettes, not otherwise covered here) are also
  available fully offline straight from R: `?function_name`,
  `vignette("piar")`, `vignette("<topic>")` (e.g. `"adjust-weights"`,
  `"decomposing-indexes"`, `"imputation"`, `"spatial-price-index"`), or
  `browseVignettes("piar")`.
