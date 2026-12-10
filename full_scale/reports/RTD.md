# Outlet tracer and cumulative RTD

Qualified full-scale models include outlet pulse concentration C_out/C0 and a cumulative curve F(t). No transport animation is included. The laboratory and similarity modes do not yet have curve models.

## How t10 and BF are computed

The saved CFD labels use F(t)=sum(C_out Q_out Δt)/sum_end(C_out Q_out Δt), with right-endpoint time steps. The first F=0.10 crossing defines t10; BF=t10/(V/Q). The new curve surrogate is trained directly on accepted CFD tracer histories, not inferred from the scalar BF or velocity field.

Time is normalized as θ=t/(V/Q). Histories are resampled to 1,601 points from θ=0 to 8. POD bases (99.9% energy target, at most 12 modes) and GP fits use training cases only. Predictions are clipped at zero concentration, then integrated by the trapezoidal rule and normalized by their total recovered area. E(t)=C_out/∫C_out dt for the constant flow; its integral is one. The displayed F is monotonic from zero to one. The small change from CFD right-endpoint integration to plotted trapezoidal integration changes the held-out BF by less than 0.001 when applied to the CFD curves themselves.

The inlet pulse is C0 for 0.02τ. The plotted distribution is a finite-pulse response, not a deconvolved ideal impulse RTD. Absolute concentration is not known unless C0 is specified; the plotted outlet concentration is C_out/C0. No pulse-centroid correction is applied, matching the existing CFD BF definition.

## Validation

Curve release thresholds, set before evaluating this model: at least 16 training and 5 held-out cases, mean relative curve L2 error ≤20%, mean maximum cumulative error ≤0.05, and curve-derived BF MAE ≤0.05. These are preliminary comparison thresholds, not experimental accuracy claims.

| Baffles | Mean curve error | Mean maximum F error | Curve BF MAE | Curve qualified |
|---|---:|---:|---:|---|
| 3 | 25.5% | 5.4 percentage points | 0.0373 | False |
| 5 | 10.6% | 3.1 percentage points | 0.0292 | True |
| 7 | 9.2% | 2.5 percentage points | 0.0216 | True |
| 9 | 8.4% | 2.8 percentage points | 0.0229 | True |
| 11 | 8.5% | 2.4 percentage points | 0.0208 | True |

## Interface and exports

When an RTD curve is available, the main BF card and JSON bf are derived from that curve. The independent scalar-GP BF remains visible for comparison; its error and statistical interval apply only to that scalar estimate. No RTD uncertainty band is claimed. JSON identifies bf_source, scalar_bf, scalar_bf_interval and the RTD arrays. CSV provides time_s, time_min, t_over_tau, Cout_over_C0, E_per_s and F_cumulative. PNG exports both curves and the 10% crossing. Inputs must be updated before exports are re-enabled.

Existing full-scale restrictions and model limitations still apply. Held-out counts vary by baffle group; these tests do not establish whole-domain or experimental accuracy.

## User-requested exploratory access

The 3-baffle tracer and cumulative RTD are enabled by explicit user request despite exceeding the curve (25.5% versus 20%) and cumulative (5.36 versus 5 percentage points) limits. Its eligibility remains false. The interface and PNG label this result exploratory; JSON and CSV preserve exploratory and validation_passed flags. This override does not change CFD data, fitted coefficients, measured errors or qualification thresholds.
