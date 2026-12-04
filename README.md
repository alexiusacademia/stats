# stats

Statistics for [Tessel](https://tessel-lang.syncster.dev) programs:

- describing data
- the common probability distributions
- regression with standard errors and intervals
- hypothesis tests
- flood frequency analysis, including the full Bulletin 17B procedure

It is checked against SciPy and NumPy, or against 40-digit arithmetic where
SciPy itself is off in the last digits.

```tessel
import stats

fn main() {
    // Yearly peak discharges (m³/s).
    let peaks = [320.0, 410.0, 280.0, 515.0, 390.0, 610.0, 350.0, 450.0, 295.0, 480.0, 365.0, 540.0]
    let gumbel = stats.fitGumbel(peaks)
    let lp3 = stats.fitLogPearsonIII(peaks)
    print("100-year flood: Gumbel {stats.returnLevel(gumbel, period: 100.0)}, log-Pearson III {stats.returnLevel(lp3, period: 100.0)}")
    print("600 m³/s comes once in {stats.returnPeriod(lp3, 600.0)} years")
}
```

```text
100-year flood: Gumbel 742.0564353412894, log-Pearson III 731.1019425493951
600 m³/s comes once in 17.002872165254903 years
```

## Using it

Add it to a project (Tessel 0.25 or later):

```sh
tessel add stats
```

then `import stats` and call its functions as `stats.mean(…)`. Functions
that need more data than they're given return `NaN` instead of stopping
the program. For example, an empty list has no mean, and one value has no
sample variance.

## Describing data

| Function | |
|---|---|
| `mean(xs)`, `median(xs)` | The average and the middle value. |
| `weightedMean(xs, weights:)`, `geometricMean(xs)`, `harmonicMean(xs)` | Other averages. |
| `variance(xs)`, `sd(xs)` | The sample variance and standard deviation (divided by n - 1). Add `population: true` to divide by n. |
| `standardError(xs)`, `coefficientOfVariation(xs)` | sd / √n, and sd / mean. |
| `skewness(xs)`, `kurtosis(xs)` | The adjusted sample skew and excess kurtosis, as Excel's SKEW and KURT and Bulletin 17 compute them. |
| `quantile(xs, p)`, `quantiles(xs, ps)`, `iqr(xs)` | Quantiles by linear interpolation, the same as Excel's PERCENTILE.INC, R's type 7 and NumPy's default. |
| `ranks(xs)`, `zScores(xs)` | Ranks (ties share the mean rank) and standard scores. |
| `covariance(x, y)`, `correlation(x, y)`, `spearman(x, y)` | How two lists vary together. |
| `describe(xs)` | A `Summary`: `count`, `mean`, `sd`, `min`, `q1`, `median`, `q3`, `max`, `skewness`, `kurtosis`. |
| `lMoments(xs)` | `l1`, `l2`, `t3` (L-skewness), `t4` (L-kurtosis). |

```tessel
let s = stats.describe([3.0, 1.0, 4.0, 1.0, 5.0, 9.0, 2.0, 6.0])
print("{s.median}, {s.q3 - s.q1}")   // 3.5, 3.5
```

## Distributions

Each distribution is a struct that holds its parameters. They all have:

- `pdf(x)`: the density at x.
- `cdf(x)`: the chance of a value at or below x.
- `survival(x)`: the chance of a value above x, which stays accurate when it
  is tiny.
- `quantile(p)`: the inverse of `cdf`.
- `mean`, `variance` and `sd`.

| Distribution | Parameters |
|---|---|
| `Normal` | `mean` (0), `sd` (1) |
| `LogNormal` | `mu`, `sigma`: the mean and sd of ln(x) |
| `StudentT` | `df` |
| `ChiSquared` | `df` |
| `FisherF` | `df1`, `df2` |
| `Gamma` | `shape`, `scale` (1) |
| `Beta` | `a`, `b` |
| `Exponential` | `rate` (1) |
| `Uniform` | `low` (0), `high` (1) |
| `Weibull` | `shape`, `scale` (1) |
| `Gumbel` | `location`, `scale` |
| `GEV` | `location`, `scale`, `shape`. The shape's sign follows Hosking: above 0 means an upper bound. |
| `PearsonIII` | `mean`, `sd`, `skew` |
| `LogPearsonIII` | `mu`, `sigma`, `skew` of log10(x). No `mean` or `variance`. |

They all conform to the `Distribution` interface, so `sample(d, count:)`,
`ksTest`, `returnLevel` and `returnPeriod` take any of them.

```tessel
print(stats.Normal().quantile(0.975))                   // 1.9599639845400558
print(stats.StudentT(df: 10.0).quantile(0.975))         // 2.2281388519862757
print(stats.Normal(mean: 100.0, sd: 15.0).cdf(130.0))   // 0.9772498680518208
```

`Poisson(rate:)` and `Binomial(trials:p:)` count events. Their
`probability(k)`, `cdf(k)` and `survival(k)` take an `Int`, and
`quantile(p)` returns one.

```tessel
// Storms average 2.5 a year: the chance of a year with none.
print(stats.Poisson(rate: 2.5).probability(0))   // 0.0820849986238988
```

The special functions underneath are public too:

- `logGamma`, `gamma` and `logBeta`
- `digamma` and `trigamma`
- `gammaP` and `gammaQ` (regularized incomplete gamma)
- `betaI` (regularized incomplete beta)
- `erf` and `erfc`

![The normal density with Student's t for 1, 3 and 10 degrees of freedom: the fewer the degrees of freedom, the lower the peak and the heavier the tails](docs/distributions.png)

![Binomial probabilities for 20 trials at 0.3 beside Poisson probabilities for a rate of 6: the binomial is narrower around 6](docs/counts.png)

## Regression

`linearFit(x:y:)` fits a straight line. It returns a `LinearFit` with:

- `slope`, `intercept`, `r` and `rSquared`
- the residual `standardError`
- `slopeError` and `interceptError`
- `predict(x)` and `slopePValue()`
- 95% intervals by default: `slopeInterval()`, `interceptInterval()`,
  `meanInterval(x)` (where the line is) and `predictionInterval(x)` (where
  a new point will fall)

```tessel
let fit = stats.linearFit(x: [1.0, 2.0, 3.0, 4.0, 5.0], y: [2.0, 4.0, 5.0, 4.0, 5.0])
print("y = {fit.intercept} + {fit.slope} x")   // y = 2.2 + 0.6 x
let band = fit.predictionInterval(6.0, confidence: 0.9)
```

![Concrete strength falling with the water–cement ratio: fifteen tests, the fitted line, the narrow 95% band for the line and the wider 95% band for a new test](docs/regression.png)

`regression(x:y:)` fits several variables at once. Each row of `x` is one
observation. It solves by Householder QR, so nearly collinear data keeps
its precision. The `Regression` it returns has:

- `coefficients`, starting with the intercept
- `standardErrors`, `tValues` and `pValues`
- `rSquared` and `adjustedRSquared`
- `fStatistic` and `fPValue`
- `residuals` and `covariance`
- `predict(row)` and `interval(i)`
- `fitted`, which is false when there are fewer rows than coefficients or a
  column depends on the others

Add `intercept: false` to fit through the origin.

`polynomialFit(x:y:degree:)` fits a curve, such as a rating curve. It
returns `coefficients` c0, c1, …, `predict(x)` and the full `regression`.

For y = a·e^(bx) or y = a·x^b, fit a line to the logarithms.

## Hypothesis tests

Each test returns a `TestResult` with `statistic`, `df`, `df2` (F tests
only) and `pValue`. `rejects()` checks the p-value against 0.05, or pass
your own level as `rejects(alpha: 0.01)`.

| Function | Tests whether |
|---|---|
| `tTest(xs, mean:)` | The mean differs from a value. |
| `tTest2(a, b)` | Two means differ (Welch). Add `equalVariances: true` for Student's pooled test. |
| `pairedTTest(a, b)` | Paired measurements differ. |
| `chiSquareTest(observed:expected:)` | Counts fit the expected counts. |
| `independenceTest(table)` | A table's rows and columns are related. |
| `anova(groups)` | Several group means differ (one-way). |
| `correlationTest(x, y)` | A correlation differs from zero. |
| `ksTest(xs, d)` | Data could come from a distribution: the Kolmogorov–Smirnov test. The p-value is exact up to 10000 values (Marsaglia, Tsang and Wang's method). |

The t tests and `correlationTest` take `alternative:`. It is `.twoSided` by
default, or `.less` or `.greater`. `meanInterval(xs)` gives a confidence
interval for the mean.

```tessel
// Is the average concrete strength (MPa) below the specified 28?
let r = stats.tTest([27.1, 28.3, 26.4, 27.8, 26.9, 27.5], mean: 28.0, alternative: .less)
print(r.pValue)      // 0.03038644285267626
print(r.rejects())   // true
```

![A sample of 25 yield strengths as a step curve beside the fitted normal curve, with the largest gap between them, D = 0.185, marked in red; p = 0.318](docs/ks.png)

## Frequency analysis

**Fitting a distribution:** each `fit…` function takes a list of values
and returns the distribution. Those with a `method:` can fit by
`.moments`, `.lMoments` or `.maximumLikelihood`.

| Function | Methods | Default |
|---|---|---|
| `fitNormal`, `fitLogNormal`, `fitExponential` | Moments | |
| `fitGamma` | All three. L-moments uses Hosking's approximation for the shape. | Moments |
| `fitGumbel` | All three | Moments |
| `fitGEV` | All three. L-moments uses Hosking's approximation for the shape. Likelihood starts from the L-moment fit. | L-moments |
| `fitWeibull` | All three | Likelihood |
| `fitPearsonIII` | Moments | |
| `fitLogPearsonIII` | Moments of the log10 values. Pass `skew:` to use your own skew instead of the sample's. | |

**Reading values off a fitted distribution:**
- `returnLevel(d, period: T)` is the T-year value.
- `returnPeriod(d, value)` is the return period of a value.
- `frequencyFactor(skew:period:)` is Pearson III's K: the T-year value is
  mean + K × sd.
- `gumbelFactor(period:)` is the same for the Gumbel distribution.

**Plotting the data:** `plottingPositions(xs)` ranks the values from the
largest, with each one's exceedance chance and return period. It uses
Weibull's m / (n + 1) by default. Use `method:` for `.gringorten`,
`.cunnane`, `.hazen` or `.blom`.

```tessel
print(stats.frequencyFactor(skew: 1.0, period: 100.0))   // 3.0225587574158084
for p in stats.plottingPositions([320.0, 410.0, 280.0, 515.0]) {
    print("{p.value}: {p.returnPeriod} years")
}
// 515.0: 5.0 years
// 410.0: 2.5 years
// 320.0: 1.6666666666666667 years
// 280.0: 1.25 years
```

![Thirty yearly peaks at their Gringorten plotting positions on a log return period axis, with Gumbel, GEV and log-Pearson III curves that agree up to 10 years and spread apart beyond](docs/frequency.png)

## Bulletin 17B

`bulletin17B(peaks)` runs the procedure of US Bulletin 17B, "Guidelines
for Determining Flood Flow Frequency" (1982). It fits log-Pearson III to
yearly peaks, then:

- **Zero flows:** leaves them out of the fit and adjusts the curve for them
  by conditional probability (Appendix 5).
- **Outliers:** finds them with the Grubbs–Beck test at the 10% level. It
  tests for high outliers first when the skew is above 0.4, for low ones
  first when it is below -0.4, and for both from the same statistics in
  between. Low outliers are removed and adjusted for like zeros.
- **Historic peaks:** pass `historicPeaks:` and `historicPeriod:` to weight
  the systematic record by the historic period (Appendix 6). With a
  historic period, high outliers are treated as historic peaks too.
- **Weighted skew:** pass `generalizedSkew:` (and `generalizedSkewMSE:`,
  0.302 for the bulletin's map) to weight it with the station skew by
  their mean square errors (equation 6). The skew map itself isn't built
  in, so read the value off Plate I or take it from a regional study.
- **Confidence limits:** `confidenceLimits(period:)` uses Appendix 9's
  approximation. Its `confidence:` is two-sided, so the default 0.90 gives
  the bulletin's 5% and 95% curves.

The `FloodFrequency` it returns has the final curve as `distribution`, and
`flow(period:)`, `flowExceeded(p)` and `period(flow)` to read it. It also
keeps every intermediate number, so you can check a hand calculation
against it: the log statistics, station and weighted skews, outlier
thresholds and outliers, the historic weight and the adjustment P̄.

```tessel
let peaks = [12400.0, 8600.0, 15300.0, 9900.0, 21000.0, 11200.0, 7300.0, 13800.0, 10100.0, 18200.0, 9400.0, 14100.0]
let f = stats.bulletin17B(peaks, generalizedSkew: -0.1)
print(f.flow(period: 100.0))                  // 25242.553244889383
let ci = f.confidenceLimits(period: 100.0)
print("{ci.low} to {ci.high}")                // 20013.904421449955 to 39178.81841381302
```

![A Bulletin 17B frequency curve on log axes with its 5% and 95% confidence limits, the peaks at Weibull plotting positions, and one dry year below the low outlier threshold marked in red](docs/bulletin17b.png)

The outlier test's K values come from the usual formula for Table 4, which
is within 0.001 of the table for records of 10 to 149 years. The tests
check every step against a separate Python version built on SciPy, but
not yet against the bulletin's own worked examples.

The later Bulletin 17C (2019), with its expected moments algorithm and
multiple Grubbs–Beck test, isn't included.

## Tests

```sh
tessel run tests
```

This checks every function against reference values and every example
above.

## Pictures

```sh
tessel run examples
```

This draws the pictures in this README into `docs/`, using the
[chart](https://tessel-packages.syncster.dev/chart/) library. The examples
are a program of their own, with chart listed in `examples/tessel.toml`,
so the stats library itself doesn't depend on chart.

## License

MIT
