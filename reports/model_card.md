# Contactor Lab model card

Built: 2026-10-19T14:41:19.085387+00:00

**Status: preliminary CFD surrogate, not experimentally validated.**

Accepted training cases: 64 / 80. Held-out validation cases: 17 / 25.
Campaign states: {'failed': 24, 'complete': 81}.

| Internal baffles | Train / validation | BF MAE | BF maximum error | Mean field relative L2 error | Maximum field error |
|---|---:|---:|---:|---:|---:|
| 3 | 15 / 5 | 0.0091 | 0.0173 | 0.1116 | 0.2441 |
| 5 | 14 / 4 | 0.0042 | 0.0093 | 0.1090 | 0.2086 |
| 7 | 14 / 4 | 0.0071 | 0.0138 | 0.0610 | 0.0873 |
| 9 | 12 / 2 | 0.0191 | 0.0259 | 0.1187 | 0.1829 |
| 11 | 9 / 2 | 0.0017 | 0.0030 | 0.1361 | 0.1943 |

Errors are measured only against independently withheld CFD designs; validation cases do not enter the POD basis, feature scaling or regression fits. Field error is the Euclidean norm of the error over fluid samples and three velocity components, divided by the norm of the CFD field. It is computed on the geometry-fitted grid, with equal weight per sample, not a physical-volume-weighted norm.

Initial screening targets are BF MAE ≤0.05 and mean field relative L2 error ≤20%, separately for each baffle count. These are project targets, not published acceptance criteria. The GUI displays a warning if either target is exceeded; passing these does not validate physical CFD accuracy.

Validation is conditional on CFD cases that passed the numerical gates. Failed cases were not scored, so these errors do not establish performance throughout the entire proposed input domain. Counts of only two held-out cases for N=9 and N=11 provide particularly limited evidence.

## Scope and limitations

- Input and geometry constraints are documented in README.md and enforced identically in Python and JavaScript.
- N is discrete; models are trained independently for 3, 5, 7, 9 and 11 baffles.
- Late-tail timesteps can increase only after t > 3 V/Q and remaining tracer mass <1e-5 of the injected dose. A paired test reduced 8000 steps to 4594 with negligible BF change (<1e-10 relative); conservation remains audited.
- A short pulse of duration 0.02 V/Q is used for all training cases. Old reference BF values from a 2.5 s pulse are not interchangeable labels.
- Full 3D standard k-epsilon RANS with wall functions and 12 graded spanwise cells supplies fields. Spatial convergence has not been demonstrated across this entire design space.
- Approximately stationary fields are accepted with explicit audits; strict nonlinear residual convergence is reported separately and generally not attained. Low-y+ regions and scalar upwind diffusion are unresolved sources of CFD error.
- GP uncertainty is conditional on the chosen statistical model and excludes CFD systematic error. No experimental-validation claim is made.
- The GUI rejects invalid designs but an input inside the physical bounds can still be remote from training data. A standardized nearest-design distance flags sparse support.
- Projected POD velocity predictions are not guaranteed divergence-free or nonnegative in each component. No synthetic geometry or scalar formulas substitute for CFD training labels.

## Failed cases

- n05_train_02: Flow stationarity/flux gate failed; no training label accepted
- n09_validation_02: Flow stationarity/flux gate failed; no training label accepted
- n11_train_09: Flow stationarity/flux gate failed; no training label accepted
- n07_validation_04: Flow stationarity/flux gate failed; no training label accepted
- n11_train_02: Flow stationarity/flux gate failed; no training label accepted
- n09_validation_01: Flow stationarity/flux gate failed; no training label accepted
- n09_train_08: Flow stationarity/flux gate failed; no training label accepted
- n11_train_01: Flow stationarity/flux gate failed; no training label accepted
- n11_validation_02: Flow stationarity/flux gate failed; no training label accepted
- n09_train_13: Flow stationarity/flux gate failed; no training label accepted
- n05_train_01: Flow stationarity/flux gate failed; no training label accepted
- n03_train_09: Flow stationarity/flux gate failed; no training label accepted
- n11_train_03: Flow stationarity/flux gate failed; no training label accepted
- n09_validation_04: Flow stationarity/flux gate failed; no training label accepted
- n07_train_01: Flow stationarity/flux gate failed; no training label accepted
- n07_train_02: Flow stationarity/flux gate failed; no training label accepted
- n05_validation_02: Flow stationarity/flux gate failed; no training label accepted
- n11_validation_00: Flow stationarity/flux gate failed; no training label accepted
- n11_validation_01: Flow stationarity/flux gate failed; no training label accepted
- n09_train_00: Flow stationarity/flux gate failed; no training label accepted
- n11_train_13: Flow stationarity/flux gate failed; no training label accepted
- n09_train_09: Flow stationarity/flux gate failed; no training label accepted
- n11_train_07: Flow stationarity/flux gate failed; no training label accepted
- n11_train_08: Flow stationarity/flux gate failed; no training label accepted

## Reference mesh sensitivity

These use the original 0.48 × 0.23 × 0.21 m reference tanks at 0.1 m/s. The BF comparison uses the previous 2.5 s pulse, not the new 0.02 V/Q pulse; it is a reference sensitivity check, not a domain-wide uncertainty bound.

| Baffles | Coarse / refined cells | BF change | Velocity field difference |
|---|---:|---:|---:|
| 3 | 98,400 / 323,100 | 2.39% | 6.48% |
| 7 | 96,000 / 309,900 | 1.51% | 4.33% |
| 11 | 93,600 / 288,300 | 0.85% | 3.77% |
