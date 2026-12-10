# Full-scale surrogate model card

Fitted 2026-11-04T09:16:48.979789+00:00 using 132 accepted training designs and 39 reserved held-out designs. All failed CFD cases are excluded. No held-out label was used for GP fitting or POD construction.

| Baffles | Train | Held out | BF MAE | Mean velocity L2 error | Released |
|---|---:|---:|---:|---:|---|
| 3 | 28 | 10 | 0.0090 | 11.4% | Yes, preliminary |
| 5 | 31 | 9 | 0.0095 | 18.7% | Yes, preliminary |
| 7 | 33 | 8 | 0.0066 | 10.4% | Yes, preliminary |
| 9 | 19 | 6 | 0.0036 | 8.2% | Yes, preliminary |
| 11 | 21 | 6 | 0.0084 | 8.9% | Yes, preliminary |

Publication requires ≥16 training cases, ≥5 held-out cases, BF MAE ≤0.05 and mean velocity relative L2 error ≤20%. These thresholds were specified before fitting and have not been relaxed.


## Interpretation and limits

Separate Matérn-5/2 Gaussian processes are fitted for each baffle count using L/H, W/H, thickness/H and log(Re). BF is fitted in log space; normalized velocity fields use POD and a multi-output GP. The geometry-fitted middle-plane grid preserves solid baffles. All fitted models are retained in models/model.json for research; only eligible groups are included in the GUI.

The input envelope is not evidence of uniform prediction accuracy. Failed CFD designs can create gaps and selection bias. The GP interval excludes turbulence, geometry, numerical and experimental error. Counts with few held-out cases have uncertain error estimates. The held-out set should not be reused to tune models and still be described as an untouched final test.

The CFD uses preliminary approximately stationary RANS, smooth walls, a rigid lid, fixed opening/depth ratio 1/7, periodic flow, and passive tracer. It models alternating over/under baffles, not plan-view serpentine tanks. Neither pilot reached strict residual convergence. Two-grid pilot differences were 1.03% in BF and 8.58% in mid-plane velocity; this is not whole-domain mesh independence or experimental validation. No regulatory disinfection CT or pathogen-inactivation claim is made.
