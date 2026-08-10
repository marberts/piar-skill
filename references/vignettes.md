# Worked patterns for advanced piar workflows

Condensed, code-first patterns for the topics the core `../SKILL.md`
workflow only summarizes. If the package is installed, the full
vignettes these are drawn from are available offline: `vignette("<name>")`
(names in each section heading below) or `browseVignettes("piar")`.

## Basket-linking (multiple time-varying baskets)

When the classification/weight structure changes at some point in the
series (a basket update), build a separate `piar_aggregation_structure`
for each basket period, aggregate the matching span of the elementary
index against its own structure, and join the resulting series so the
new basket picks up exactly where the old one left off:

```r
old_span <- window(elementals, end = link_period)
new_span <- window(elementals, start = link_period + 1)

old_agg <- aggregate(old_span, old_pias)
new_agg <- aggregate(new_span, new_pias)

# chain() picks up from 1 by default; scale the new basket's chained
# series onto the old basket's level at the link period with `link`
combined <- stack(chain(old_agg), chain(new_agg, link = chain(old_agg)[, link_period]))
```

The `link_period` must be common to both spans (an overlap period) so
the new basket's index can be re-based onto the old one's level before
the two series are stacked into one continuous, comparable time series.

## Multi-dimensional aggregation (industry × region, industry × stratum...)

Two different tools depending on whether the dimensions should be
**nested** (one always sits below the other, e.g. sampling stratum
inside industry, mainly so imputation respects both) or **crossed**
(you want index values for *every combination*, e.g. industry × region):

```r
# Nest: combine_classifications() stacks dimensions into one hierarchy
nested <- combine_classifications(industry_levels, region_levels)
pias <- aggregation_structure(nested, weights)

# Cross: interact_classifications() gives every combination; aggregate
# the same elementary index against each one separately, then merge
combos <- interact_classifications(industry_levels, region_levels)
pias_list <- lapply(combos, aggregation_structure, weights = weights)
results <- lapply(pias_list, \(p) aggregate(elementals, p, include_ea = FALSE))
all_combos <- Reduce(merge, results)
```

`include_ea = FALSE` in the crossed case avoids re-listing the same
elementary aggregates once per combination — you only want the
aggregated (combination-level) rows out of each call before merging.

## Matrix aggregation (speed, and checking imputation shares)

When there's no missing data, aggregation is just matrix multiplication
and is much faster than `aggregate()` for large structures:

```r
agg_values <- as.matrix(pias) %*% as.matrix(elementals)     # dense
agg_values <- as.matrix(pias, sparse = TRUE) %*% as.matrix(elementals)  # large pias
```

The same trick checks how much of each aggregate's weight rests on
imputed elementary values — multiply the (0/1) membership matrix by the
missingness matrix and normalize by row sums:

```r
membership <- as.matrix(pias) > 0
imputed_share <- (membership %*% is.na(elementals)) / rowSums(membership)
```

## Superlative aggregation with time-varying weights (Fisher, Paasche...)

`aggregate(x, pias, pias2 = pias2)` works directly when one fixed pair
of weight sets (e.g. base-period and current-period) applies to the
*whole* series. When weights change every period — the normal case —
split the index and the weights by period, aggregate each period against
its own pair of structures, then restack into one series:

```r
elementals_list <- unstack(elementals)                       # one index per period
pias_list <- lapply(period_weights, aggregation_structure, x = classification)
pias2_list <- lapply(period_weights2, aggregation_structure, x = classification)

fisher_by_period <- Map(
  aggregate, elementals_list, pias_list,
  pias2 = pias2_list, MoreArgs = list(order = 1)
)

fisher <- Reduce(stack, fisher_by_period)
```

`order = 1` combined with `pias`/`pias2` gives Fisher (quadratic mean of
order 2, i.e. geometric mean of a Laspeyres and a Paasche);
`order = -1` gives the reverse pairing. Drop `pias2` and keep `order`
alone for an ordinary (single-structure) superlative-style formula, e.g.
`order = -1` for a Paasche-type aggregate.

## Subperiod aggregation (monthly → quarterly/annual)

```r
annual <- mean(chain(quarterly_index), window = 4)
```

Non-overlapping windows of `window` subperiods are averaged (arithmetic
by default; pass `order` for another generalized mean, and `weights` —
often a matrix, one row per index value and one column per period — for
unequal subperiod weights). An incomplete trailing window is dropped
with a warning, so make sure the series length is a multiple of
`window` if every subperiod must be used. Aggregation and subperiod
averaging commute under the same generalized-mean order, so annual
aggregate weights can be price-updated from an annual index built this
way with the ordinary `update(pias, annual_index)` — no special-casing
needed just because the index passed through `mean()` first.

## Merging multiple data sources

When one elementary aggregate is built differently from the rest (e.g.
scanner/transactions data via `geks_index()` + `splice_index()` instead
of the usual survey-based `elementary_index()`), turn it into a matching
`piar_index` and merge it into the regular collection before aggregating:

```r
scanner_relatives <- splice_index(
  geks_index(price, quantity, period, product)
)
scanner_index <- as_index(scanner_relatives, chainable = FALSE) |>
  set_levels("scanner_ea")

combined <- merge(survey_elementals, scanner_index)
aggregate(combined, pias)
```

`merge()` requires both objects to cover the same time periods and
coerces `y` to match `x`'s chainable/direct class; percent-change
contributions may not sum exactly across the merged boundary since the
two sources compute them independently.

## Product- and index-level contributions

Product-level contributions need `contrib = TRUE` set when the index
was built and aggregated:

```r
elementals <- elementary_index(relative ~ period + ea, ..., contrib = TRUE)
aggregated <- aggregate(elementals, pias, contrib = TRUE)   # contrib = TRUE is the default here
contrib(aggregated, level = "top")
contrib2DF(aggregated, levels = c("top", "level2"))
```

For *index-level* contributions (how much did one level of the hierarchy
contribute to a level above it) without needing product-level data —
useful after `cut()`-ing an aggregation structure down to fewer levels —
use `set_contrib_from_index()`, which sets every contribution to
`index value - 1`:

```r
collapsed_pias <- cut(pias, level = 2)
collapsed <- aggregate(elementals, collapsed_pias) |> set_contrib_from_index()
contrib(collapsed, level = 1)
```

## Adjusting annual weights to a price-reference period

Expenditure weights are usually collected for a full year, but a
generalized-mean aggregation needs weights valued at the index's price-
reference period. The standard fix is to price-update the raw annual
weights with the (chained) elementary index up to that period before
building the final `piar_aggregation_structure`, using the same
`update()` mechanism `aggregate()` uses internally to roll weights
forward one period at a time:

```r
preliminary_pias <- aggregation_structure(classification, annual_weights)
preliminary_index <- aggregate(elementals, preliminary_pias)
pias <- update(preliminary_pias, preliminary_index, period = reference_period)
```

If the price-reference period itself has imputed or missing elementary
values that depend on the updated weights, this can need iterating
(rebuild `preliminary_index`/`pias` again from the updated weights) until
the weights stop changing materially between iterations.

## Decomposing indexes into contributions

`contrib = TRUE` in `elementary_index()`/`aggregate()` is really calling
`transmute_weights()`/`transmute_weights2()` under the hood with
`to = 1` (additive/percent-contribution weights). Reach for these
directly to build a custom decomposition — e.g. a percent-change
contribution for a superlative (nested-mean) index, or a multiplicative
(`to = 0`) rather than additive breakdown:

```r
# additive (percent-point) contributions of relatives to a plain
# generalized-mean index of order `r`
w <- transmute_weights(relative, weights, order = r, to = 1)
contributions <- w * (relative - 1)   # sums to (index - 1)

# for a nested (e.g. Fisher) index, use transmute_weights2() instead
w2 <- transmute_weights2(relative, weights = list(w0, w1), order = c(1, -1),
                          outer_order = 0, to = 1)
```
