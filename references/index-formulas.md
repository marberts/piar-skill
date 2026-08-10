# Index-number formula cookbook

`elementary_index()` and `aggregate()` accept any `order` (the exponent
of the generalized mean) and `weights`; combined with the low-level
`gmean()`/`nested_gmean()` machinery (see `functions.md`), this covers
essentially every standard bilateral index-number formula. This file maps
named formulas to the exact call. Formulas needing more than a single
`order`/`weights` pair (Fisher, Törnqvist, Sato-Vartia, Walsh...) are
built with `gmean()`/`nested_gmean()`/`scale_weights()`/`emean()` first,
then handed to `elementary_index()`/`aggregate()` via `as_index()` or
used as a one-off calculation — see `vignettes.md` § Superlative
aggregation for wiring a two-weight formula into a full, period-varying
`piar_index` workflow.

Setup used throughout (period-over-period; `back_price`/`back_quantity`
are the previous period's values for the same product, joined with
`back_period()`):

```r
library(piar)

prices[c("back_price", "back_quantity")] <-
  prices[back_period(prices$period, prices$product), c("price", "quantity")]
relative <- price_relative(prices$price, prices$period, prices$product)
```

## Single generalized mean (one `order` + one `weights`)

These plug directly into `elementary_index(..., order = , weights = )`
or `aggregate(..., order = )` (with `weights` coming from the
aggregation structure). `weights` need not be pre-normalized — `gmean()`
scales any weights to sum to 1 internally.

| Formula | `order` | `weights` |
|---|---|---|
| Carli | 1 | none (equal) |
| Jevons | 0 | none (equal) — `elementary_index()`'s default |
| Coggeshall | -1 | none (equal) |
| Dutot | 1 | `back_price` |
| Laspeyres | 1 | `back_price * back_quantity` |
| Paasche | -1 | `price * quantity` |
| Palgrave | 1 | `price * quantity` |
| Geometric Laspeyres | 0 | `back_price * back_quantity` |
| Geometric Paasche | 0 | `price * quantity` |
| Harmonic Laspeyres | -1 | `back_price * back_quantity` |
| Lloyd-Moulton (CES, elasticity `sigma`) | `1 - sigma` | `back_price * back_quantity` |

E.g. Laspeyres: `gmean(relative, weights = back_price * back_quantity, order = 1)`,
or equivalently `elementary_index(relative ~ period + ea, weights = back_price * back_quantity, order = 1)`.

The Lloyd-Moulton row is the standard result that a CES cost-of-living
index with elasticity of substitution `sigma` is a base-weighted
generalized mean of relatives of order `1 - sigma` (`sigma = 0` reduces
to Laspeyres; `sigma = 1`, taken as a limit, gives geometric Laspeyres).

## Formulas needing two weighted means (`nested_gmean()`)

```r
nested_gmean(x, weights = list(NULL, NULL), order = c(1, -1),
             outer_weights = NULL, outer_order = 0, na.rm = FALSE)
```

| Formula | inner `order` | inner `weights` | `outer_order` |
|---|---|---|---|
| Fisher | `c(1, -1)` | `list(back_price*back_quantity, price*quantity)` | 0 (geometric) — `nested_gmean()`'s default |
| Drobisch | `c(1, -1)` | `list(back_price*back_quantity, price*quantity)` | 1 (arithmetic) |
| CSWD (Carruthers-Sellwood-Ward-Dalén) | `c(1, -1)` | `list(NULL, NULL)` (equal) | 0 (geometric) |

Fisher is exactly `nested_gmean()`'s default: the geometric mean of a
Laspeyres and a Paasche. Drobisch is the same two inner means combined
with a simple average instead (`outer_order = 1`). CSWD is the same
geometric-mean-of-two-means construction as Fisher but with unweighted
(equal-weight) Carli and harmonic means as the two inputs, rather than
expenditure-weighted Laspeyres/Paasche.

## Formulas from expenditure-share weights (`scale_weights()`, `emean()`)

Törnqvist and Sato-Vartia both need each period's raw expenditure
normalized to shares *separately* before combining — passing raw,
un-normalized weights straight into `gmean()`'s single `weights=`
argument is wrong here, because `gmean()` only normalizes the *combined*
weight vector, not each period's contribution to it on its own:

```r
s0 <- scale_weights(back_price * back_quantity)   # base-period expenditure shares
s1 <- scale_weights(price * quantity)             # current-period expenditure shares

# Törnqvist: geometric mean of relatives, weighted by the arithmetic
# mean of the two periods' expenditure shares
tornqvist <- gmean(relative, weights = (s0 + s1) / 2, order = 0)

# Sato-Vartia: geometric mean of relatives, weighted by the logarithmic
# mean of the two periods' expenditure shares (then re-normalized, since
# a logarithmic mean of two share vectors need not itself sum to 1)
sv_weights <- scale_weights(emean(s0, s1, order = c(0, 1)))
sato_vartia <- gmean(relative, weights = sv_weights, order = 0)
```

`emean(x, y, order = c(0, 1))` is the logarithmic mean by default — the
exact object the Sato-Vartia weights are built from.

## Formulas from quantity-averaging weights

Walsh and Marshall-Edgeworth build weights directly from base- and
current-period quantities rather than expenditure shares, then plug into
a single (order 1) weighted arithmetic mean of relatives:

```r
# Walsh: weight by base price times the geometric mean of the two periods' quantities
walsh_weights <- back_price * sqrt(back_quantity * quantity)
walsh <- gmean(relative, weights = walsh_weights, order = 1)

# Marshall-Edgeworth: weight by base price times the sum of the two periods' quantities
me_weights <- back_price * (back_quantity + quantity)
marshall_edgeworth <- gmean(relative, weights = me_weights, order = 1)

# Geary-Khamis (bilateral form): weight by base price times the harmonic
# mean of the two periods' quantities
hq <- 2 * back_quantity * quantity / (back_quantity + quantity)
geary_khamis <- gmean(relative, weights = back_price * hq, order = 1)
```

## Beyond this file

A handful of rarer formulas covered in the package's own vignette
(Theil, Rao, Martini, Balk-Walsh, and the "AG mean" decomposition) build
on the same `gmean()`/`nested_gmean()`/`transmute_weights()` primitives
but aren't reproduced here to avoid guessing at exact call details from
memory. If the package is installed, `vignette("index-number-formulas")`
has the authoritative, runnable version of everything above plus those
additional formulas, fully offline.
