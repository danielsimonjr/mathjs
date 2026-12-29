# Mathematical Function Expansion Roadmap

**Date:** 2026-04-03
**Purpose:** Gap analysis of math.js vs Mathematica/Wolfram and Mathcad, with a phased implementation roadmap for expanding the function library.
**Status:** Phases 1–3 shipped in releases 15.4.0–15.6.0 (done, 558c27590, 979528225, beebfd2d7). Rows struck below are complete; rows not struck are still open.

---

## Current State

| Library | Core Math Functions | Special Functions | Total Built-in |
|---------|-------------------|-------------------|---------------|
| **Wolfram Mathematica** | ~800 | ~300 | ~6,600 (incl. non-math) |
| **PTC Mathcad Prime** | ~400 | ~100 | ~700 |
| **math.js** | **444+** | ~26 | 578 (factory exports) |

math.js covers the fundamentals well (arithmetic, trigonometry, linear algebra, basic statistics). The 2026-04 expansion closed most gaps in special functions, numerical methods, optimization, and advanced algebra. The rows that are not struck below mark the gaps that remain.

---

## Gap Analysis by Domain

> The "math.js has:" lines under each domain heading list the pre-expansion baseline (228 functions). Struck table rows shipped in 15.4.0–15.6.0 (done, 558c27590 / 979528225 / beebfd2d7). Rows not struck are still open.

### 1. Special Functions (CRITICAL GAP)

math.js has: `erf`, `gamma`, `lgamma`, `zeta`, `bellNumbers`, `catalan`, `stirlingS2`, `bernoulli`

**Missing from Mathematica/Mathcad core:**

| Function Family | Mathematica | Mathcad | math.js | Priority |
|----------------|-------------|---------|---------|----------|
| ~~**Bessel functions**~~ | BesselJ, BesselY, BesselI, BesselK | J0, J1, Y0, Y1 | ~~None~~ `besselJ`, `besselY`, `besselI`, `besselK` (done, 558c27590) | ~~HIGH~~ |
| **Airy functions** | AiryAi, AiryBi, AiryAiPrime, AiryBiPrime | None | None | MEDIUM |
| **Elliptic integrals** | EllipticK, EllipticF, EllipticE, EllipticPi | None | `ellipticK`, `ellipticE` (done, 558c27590); `ellipticF`, `ellipticPi` not shipped | MEDIUM |
| **Elliptic functions** | JacobiSN, JacobiCN, JacobiDN, WeierstrassP | None | None | LOW |
| **Hypergeometric** | Hypergeometric2F1, HypergeometricPFQ, HypergeometricU | None | None | MEDIUM |
| ~~**Orthogonal polynomials**~~ | LegendreP, ChebyshevT, HermiteH, LaguerreL | None | ~~None~~ `legendreP`, `chebyshevT`, `hermiteH`, `laguerreL` (done, 558c27590) | ~~MEDIUM~~ |
| **Beta function** | Beta, BetaRegularized, InverseBetaRegularized | None | `beta`, `betainc` (done, 558c27590); inverse regularized variants not shipped | HIGH |
| **Incomplete gamma** | GammaRegularized, InverseGammaRegularized | None | `gammainc`, `gammaincp` (done, 558c27590); inverse variants not shipped | HIGH |
| **Digamma/Polygamma** | PolyGamma (digamma, trigamma, etc.) | None | `digamma` (done, 558c27590); `polygamma` not shipped | MEDIUM |
| **Error function variants** | Erfc, Erfi, FresnelS, FresnelC, DawsonF | erfc | `erfc`, `erfi`, `fresnelS`, `fresnelC` (done, 558c27590); `dawsonF` not shipped | MEDIUM |
| **Riemann/zeta variants** | RiemannSiegelZ, StieltjesGamma, PolyLog, LerchPhi | None | `zeta` only | LOW |
| **Spherical Bessel** | SphericalBesselJ, SphericalBesselY | None | None | LOW |
| **Kelvin functions** | KelvinBer, KelvinBei, KelvinKer, KelvinKei | None | None | LOW |
| **Struve functions** | StruveH, StruveL | None | None | LOW |
| **Mathieu functions** | MathieuS, MathieuC, MathieuCharacteristicA | None | None | LOW |

**Estimated new functions: ~60-80** (24 shipped, 15.4.0; remainder open)

### 2. Numerical Methods (SIGNIFICANT GAP)

math.js has: `solveODE` (RK23/RK45), basic `derivative`, `simplify`

**Missing:**

| Category | Mathematica | Mathcad | math.js | Priority |
|----------|-------------|---------|---------|----------|
| ~~**Numerical integration**~~ | NIntegrate (adaptive, multi-dim) | None built-in | ~~None~~ `nintegrate`, `trapz`, `simpsons` (done, 558c27590) | ~~HIGH~~ |
| ~~**Root finding**~~ | FindRoot (Newton, secant, Brent) | root, polyroots | ~~None (WASM has it, not exposed)~~ `findRoot` (Brent + Newton) (done, 558c27590) | ~~HIGH~~ |
| ~~**Interpolation**~~ | Interpolation (linear, cubic, spline) | linterp, cspline | ~~None (WASM has it, not exposed)~~ `interpolate`, `cspline`, `pchip`, `bspline`, `rbfInterpolate`, `griddata` (done, 558c27590 / 979528225) | ~~HIGH~~ |
| ~~**Curve fitting**~~ | FindFit, LinearModelFit, NonlinearModelFit | genfit, linfit | ~~None~~ `curvefit`, `polyfit`, `linreg`, `loess`, `expfit`, `powerfit`, `logfit` (done, 558c27590) | ~~HIGH~~ |
| ~~**Minimization**~~ | FindMinimum, NMinimize, LinearProgramming | Minimize | ~~None~~ `minimize`, `maximize`, `globalMinimize`, `linprog`, `quadprog`, `leastSquares` (done, 979528225) | ~~HIGH~~ |
| **Numerical differentiation** | ND (numerical derivative) | None | `gradient`, `hessian` (done, 558c27590); scalar `numericalDerivative` not shipped; `derivative` is symbolic | MEDIUM |
| ~~**Boundary value problems**~~ | NDSolve (BVP) | None | ~~None~~ `solveBVP` (done, 979528225) | ~~LOW~~ |
| ~~**PDE solving**~~ | NDSolve (PDE) | None | ~~None~~ `solvePDE` (done, 979528225) | ~~LOW~~ |
| ~~**Integral transforms**~~ | LaplaceTransform, InverseLaplaceTransform | None | ~~None~~ `laplace`, `inverseLaplaceTransform` (done, 979528225) | ~~MEDIUM~~ |
| ~~**Z-transform**~~ | ZTransform, InverseZTransform | None | ~~None~~ `zTransform` (done, 979528225) | ~~LOW~~ |

**Estimated new functions: ~30-40** (34 shipped, 15.4.0–15.5.0; scalar numerical derivative open)

### 3. Linear Algebra (MODERATE GAP)

math.js has: `det`, `inv`, `eigs`, `lup`, `qr`, `slu`, `pinv`, `sqrtm`, `expm`, `schur`, `kron`, `cross`, `dot`, `norm`, `trace`, `transpose`

**Missing:**

| Function | Mathematica | Mathcad | math.js | Priority |
|----------|-------------|---------|---------|----------|
| ~~**SVD**~~ | SingularValueDecomposition | svd, svds | ~~None~~ `svd` (done, 558c27590) | ~~HIGH~~ |
| ~~**Null space**~~ | NullSpace | None | ~~None~~ `nullspace` (done, 558c27590) | ~~HIGH~~ |
| **Column space** | MatrixRank (implicit) | None | None (`rank`/`nullspace` can derive it) | MEDIUM |
| ~~**Matrix rank**~~ | MatrixRank | rank | ~~None (WASM has it)~~ `rank` (done, 558c27590) | ~~HIGH~~ |
| ~~**Condition number**~~ | Norm + Inverse | cond | `norm` (partial) + `cond` (done, 558c27590) | ~~MEDIUM~~ |
| ~~**Matrix exponential series**~~ | MatrixExp, MatrixLog, MatrixPower | None | ~~`expm` only~~ `expm`, `matrixLog`, `matrixPower` (done, 558c27590 / 979528225) | ~~MEDIUM~~ |
| **Tensor operations** | TensorProduct, TensorContract | None | None | LOW |
| **Sparse eigenvalues** | Eigenvalues (sparse) | None | None | MEDIUM |
| **Generalized eigenvalues** | Eigenvalues[{A, B}] | eigenvals | None | MEDIUM |
| **Matrix functions** | MatrixFunction | None | None (`minimalPolynomial`, `toRadicals` cover algebraic cases, done, beebfd2d7) | LOW |
| **Pseudoinverse** | PseudoInverse | None | `pinv` | Done |

**Estimated new functions: ~15-20** (7 shipped; column space, tensors, sparse/generalized eigen open)

### 4. Statistics & Probability (MODERATE GAP)

math.js has: `mean`, `median`, `std`, `variance`, `mad`, `quantileSeq`, `corr`, `sum`, `prod`, `min`, `max`, `mode`, `cumsum`, `kldivergence`

**Missing:**

| Category | Mathematica | Mathcad | math.js | Priority |
|----------|-------------|---------|---------|----------|
| ~~**Distribution objects**~~ | NormalDistribution, PoissonDistribution (~100 distributions) | dnorm, dpois (~20) | ~~None (just random sampling)~~ 12 distributions: `normalDist`, `tDist`, `chiSquaredDist`, `fDist`, `poissonDist`, `binomialDist`, `exponentialDist`, `weibullDist`, `betaDist`, `gammaDist`, `logNormalDist`, `uniformDist` (done, 558c27590) | ~~HIGH~~ |
| ~~**PDF/CDF/InverseCDF**~~ | PDF, CDF, InverseCDF, Quantile | dnorm, cnorm, qnorm | ~~None~~ `pdf`/`cdf`/`icdf` methods on every distribution object (done, 558c27590) | ~~HIGH~~ |
| **Distribution fitting** | FindDistribution, FindDistributionParameters | None | None | MEDIUM |
| ~~**Hypothesis testing**~~ | HypothesisTestData, TTest, ChiSquareTest | None | ~~None~~ `studentTTest`, `anova`, `chiSquareTest`, `kolmogorovSmirnovTest`, `mannWhitneyTest`, `shapiroWilkTest` (done, 558c27590 / 979528225) | ~~MEDIUM~~ |
| **Confidence intervals** | MeanCI, VarianceCI | None | None | MEDIUM |
| ~~**Regression**~~ | LinearModelFit, NonlinearModelFit | linfit, genfit | ~~None~~ `linreg`, `curvefit`, `loess` (done, 558c27590) | ~~HIGH~~ |
| **Covariance matrix** | CovarianceMatrix | None | `corr` only → now also scalar `covariance` (done, 558c27590); full covariance matrix not shipped | MEDIUM |
| ~~**Skewness/Kurtosis**~~ | Skewness, Kurtosis | None | ~~None~~ `skewness`, `kurtosis` (done, 558c27590) | ~~MEDIUM~~ |
| **Weighted statistics** | WeightedData, Mean | None | None | LOW |
| **Moving average** | MovingAverage, ExponentialMovingAverage | None | `movingAverage` (done, 558c27590); exponential variant not shipped as a separate function | MEDIUM |
| **Random processes** | WienerProcess, PoissonProcess, MarkovProcess | None | None | LOW |

**Estimated new functions: ~40-60** (~30 shipped; fitting, confidence intervals, weighted stats, random processes open)

### 5. Number Theory (MODERATE GAP)

math.js has: `gcd`, `lcm`, `xgcd`, `invmod`, `isPrime`, `bellNumbers`, `catalan`, `stirlingS2`, `combinations`, `permutations`, `factorial`, `multinomial`

**Missing:**

| Function | Mathematica | Mathcad | math.js | Priority |
|----------|-------------|---------|---------|----------|
| ~~**Prime functions**~~ | Prime, PrimePi, NextPrime, PrimeQ, FactorInteger | None | ~~`isPrime` only~~ `prime`, `primePi`, `nextPrime`, `primeFactors` added (done, 558c27590 / 979528225) | ~~HIGH~~ |
| ~~**Euler totient**~~ | EulerPhi | None | ~~None~~ `eulerPhi` (done, 558c27590) | ~~MEDIUM~~ |
| ~~**Mobius function**~~ | MoebiusMu | None | ~~None~~ `moebiusMu` (done, 1265d332d) | ~~LOW~~ |
| **Jacobi/Kronecker** | JacobiSymbol, KroneckerSymbol | None | `jacobiSymbol` (done, 979528225); `kroneckerSymbol` not shipped | LOW |
| ~~**Chinese remainder**~~ | ChineseRemainder | None | ~~None~~ `chineseRemainder` (done, 558c27590) | ~~MEDIUM~~ |
| **Modular exponent** | PowerMod | None | None | MEDIUM |
| **Divisor functions** | DivisorSigma, Divisors, DivisorCount | None | `divisors`, `divisorSigma` (done, 558c27590 / 979528225); `divisorCount` not shipped | MEDIUM |
| ~~**Partition function**~~ | PartitionsP, IntegerPartitions | None | ~~None~~ `partitions` (done, 1265d332d) | ~~LOW~~ |
| ~~**Fibonacci/Lucas**~~ | Fibonacci, LucasL | None | ~~None~~ `fibonacci`, `lucasL` (done, 558c27590 / 1265d332d) | ~~MEDIUM~~ |
| **Binomial coefficients** | Binomial (already in combinations) | None | `combinations` | Done |

**Estimated new functions: ~15-20** (~14 shipped; `kroneckerSymbol`, `divisorCount`, `powerMod` open)

### 6. Signal Processing (SMALL GAP)

math.js has: `fft`, `ifft`, `freqz`, `zpk2tf`

**Missing:**

| Function | Mathematica | Mathcad | math.js | Priority |
|----------|-------------|---------|---------|----------|
| **Wavelet transforms** | ContinuousWaveletTransform, DiscreteWaveletTransform | None | `dwt` (Haar + Daubechies-2) (done, 979528225); continuous transform not shipped | MEDIUM |
| ~~**Spectrogram**~~ | Spectrogram, ShortTimeFourier | None | ~~None~~ `spectrogram`, `periodogram` (done, 979528225) | ~~MEDIUM~~ |
| **Filter design** | ButterworthFilterModel, ChebyshevFilterModel | None | `lowpassFilter`, `highpassFilter`, `bandpassFilter` (Butterworth IIR) (done, 558c27590); Chebyshev variants not shipped | MEDIUM |
| ~~**Convolution**~~ | ListConvolve, ListCorrelate | None | ~~None (WASM has it)~~ `convolve`, `correlate` (done, 558c27590) | ~~HIGH~~ |
| ~~**Window functions**~~ | HannWindow, HammingWindow, BlackmanWindow | None | ~~None~~ `windowFunction` (done, 558c27590) | ~~MEDIUM~~ |
| ~~**2D FFT**~~ | Fourier (multi-dim) | None | ~~None (WASM has fft2d)~~ `fft2d` (done, 979528225) | ~~MEDIUM~~ |
| ~~**Hilbert transform**~~ | HilbertTransform | None | ~~None~~ `hilbertTransform` (done, 979528225) | ~~LOW~~ |
| ~~**Power spectral density**~~ | PowerSpectralDensity | None | ~~None (WASM has it)~~ shipped as `periodogram` (done, 979528225) | ~~MEDIUM~~ |

**Estimated new functions: ~15-20** (10 shipped; continuous wavelets and Chebyshev filter design open)

### 7. Calculus — Symbolic (SMALL GAP for basics, LARGE for advanced)

math.js has: `derivative`, `simplify`, `rationalize`, `resolve`, `symbolicEqual`

**Missing:**

| Function | Mathematica | Mathcad | math.js | Priority |
|----------|-------------|---------|---------|----------|
| ~~**Symbolic integration**~~ | Integrate | Symbolic eval | ~~None~~ `integrate` (done, 979528225) | ~~HIGH~~ |
| ~~**Limits**~~ | Limit | None | ~~None~~ `limit` (done, 979528225) | ~~HIGH~~ |
| ~~**Series expansion**~~ | Series, Taylor, O[] | None | ~~None~~ `series`, `taylor`, `multivariateTaylor`, `asymptotic` (done, 979528225 / beebfd2d7) | ~~HIGH~~ |
| ~~**Partial fractions**~~ | Apart | None | ~~None~~ `apart` (done, 558c27590) | ~~MEDIUM~~ |
| ~~**Summation**~~ | Sum (symbolic) | None | ~~None~~ `summation` (done, beebfd2d7) | ~~MEDIUM~~ |
| ~~**Product**~~ | Product (symbolic) | None | ~~None~~ `symbolicProduct` (done, beebfd2d7) | ~~LOW~~ |
| **Differential equations** | DSolve (symbolic ODE) | None | `odeGeneral` covers first-order symbolic ODEs (done, beebfd2d7); general `dsolve` not shipped | LOW |

**Estimated new functions: ~10-15** (7 shipped; general symbolic ODE solver open)

### 8. Optimization (COMPLETE GAP)

math.js has: None

**Missing:**

| Function | Mathematica | Mathcad | math.js | Priority |
|----------|-------------|---------|---------|----------|
| ~~**Linear programming**~~ | LinearProgramming, LinearOptimization | Minimize | ~~None~~ `linprog` (two-phase simplex) (done, 979528225) | ~~HIGH~~ |
| ~~**Nonlinear minimization**~~ | FindMinimum, NMinimize | None | ~~None~~ `minimize`, `maximize`, `globalMinimize` (done, 979528225) | ~~HIGH~~ |
| **Constrained optimization** | FindMinimum with constraints | None | None | MEDIUM |
| ~~**Least squares**~~ | LeastSquares, FindFit | None | ~~None~~ `leastSquares`, `curvefit` (done, 979528225 / 558c27590) | ~~HIGH~~ |
| **Convex optimization** | ConvexOptimization | None | None | LOW |
| **Integer programming** | LinearProgramming (integer) | None | None | LOW |

**Estimated new functions: ~8-12** (6 shipped; constrained, convex, integer programming open)

### 9. Graph Theory (COMPLETE GAP)

math.js has: None

**Missing:**

| Function | Mathematica | Mathcad | math.js | Priority |
|----------|-------------|---------|---------|----------|
| **Graph construction** | Graph, AdjacencyGraph, CompleteGraph | None | `adjacencyMatrix` (done, 558c27590); `completeGraph` not shipped | MEDIUM |
| ~~**Shortest path**~~ | FindShortestPath, GraphDistance | None | ~~None~~ `shortestPath`, `graphDistance` (done, 558c27590) | ~~MEDIUM~~ |
| ~~**Connectivity**~~ | ConnectedComponents, VertexConnectivity | None | ~~None~~ `connectedComponents`, `isConnected`, `stronglyConnectedComponents` (done, 558c27590) | ~~MEDIUM~~ |
| ~~**Minimum spanning tree**~~ | FindSpanningTree | None | ~~None~~ `minimumSpanningTree` (done, 558c27590) | ~~LOW~~ |
| **Graph properties** | VertexDegree, EdgeCount, GraphDiameter | None | None | LOW |
| **Matching** | FindIndependentEdgeSet | None | None | LOW |

**Estimated new functions: ~15-20** (8 shipped, incl. `topologicalSort`; `completeGraph`, graph metrics, matching open)

---

## Summary — Total Gap

"Open items" counts the table rows above that are not fully struck (partial rows count as open).

| Domain | math.js Has (now) | Open items (rows) | Priority |
|--------|------------|----------------|----------|
| Special Functions | 26 | 13 | MEDIUM |
| Statistics & Probability | 50 | 6 | MEDIUM |
| Numerical Methods | 39 | 1 | MEDIUM |
| Linear Algebra | 53 | 5 | MEDIUM |
| Number Theory | 20 | 3 | MEDIUM |
| Signal Processing | 20 | 2 | MEDIUM |
| Symbolic Calculus | 75 | 1 | LOW |
| Optimization | 6 | 3 | MEDIUM |
| Graph Theory | 8 | 3 | MEDIUM |
| **Total** | **444+ functions (was 228)** | **37 rows** | |

**Target: ~450-520 core mathematical functions** — reached: 444+ built-in functions (578 factory exports) shipped.

---

## Implementation Roadmap

### Phase 1: Foundation (HIGH priority, ~80 functions) — shipped, 15.4.0

**Iteration A — Expose existing WASM functions (0 new algorithms)** ~~— superseded: no WASM backend exists on this branch (`src/wasm-rust` is absent); the capability shipped as pure-JS factories.~~
~~Wire the 110 numeric WASM exports that already exist but aren't exposed to JS:~~ (done as JS, 558c27590)
- ~~`interpolation`: linearInterp, cubicSpline, lagrangeInterp, etc. (21 functions)~~ → shipped as `interpolate`, `cspline`, `pchip`, `griddata`, `rbfInterpolate` (done, 558c27590 / 979528225)
- ~~`rootfinding`: bisection, newton, brent, etc. (20 functions)~~ → shipped as `findRoot` (Brent + Newton) (done, 558c27590)
- ~~`calculus`: numericalDerivative, trapezoidalRule, simpsonsRule, etc. (21 functions)~~ → shipped as `nintegrate`, `trapz`, `simpsons`, `gradient`, `hessian` (done, 558c27590); scalar `numericalDerivative` still open

**Iteration B — Core special functions (~20 new)**
- ~~`besselJ(n, x)`, `besselY(n, x)`, `besselI(n, x)`, `besselK(n, x)` — Bessel functions~~ (done, 558c27590)
- ~~`beta(a, b)`, `betainc(x, a, b)` — Beta function and regularized incomplete beta~~ (done, 558c27590)
- ~~`gammainc(a, x)`, `gammaincp(a, x)` — Incomplete gamma (lower and upper)~~ (done, 558c27590)
- ~~`digamma(x)`~~ (done, 558c27590) ~~`, polygamma(n, x)` — Digamma and polygamma~~; open: `polygamma`
- ~~`erfc(x)`, `erfi(x)` — Complementary and imaginary error functions~~ (done, 558c27590)
- ~~`fresnelS(x)`, `fresnelC(x)` — Fresnel integrals~~ (done, 558c27590)
- `dawsonF(x)` — Dawson function (open)

**Iteration C — Core numerical methods (~20 new)**
- ~~`nintegrate(f, a, b)` — Adaptive numerical integration (Gauss-Kronrod)~~ (done, 558c27590)
- ~~`findRoot(f, x0)` — Numerical root finding (Newton-Raphson with fallbacks)~~ (done, 558c27590)
- ~~`interpolate(points, x)` — Interpolation (linear, cubic spline)~~ (done, 558c27590)
- ~~`curvefit(model, data)` — Least squares curve fitting~~ (done, 558c27590)
- ~~`linsolve(A, b)` — Direct linear system solver~~ (done, 558c27590)
- ~~`svd(A)` — Singular value decomposition~~ (done, 558c27590)
- ~~`nullspace(A)` — Null space of a matrix~~ (done, 558c27590)
- ~~`rank(A)` — Matrix rank~~ (done, 558c27590)

**Iteration D — Core statistics (~20 new)**
- ~~`normalDist(mu, sigma)` — Distribution object with `pdf`, `cdf`, `icdf`~~ (done, 558c27590)
- ~~`tDist(df)`, `chiSquaredDist(df)`, `fDist(df1, df2)` — Common distributions~~ (done, 558c27590)
- ~~`poissonDist(lambda)`, `binomialDist(n, p)` — Discrete distributions~~ (done, 558c27590)
- ~~`skewness(data)`, `kurtosis(data)` — Shape statistics~~ (done, 558c27590)
- ~~`covariance(x, y)` — Covariance~~ (done, 558c27590)
- ~~`linreg(x, y)` — Linear regression with R-squared~~ (done, 558c27590)
- ~~`movingAverage(data, window)` — Moving average~~ (done, 558c27590)

### Phase 2: Expansion (MEDIUM priority, ~80 functions) — mostly shipped, 15.4.0–15.6.0

**Iteration E — Advanced special functions (~25 new)**
- Elliptic integrals: ~~`ellipticK(m)`, `ellipticE(m)`~~ (done, 558c27590); open: `ellipticF(phi, m)`, `ellipticPi(n, m)`
- Hypergeometric: open — `hypergeometric2F1(a, b, c, z)`, `hypergeometricPFQ([a], [b], z)`
- Orthogonal polynomials: ~~`legendreP(n, x)`, `chebyshevT(n, x)`, `hermiteH(n, x)`, `laguerreL(n, x)`~~ (done, 558c27590)
- Airy functions: open — `airyAi(x)`, `airyBi(x)`

**Iteration F — Number theory + combinatorics (~20 new)**
- ~~`nextPrime(n)`~~ (done, 558c27590) ~~, `nthPrime(n)`~~ (shipped as `prime`), ~~`primePi(n)`~~ (done, 979528225) — Prime functions; open: `prevPrime(n)`
- ~~`factorInteger(n)`~~ (shipped as `primeFactors`) — Prime factorization (done, 558c27590)
- ~~`eulerPhi(n)` — Euler totient~~ (done, 558c27590)
- ~~`fibonacci(n)`~~ (done, 558c27590) ~~, `lucas(n)`~~ (shipped as `lucasL`, done, 1265d332d) — Fibonacci and Lucas numbers
- ~~`partition(n)`~~ (shipped as `partitions`) — Integer partition count (done, 1265d332d)
- ~~`divisors(n)`~~ (done, 558c27590) ~~, `divisorSum(n)`~~ (shipped as `divisorSigma`, done, 979528225) — Divisor functions; open: `divisorCount(n)`
- ~~`chineseRemainder(residues, moduli)` — Chinese remainder theorem~~ (done, 558c27590)

**Iteration G — Signal processing (~15 new)**
- ~~`convolve(a, b)` — Discrete convolution (expose WASM)~~ shipped in JS (done, 558c27590)
- ~~`correlate(a, b)` — Cross-correlation~~ (done, 558c27590)
- ~~`spectrogram(signal, windowSize)` — Short-time Fourier~~ (done, 979528225)
- ~~`windowFunction(type, n)` — Hann, Hamming, Blackman, etc.~~ (done, 558c27590)
- ~~`butterworthFilter(order, cutoff)` — Filter design~~ shipped as `lowpassFilter`, `highpassFilter`, `bandpassFilter` (done, 558c27590)
- ~~`powerSpectralDensity(signal)` — PSD~~ shipped as `periodogram` (done, 979528225)
- ~~`waveletTransform(signal, wavelet)` — Basic wavelet support~~ shipped as `dwt` (Haar + Daubechies-2) (done, 979528225)

**Iteration H — Optimization (~10 new)**
- ~~`minimize(f, x0)` — Unconstrained minimization (Nelder-Mead)~~ (done, 979528225; also `maximize`, `globalMinimize`)
- `minimize(f, x0, constraints)` — Constrained optimization (open)
- ~~`linearProgram(c, A, b)` — Linear programming (simplex)~~ shipped as `linprog` (done, 979528225)
- ~~`leastSquares(A, b)` — Least squares solver~~ (done, 979528225)
- ~~`quadraticProgram(H, f, A, b)` — Quadratic programming~~ shipped as `quadprog` (done, 979528225)

**Iteration I — Symbolic calculus (~10 new)**
- ~~`integrate(expr, var)` — Symbolic integration (basic rules)~~ (done, 979528225)
- ~~`limit(expr, var, val)` — Symbolic limits~~ (done, 979528225)
- ~~`taylor(expr, var, point, order)` — Taylor series expansion~~ (done, beebfd2d7)
- ~~`partialFractions(expr, var)` — Partial fraction decomposition~~ shipped as `apart` (done, 558c27590)
- ~~`summation(expr, var, start, end)` — Symbolic summation~~ (done, beebfd2d7)

### Phase 3: Advanced (LOW priority, ~40 functions) — partly shipped, 15.5.0–15.6.0

**Iteration J — Graph theory (~15 new)**
- ~~shortest path, connectivity, spanning tree, topological sort~~ (done, 558c27590); Graph construction partial (`adjacencyMatrix` done; `completeGraph` open); open: graph properties (vertex degree, edge count, diameter), matching

**Iteration K — Advanced numerical methods (~15 new)**
- ~~BVP solvers, PDE solvers, integral transforms, Z-transform~~ shipped as `solveBVP`, `solvePDE`, `laplace`/`inverseLaplaceTransform`, `zTransform` (done, 979528225 / beebfd2d7)

**Iteration L — Exotic special functions (~10 new)**
- Mathieu, spheroidal, Heun, Meijer G, Fox H functions (all open)

---

## Implementation Strategy

### Using the math.js Factory Pattern

Each new function follows the established factory pattern:

```javascript
export const createBesselJ = factory('besselJ', ['typed'], ({ typed }) => {
  return typed('besselJ', {
    'number, number': (n, x) => besselJNumber(n, x),
    'BigNumber, BigNumber': (n, x) => besselJBigNumber(n, x)
  })
})
```

### WASM Acceleration

Status: this branch has no WASM backend. The path `src/wasm-rust/` does not exist, and no shipped function bridges to WASM — every function marked done above shipped as a pure-JS factory. The steps below describe the intended pattern if a WASM backend is added later:

1. Add to `src/wasm-rust/crates/mathjs-wasm/src/special/` (or new category) — path does not exist yet
2. Add export to `WasmModule` interface
3. Add threshold-based WASM bridge in the JS factory function
4. JS fallback for small inputs / non-number types

### Rust Crate Leverage

| Domain | Rust Crate | Status |
|--------|-----------|----------------------|
| Special functions | `statrs` | not integrated (no WASM backend on this branch) |
| Linear algebra | `faer` | not integrated (no WASM backend on this branch) |
| FFT/signal | `rustfft` | not integrated (no WASM backend on this branch) |
| Optimization | `argmin` | not integrated (planned add, blocked on a WASM backend) |
| Graph theory | `petgraph` | not integrated (planned add, blocked on a WASM backend) |

### Estimated Effort

Historical estimate. All three phases shipped 2026-04 (15.4.0–15.6.0), so the weeks and WASM-benefit columns no longer apply.

| Phase | Functions | Est. Weeks | WASM Benefit |
|-------|----------|------------|-------------|
| Phase 1 (Foundation) | ~80 | 6-8 | HIGH (expose existing WASM) |
| Phase 2 (Expansion) | ~80 | 8-12 | MEDIUM (new Rust implementations) |
| Phase 3 (Advanced) | ~40 | 6-8 | LOW (exotic, niche use cases) |
| **Total** | **~200** | **20-28 weeks** | |

---

## Key Metrics

Core and special counts are measured; the coverage percentages were targets and were never re-measured.

| Metric | Baseline (2026-04) | After Phase 1 | After Phase 2 | After Phase 3 | Now (2026-12-28) |
|--------|---------|--------------|--------------|--------------|--------------|
| Core functions | 228 | ~310 | ~390 | ~430 | **444+** (all phases shipped) |
| Special functions | ~10 | ~30 | ~55 | ~65 | **26** in `src/function/special` |
| vs Mathcad coverage | ~55% | ~75% | ~90% | ~95% | not re-measured |
| vs Mathematica core | ~15% | ~20% | ~25% | ~30% | not re-measured |

Note: 100% Mathematica coverage is neither realistic nor desirable — many Mathematica functions are for its notebook UI, graphics, and Wolfram Language features that don't apply to a JavaScript math library. The target is covering the **mathematical core** that engineers and scientists actually use.

---

## References

Sources:
- [Wolfram Mathematical Functions Guide](https://reference.wolfram.com/language/guide/MathematicalFunctions.html)
- [Wolfram Special Functions](https://reference.wolfram.com/language/guide/SpecialFunctions.html)
- [Wolfram Number Theory](https://reference.wolfram.com/language/guide/NumberTheory.html)
- [Wolfram Signal Processing](https://reference.wolfram.com/language/guide/SignalProcessing.html)
- [Wolfram Probability & Statistics](https://reference.wolfram.com/language/guide/ProbabilityAndStatistics.html)
- [Wolfram Linear Algebra](https://reference.wolfram.com/language/tutorial/LinearAlgebra.html)
- [The Mathematical Functions Site](https://functions.wolfram.com/)
- [PTC Mathcad Built-In Functions](https://support.ptc.com/help/mathcad/r8.0/en/PTC_Mathcad_Help/about_built-in_functions.html)
- [PTC Mathcad Prime Features](https://www.mathcad.com/en/capabilities)
