# piar function reference (v0.10.1)

Full signatures for every exported function, grouped as in the package's
own reference index. This is a lookup table, not a tutorial — see
`../SKILL.md` for the core workflow and `vignettes.md` for worked
patterns. Everything here is also available offline via `?function_name`
once the package is installed.

## Calculate price indexes

```r
elementary_index(x, ...)
# numeric method
elementary_index(x, ..., period = NULL, ea = NULL, weights = NULL,
                  product = NULL, chainable = TRUE, na.rm = FALSE,
                  contrib = FALSE, order = 0)
# data frame method
elementary_index(x, formula, ..., weights = NULL, product = NULL)
elemental_index(x, ...)   # identical alias
```
Make elementary/elemental price indexes from price relatives (numeric
vector or data frame + formula `relative ~ period + ea`). `order`: 0 =
geometric (Jevons, default), 1 = arithmetic (Carli-type), -1 = harmonic
(Coggeshall-type). Returns a `piar_index`.

```r
as_index(x, ...)
# matrix method
as_index(x, ..., chainable = TRUE, contrib = FALSE)
# data frame method
as_index(x, ..., contrib = FALSE)
# chainable_piar_index / direct_piar_index / mts methods also exist
```
Coerce pre-computed index values (matrix: rows = levels, columns =
periods; data frame: reverses `as.data.frame()`; `mts`) into a
`piar_index`. If `x` is already an index, returned unchanged when the
`chainable` class matches, chained/unchained otherwise.

```r
# S3 methods for chainable_piar_index / direct_piar_index
aggregate(x, pias, ..., pias2 = NULL, na.rm = FALSE, contrib = TRUE,
          order = 1, include_ea = TRUE,
          duplicate_contrib = c("sum", "make.unique"), impute_rules = NULL)
```
Aggregate elementary indexes per a `piar_aggregation_structure`. See
`../SKILL.md` § 4 for the full argument breakdown, including the
`pias`/`pias2` superlative-index path.

```r
# S3 methods for chainable_piar_index / direct_piar_index
mean(x, ..., weights = NULL, window = NULL, na.rm = FALSE, contrib = TRUE,
     order = 1, duplicate_contrib = c("sum", "make.unique"))
```
Aggregate an index over non-overlapping windows of subperiods (e.g.
monthly → quarterly). `window` defaults to averaging over all periods in
`x`; an incomplete trailing window is dropped with a warning. `weights`
is often given as a matrix (row per index value, column per period).

## Manipulate price indexes

```r
chain(x, ...)
# chainable_piar_index method
chain(x, ..., link = NULL)
unchain(x, ...)
# direct_piar_index method
unchain(x, ..., base = NULL)
rebase(x, ...)
# direct_piar_index method
rebase(x, ..., base = NULL)
```
`chain()`: cumulative product of period-over-period values → fixed-base
series (optionally spliced onto an existing series via `link`, a numeric
vector of link values per level; default is a no-op link of 1s).
`unchain()`: inverse (successive-period division). `rebase()`: divide by
the value(s) at a new base period (`base` can be a period-name string or
a numeric vector, e.g. `chained[, "202004"]`). All three drop percent-
change contributions and are no-ops on the "wrong" index type
(`chain()` on a direct index, `unchain()`/`rebase()` on a chainable one).

```r
# chainable_piar_index / direct_piar_index methods
merge(x, y, ...)
```
Combine two indexes with common time periods (index values and, if
present, contributions), coercing `y` to match `x`'s chainable/direct
class. Useful when different elementary aggregates come from different
data sources or formulas.

```r
# chainable_piar_index / direct_piar_index methods
stack(x, ..., <further indexes>)
unstack(x, ...)
```
`unstack()` splits a multi-period index into a list of one-period
indexes (safer than manually slicing when there's missing data);
`stack()` appends one index series onto another for the *same* levels —
the core map-reduce pair for period-varying aggregation weights and for
splicing basket transitions.

```r
# S3 methods for class 'piar_index'
`[`(x, i, j, ...)
`[<-`(x, i, j, ..., value)
```
Extract/replace like a matrix (rows = levels, columns = periods), but
dimensions are never dropped — always returns another index object, even
for one level/period. Subscripting with a matrix isn't supported.

```r
# S3 methods for class 'piar_index'
window(x, start = NULL, end = NULL, ...)
`window<-`(x, start = NULL, end = NULL, ..., value)
```
Extract/replace a contiguous span of time periods. `start`/`end` default
to the first/last period of `x`.

```r
# S3 methods for class 'piar_index'
head(x, ...)
tail(x, ...)
```
First/last parts of an index (standard `head`/`tail` semantics over
time periods).

```r
contrib(x, level = NULL, period = NULL, pad = 0)
contrib2DF(x, levels = NULL, period = NULL)
contrib(x, level = NULL, period = NULL) <- value
set_contrib(x, level = NULL, period = NULL, value)     # pipe-friendly alias
set_contrib_from_index(x)
```
`contrib()`: matrix of percent-change contributions (row per product,
column per period) for one `level` (default: first level, usually top).
`contrib2DF()`: long data frame (`period`, `level`, `product`, `value`),
accepts multiple `levels`. Replacement forms overwrite with a matrix
(row per product, column per period; recycled across periods).
`set_contrib_from_index()` sets every contribution to `index value - 1`
— useful to re-derive contributions of one level to another after
`cut()`-ing an aggregation structure, since it doesn't need product-level
data.

```r
# S3 method for class 'piar_index'
split(x, f, ...)
`split<-`(x, ..., value)
```
Split an index into groups of levels (and reassemble via the
replacement form).

```r
# S3 method for class 'piar_index'
levels(x)
`levels<-`(x, value)
set_levels(x, value)          # pipe-friendly alias
```
Get/set the level (row) names of an index.

```r
# S3 method for class 'piar_index'
time(x)
`time<-`(x, value)
set_time(x, value)            # pipe-friendly alias
start(x)
end(x)
ntime(x)
```
Get/set time periods; `start()`/`end()`/`ntime()` are convenience
accessors for the first/last period and the period count.

```r
# S3 method for class 'piar_index'
as.data.frame(x, row.names = NULL, optional = FALSE, ...,
              contrib = FALSE, stringsAsFactors = FALSE)
as.matrix(x, ...)
```
`as.data.frame()`: long format, columns `period`, `level`, `value` (plus
list-column `contrib` if `contrib = TRUE`). `as.matrix()`: rows = levels,
columns = periods. `as_index()` reverses either.

```r
# S3 method for class 'piar_index'
as.ts(x, ...)
```
Coerce to a (multiple) time-series object.

```r
# S3 method for class 'piar_index'
is.na(x)
anyNA(x)
```
Logical matrix (or scalar) of missingness, one row per level, one column
per period.

## Manipulate prices

```r
impute_prices(x, ...)
# matrix method (two-column: current price, back price)
impute_prices(x, period, product, ..., ea = NULL, weights = NULL,
              pias = NULL, order = c(0, 1),
              method = c("overall-mean", "carry-forward"), impute_rules = NULL)
# numeric method
impute_prices(x, period, product, ..., ea = NULL, weights = NULL,
              pias = NULL, order = c(0, 1),
              method = c("overall-mean", "carry-forward", "carry-backward"),
              impute_rules = NULL)
# data frame method
impute_prices(x, formula, ..., ea = NULL, weights = NULL)
```
`order` is `c(elementary_order, aggregation_order)`, defaulting to
geometric elementary / arithmetic aggregation. `pias` defaults to
imputing from elementary indexes only (not recursively up the
hierarchy). The matrix method (two columns: current price, back price)
imputes the current and back price independently, since with a plain
numeric vector these are necessarily the same value.

```r
price_relative(x, ...)
# numeric method
price_relative(x, period, product, ...)
# data frame method
price_relative(x, formula, ...)   # price ~ period + product
```
Period-over-period price relatives, named by `product`.

```r
back_period(period, product = NULL, match_first = TRUE, offset = 1L)
```
Returns *positions* (indices into your price/quantity vector) of the
back period for each transaction, not prices themselves. `offset = 1`
(default) = one period back; `offset = nlevels(period)` = the base
period. `match_first = TRUE` lets first-period products match with
themselves (no back period). Change the reference period with
`relevel(period, "<new base>")` before calling. If several rows share a
period-product pair, resolves to the first matching row in the previous
period.

```r
outliers(x, upper, lower = upper,
         method = c("quartile", "resistant-fences", "kimber", "robust-z", "tukey"),
         scale = 0, quantile_type = 7)
hb_transform(x)
```
Logical vector, `TRUE` where `x` (usually price relatives) falls outside
`[b_l(x) - lower*l(x), b_u(x) + upper*u(x)]`. Method table (b = center,
l/u = lower/upper dispersion):

| method | b_l | b_u | l | u |
|---|---|---|---|---|
| quartile (default) | Q2 | Q2 | Q2-Q1 | Q3-Q2 |
| resistant-fences | Q1 | Q3 | Q3-Q1 | Q3-Q1 |
| kimber | Q1 | Q3 | Q2-Q1 | Q3-Q2 |
| robust-z | Q2 | Q2 | MAD | MAD |

`scale` (0 to 1) floors the minimum dispersion as a fraction of the
median — useful since relatives cluster around 1. `hb_transform()`
applies the Hidiroglou-Berthelot transformation beforehand.

## Multilateral indexes

```r
geks_index(price, quantity, period, product,
           index_formula = <Fisher, satisfying time-reversal>,
           window = nlevels(period), n = window - 1L, order = 0,
           match_method = c("all", "back-price"))
```
Generalized inter-temporal GEKS index over a rolling `window`.
`index_formula` needs arguments `p1, p0, q1, q0` and must satisfy the
time-reversal test (Törnqvist, Fisher, Walsh are typical choices).
Returns a list of named numeric vectors, one per window. `n` controls
how many trailing periods of each window's series to keep (default:
all). `match_method = "back-price"` is faster with heavy product
imbalance.

```r
splice_index(x, periods = NULL, initial = NULL, published = FALSE)
```
Splice a list of equal-length rolling-window period-over-period series
(as from `geks_index()`) into one fixed-base series. `periods` unset =
mean splice (average over all splice points); a single integer = that
window position (`1` = window splice, `length(window)` = movement
splice). `published = TRUE` splices against the already-published series
instead of the recalculated one, preserving within-window movement.

## Aggregation structure

```r
aggregation_structure(x, weights = NULL)
```
`x`: list of character vectors, top level to elementary aggregates
(last vector, no duplicates). `weights`: for the elementary aggregates
only; default equal. See `../SKILL.md` § 3 for the nesting requirements.

```r
expand_classification(x, width = 1L, pad = NA)
interact_classifications(..., sep = ":")
```
`expand_classification()`: split fixed-width digit-wise codes (e.g.
NAICS/SIC) into one character vector per hierarchy level. `width` can be
a vector (recycled to the longest code) for uneven digit groupings.
`interact_classifications(...)`: cross several `expand_classification()`-
style lists to get every combination as a list of lists (one
aggregation structure per combination) — see `vignettes.md` §
Multi-dimensional aggregation.

```r
split_classification(x, split, ..., sep = ".", pad = NA)
```
Like `expand_classification()` but splits on a delimiter regex (e.g.
COICOP codes such as `"01.1.1"`) instead of fixed widths.

```r
combine_classifications(..., sep = ".")
```
Stack/nest multiple classifications (each as made by
`expand_classification()`/`split_classification()`) into one combined
hierarchy, one after another — contrast with `interact_classifications()`
above, which crosses rather than nests.

```r
as_aggregation_structure(x, ...)
# default method
as_aggregation_structure(x, ..., weights = NULL)
# data frame / matrix methods (weights = last column, no separate arg)
```
Coerce a table (columns: top level → ... → elementary aggregate →
weight) directly into a `piar_aggregation_structure`.

```r
# S3 method for class 'piar_aggregation_structure'
as.matrix(x, ..., sparse = FALSE)
as.data.frame(x, row.names = NULL, optional = FALSE, ...)
```
`as.matrix()`: an aggregation matrix such that
`matrix %*% elementary_index_matrix` gives the aggregated index; pass
`sparse = TRUE` (a `Matrix::dgCMatrix`) for large structures — this is a
distinct, faster aggregation path from calling `aggregate()`, but it
cannot handle missing elementary values. `as.data.frame()` reverses
`aggregation_structure()`/`as_aggregation_structure()`.

```r
# S3 method for class 'piar_aggregation_structure'
weights(object, ..., ea_only = TRUE, na.rm = FALSE)
`weights<-`(object, value)
set_weights(object, value)    # pipe-friendly alias
```
Elementary-aggregate weights (named vector) by default; `ea_only =
FALSE` returns a list of aggregated weights for every level.

```r
levels(x)   # S3 method for class 'piar_aggregation_structure'
```
Named list of character vectors, one per level of the hierarchy.

```r
# S3 method for class 'piar_aggregation_structure'
update(object, index, ..., period = NULL, order = 1)
```
Price-update the weights in `object` using a fixed-base (direct)
`index` (usually an aggregated index from `aggregate()`). `period`
defaults to the last period in `index`; `order` should match the order
used to build `index` (1 = arithmetic, the default).

```r
# S3 method for class 'piar_aggregation_structure'
cut(x, level, ..., na.rm = FALSE, upper = TRUE)
```
Keep only the part of the hierarchy above (`upper = TRUE`, default) or
below (`upper = FALSE`) a given `level` (a positive integer counting
from the top, `1` = the topmost level). When cutting above, weights for
what's dropped are summed into the new bottom (elementary) level.

```r
is_aggregation_structure(x)
```
Test if `x` inherits from `piar_aggregation_structure`.

## Index objects

`piar_index` is a virtual list-S3 class with components `index` (matrix,
rows = levels, columns = periods), `contrib` (list-matrix or `NULL`),
`levels` (character vector), `time` (character vector). Two concrete
subclasses share this structure but differ in their methods:

- `chainable_piar_index` — period-over-period; can be chained.
- `direct_piar_index` — fixed-base; can be unchained/rebased.

```r
is_index(x)
is_chainable_index(x)
is_direct_index(x)
```
Test object type.

## Mathematical machinery (low-level)

```r
gmean(x, weights = NULL, order = 1, na.rm = FALSE)
```
Weighted generalized/power/Hölder mean. `order`: 0 = geometric, 1 =
arithmetic, -1 = harmonic; any finite value is valid. Weights are scaled
to sum to 1. Zeros/`Inf` in `x` follow the Hardy-Littlewood-Pólya
convention (mean → 0 for `order < 0`, → `Inf` for `order > 0`, given
strictly positive weights).

```r
nested_gmean(x, weights = list(NULL, NULL), order = c(1, -1),
             outer_weights = NULL, outer_order = 0, na.rm = FALSE)
```
Outer generalized mean (default: geometric, i.e. `outer_order = 0`) of
two inner generalized means (default orders 1 and -1, i.e. arithmetic
and harmonic — this default is exactly the Fisher index).

```r
transmute_weights(x, weights = NULL, order = 0, to = 1, mean = NA)
```
Reweight so that `gmean(x, w, order)` numerically equals
`gmean(x, transmute_weights(x, w, order, to), to)`. `to = 1` (default)
→ additive/percent-contribution weights; `to = 0` → multiplicative
weights. Generalizes the classic Balk (2008) arithmetic/geometric
decompositions to any pair of orders.

```r
transmute_weights2(x, weights = list(NULL, NULL), order = c(1, -1),
                    outer_weights = NULL, outer_order = 0, to = 1,
                    pivot = outer_order)
```
Same idea for a *nested* generalized mean (e.g. Fisher): returns weights
so `gmean(x, transmute_weights2(...), to)` equals
`nested_gmean(x, weights, order, outer_weights, outer_order)`. The core
tool for constructing Fisher-index weights as a single generalized mean,
and for Fisher/superlative percent-change contributions.

```r
scale_weights(x)
```
Scale a non-negative vector (with at least one non-zero element) to sum
to 1; propagates existing `NA`s.

```r
update_weights(x, weights = NULL, order = 1)
```
Factor weights so `gmean(x*y, w) == gmean(x, w) * gmean(y, update_weights(x, w))`
— the mechanism behind chaining a generalized-mean index (and what
`aggregate()` uses internally to price-update `pias` each period).

```r
emean(x, y, order = c(0, 1), tol = .Machine$double.eps^0.5)
```
Component-wise extended (Stolarsky) mean of `x` and `y`; default is the
ordinary logarithmic mean. Setting one of `order` to 1 gives the
generalized logarithmic mean; other pairs recover the arithmetic,
geometric, harmonic, quadratic, Heronian, and centroidal means as
special cases (see `references/index-formulas.md` for the Sato-Vartia
formula, which uses this directly). `x == y` (within `tol`) returns `x`.
