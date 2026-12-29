# Phase 2: Function Expansion — 47 Functions (Hybrid Strategy)

**Date:** 2026-04-03
**Status:** Phase 2 complete — all 47 functions below shipped (done, 558c27590). The Phase 3 deferred list is partly shipped; open items are marked and kept.
**Depends on:** Phase 1 (36 functions, complete, 7087 tests passing)

## Goal

Add 47 SIMPLE+MODERATE functions across 8 domains, bringing math.js from ~264 to ~311 core functions. Defer 29 COMPLEX functions to Phase 3.

## Team Structure

Each domain gets a **CS Engineer** (Sonnet agent) that implements functions + tests. After all 8 domains complete, three cross-cutting review passes:

1. **Test Engineer** (Opus) — verifies test coverage, edge cases, mathematical correctness
2. **QA & Security Engineer** (Opus) — checks input validation, error handling, no injection vectors
3. **Optimization Engineer** (Opus) — reviews algorithmic efficiency, identifies O(n^2) where O(n log n) exists

## Agent Assignments

### A1: Number Theory (5 functions) — done, 558c27590
- ~~`fibonacci(n)` — nth Fibonacci number via matrix exponentiation O(log n)~~ (done, 558c27590)
- ~~`primeFactors(n)` — trial division + Pollard's rho for large n~~ (done, 558c27590)
- ~~`nextPrime(n)` — Miller-Rabin probabilistic primality~~ (done, 558c27590)
- ~~`divisors(n)` — all divisors from prime factorization~~ (done, 558c27590)
- ~~`eulerPhi(n)` — Euler's totient from prime factorization~~ (done, 558c27590)

### A2: Special Functions (5 functions) — done, 558c27590
- ~~`lambertW(x)` — Halley's iteration, W0 branch (x >= -1/e)~~ (done, 558c27590)
- ~~`ellipticK(m)` — complete elliptic integral K(m), arithmetic-geometric mean~~ (done, 558c27590)
- ~~`ellipticE(m)` — complete elliptic integral E(m), AGM variant~~ (done, 558c27590)
- ~~`expIntegralEi(x)` — exponential integral, series + continued fraction~~ (done, 558c27590)
- ~~`legendreP(n, x)` — Legendre polynomial via Bonnet recurrence~~ (done, 558c27590)

### A3: Signal Processing (6 functions) — done, 558c27590
- ~~`convolve(a, b)` — discrete linear convolution~~ (done, 558c27590)
- ~~`correlate(a, b)` — cross-correlation via convolution~~ (done, 558c27590)
- ~~`windowFunction(n, type)` — Hamming, Hanning, Blackman, Kaiser windows~~ (done, 558c27590)
- ~~`lowpassFilter(signal, cutoff, sampleRate)` — Butterworth IIR~~ (done, 558c27590)
- ~~`highpassFilter(signal, cutoff, sampleRate)` — Butterworth IIR~~ (done, 558c27590)
- ~~`bandpassFilter(signal, low, high, sampleRate)` — Butterworth IIR~~ (done, 558c27590)

### A4: Graph Theory (6 functions) — done, 558c27590
- ~~`adjacencyMatrix(edges, n)` — edge list to matrix~~ (done, 558c27590)
- ~~`shortestPath(graph, start, end)` — Dijkstra's algorithm~~ (done, 558c27590)
- ~~`connectedComponents(graph)` — BFS/DFS component labeling~~ (done, 558c27590)
- ~~`minimumSpanningTree(graph)` — Kruskal's with union-find~~ (done, 558c27590)
- ~~`topologicalSort(graph)` — Kahn's algorithm~~ (done, 558c27590)
- ~~`stronglyConnectedComponents(graph)` — Tarjan's algorithm~~ (done, 558c27590)

### A5: Geometry (6 functions) — done, 558c27590
- ~~`manhattanDistance(a, b)` — L1 distance~~ (done, 558c27590)
- ~~`chebyshevDistance(a, b)` — L-infinity distance~~ (done, 558c27590)
- ~~`minkowskiDistance(a, b, p)` — Lp distance~~ (done, 558c27590)
- ~~`area(vertices)` — shoelace formula for polygons~~ (done, 558c27590)
- ~~`convexHull(points)` — Graham scan or Andrew's monotone chain~~ (done, 558c27590)
- ~~`coordinateTransform(point, from, to)` — cartesian/polar/spherical/cylindrical~~ (done, 558c27590)

### A6: Interpolation & Fitting (6 functions) — done, 558c27590
- ~~`polyfit(x, y, degree)` — Vandermonde least squares~~ (done, 558c27590)
- ~~`cspline(x, y)` — natural cubic spline returning evaluator~~ (done, 558c27590)
- ~~`bezierCurve(controlPoints, t)` — De Casteljau's algorithm~~ (done, 558c27590)
- ~~`expfit(x, y)` — fit y = a*exp(b*x) via log-linear regression~~ (done, 558c27590)
- ~~`powerfit(x, y)` — fit y = a*x^b via log-log regression~~ (done, 558c27590)
- ~~`logfit(x, y)` — fit y = a + b*ln(x) via substitution~~ (done, 558c27590)

### A7: Statistics + Symbolic (7 functions) — done, 558c27590
- ~~`exponentialDist(lambda)` — pdf, cdf, icdf for exponential distribution~~ (done, 558c27590)
- ~~`weibullDist(k, lambda)` — pdf, cdf for Weibull distribution~~ (done, 558c27590)
- ~~`histogram(data, bins)` — frequency counts and bin edges~~ (done, 558c27590)
- ~~`studentTTest(sample1, sample2)` — two-sample t-test with p-value~~ (done, 558c27590)
- ~~`coefficientList(expr, var)` — extract polynomial coefficients from expression~~ (done, 558c27590)
- ~~`expand(expr)` — expand products/powers in algebraic expression~~ (done, 558c27590)
- ~~`apart(expr, var)` — partial fraction decomposition~~ (done, 558c27590)

### A8: Optimization + Transforms (6 functions) — done, 558c27590
- ~~`gradient(f, x)` — numerical gradient via central differences~~ (done, 558c27590)
- ~~`hessian(f, x)` — numerical Hessian matrix~~ (done, 558c27590)
- ~~`loess(x, y, span)` — locally weighted regression~~ (done, 558c27590)
- ~~`fourier(signal)` — continuous Fourier transform (numeric, wraps fft)~~ (done, 558c27590)
- ~~`invFourier(spectrum)` — inverse Fourier transform (wraps ifft)~~ (done, 558c27590)
- ~~`residue(num, den)` — partial fraction residues of rational function~~ (done, 558c27590)

## File Pattern (same as Phase 1)

Per function: implementation `.js`, embedded docs `.js`, test `.test.js`.
Registration: `src/factoriesAny.js` + `src/expression/embeddedDocs/embeddedDocs.js` (done centrally after agents complete).

## Review Gates

1. All 8 CS Engineers complete -> run `npm run test:src` (must be 0 regressions)
2. Test Engineer reviews all 47 test files for coverage gaps
3. QA/Security Engineer scans implementations for input validation
4. Optimization Engineer reviews algorithmic complexity
5. Fix any issues found -> final `npm run test:src` -> commit

## Phase 3 (Deferred — 29 COMPLEX functions)

Shipped items are struck; open items are kept. Shipped items landed in 15.5.0 (done, 979528225).

Symbolic CAS: ~~integrate~~ ~~limit~~ ~~series~~ ~~factor~~ (done, 979528225); open: `dsolve` (first-order symbolic ODE exists as `odeGeneral`, done, beebfd2d7)
Optimization: ~~minimize~~ ~~maximize~~ ~~linearProgram~~ (shipped as `linprog`) (done, 979528225); open: `constrainedOptimize`
Advanced stats: ~~anova~~ ~~PCA~~ (shipped as `principalComponentAnalysis`) (done, 979528225); open: `logisticRegression`
Exotic special: ~~padeApproximant~~ ~~bspline~~ (done, 979528225); open: `airyAi`, `airyBi`, `hankelH1`
Other: ~~invLaplace~~ (shipped as `inverseLaplaceTransform`) ~~spectrogram~~ ~~powerSpectralDensity~~ (shipped as `periodogram`) (done, 979528225); open: `arcLength`, `volume`, `ndsolve`, `pageRank`, `betweennessCentrality`
