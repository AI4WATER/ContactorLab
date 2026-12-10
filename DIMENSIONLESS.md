# Dimensionless design and scale reconstruction

Updated 21 October 2026. The app now opens in **Dimensionless similarity** mode. The original dimensional mode remains available. This release reuses the audited model coefficients and 81 accepted CFD cases; it does not claim new CFD or experimental validation at larger scales.

## Inputs and coverage

The independent model inputs are `L/H`, `W/H`, `t/H`, `Re` and the discrete internal-baffle count `N`. Opening ratio `g/H=1/7`, turbulent Schmidt number `Sc_t=0.7`, pulse duration `T_p/(V/Q)=0.02`, equal spacing and end-half-baffle geometry remain fixed. Select physical water depth and kinematic viscosity only to reconstruct dimensional geometry, flow and time.

| Quantity | Envelope or setting |
|---|---|
| L/H | 1.285714–4.5 |
| W/H | 0.571429–2.0 |
| t/H | 0.025–0.04375 |
| Re = U sqrt(4Wg/pi)/nu | 2500–15000 |
| N | 3, 5, 7, 9, 11 |
| Clear chamber width / H | 0.15–0.80 |
| H and nu | Positive finite scale inputs; no newly validated physical size range |

**These are coupled envelopes, not independently selectable ranges.** A proposed shape and Re must map back to the original training envelope, including its velocity and flow restrictions. Sparse-support and failed-neighbor warnings still apply in the original standardized dimensionless feature space.

With `A=L/H`, `B=W/H`, `T=t/H`, compute the equivalent reference geometry:

```
H0 = 0.007/T
L0 = A H0; W0 = B H0; g0 = H0/7
U0 = Re (1e-6) / sqrt(4 W0 g0/pi)
Q0 = U0 W0 g0
```

This reference must satisfy the original constraints: L0=0.36–0.72 m, W0=0.16–0.32 m, H0=0.16–0.28 m, Q0=0.10–1.50 L/s, U0=0.025–0.12 m/s and the chamber/Re limits. The reference is a coordinate mapping, not a new CFD solution. It prevents a broad rectangular ratio envelope from silently authorizing untrained shapes.

## Scaling law

For physical depth H, let `lambda=H/H0` and `r=nu/(1e-6 m²/s)`. Geometric and Reynolds similarity give:

- All lengths, including baffle thickness and openings: multiply by lambda.
- Velocity: multiply by r/lambda.
- Flow rate: multiply by r lambda.
- Volume: multiply by lambda³.
- Residence time and t10: multiply by lambda²/r.
- BF=t10/(V/Q), U/Uopening and coordinates/H: unchanged.

For the 7-baffle reference, BF is approximately 0.724376. With unchanged viscosity:

| Depth | Length × width | Thickness | Q | Uopening | Residence time |
|---|---|---|---|---|---|
| 0.21 m | 0.48 × 0.23 m | 7 mm | 0.69 L/s | 0.100 m/s | 30.24 s |
| 2.1 m | 4.8 × 2.3 m | 70 mm | 6.9 L/s | 0.010 m/s | 3024 s |

Keeping 7 mm baffles in the larger tank would change t/H and is not the same design. Keeping 0.1 m/s would increase Re tenfold to about 93,730 and is outside the trained range. Dimensionless formulation broadens the physical scale range under similarity; it does not create new shape or high-Re information.

## GUI and exports

Choose Dimensionless similarity, enter ratios/Re/N, then physical depth and nu. Press Predict flow. The summary reports physical L, W, H and flow; the geometry panel reports actual baffle thickness. The Dimensionless plot toggle displays x/H, y/H and speed/Uopening. Turning it off restores metres and m/s. BF and nominal residence-time cards retain their physical interpretation.

CSV exports retain the original dimensional columns and append `x_H,y_H,z_H,Ux_U,Uy_U,Uz_U,speed_U`. JSON includes the dimensionless inputs, equivalent reference, length/velocity/time scale factors, physical design, viscosity, thickness and opening Froude number. PNG follows the selected plot units. Existing export consumers must tolerate appended CSV columns.

Command-line example from the project directory:

```bash
python3 surrogate/predict_similarity.py --depth 2.1 --baffles 7 \
  --L-H 2.2857142857142856 --W-H 1.0952380952380953 \
  --t-H 0.03333333333333333 --Re 9373.021315815207 --nu 1e-6 \
  --output surrogate/reports/similarity_prediction
```

## Physics boundaries and evidence

This mapping follows incompressible, constant-viscosity, geometrically similar flow under the same boundary and turbulence assumptions. The training CFD has a rigid slip lid and smooth no-slip walls, neglects molecular tracer diffusion, and uses a fixed turbulent Schmidt number. Relative roughness, free-surface dynamics, buoyancy, reactions, inlet plumbing, non-Newtonian rheology and different tracer diffusivity are not additional model inputs.

Opening Froude number `U/sqrt(9.81g)` is displayed as a diagnostic, not a validation gate. At fixed viscosity and Re it changes with lambda^(-3/2). Thus Reynolds scaling does not preserve free-surface similarity. A real open tank may need Fr, roughness/H and Schmidt/Peclet parameters in a broader model, supported by new simulations or experiments. The current GP interval excludes these physical errors.

The existing held-out CFD errors remain unchanged and apply to the reference dataset. New tests compare the same design at scales 0.1, 1 and 10, plus doubled viscosity, across all five baffle counts; they verify BF invariance, velocity/flow/time/coordinate scaling and Python–JavaScript agreement. These are implementation tests, not independent large-scale CFD validation. Invalid/untrained groups are rejected.

For truly broader shapes or higher throughput, generate a new dimensionless CFD campaign varying L/H, W/H, t/H, g/H and log(Re), with discrete N. Add roughness, molecular diffusivity or free-surface parameters only when their physics is modeled. Hold out entire shape/Re regions and perform scale-paired CFD checks before extending the app's approved domain. Simply widening the GUI limits or dropping t/H would be unsupported extrapolation.

Reference: NASA Glenn, Similarity Parameters, https://www1.grc.nasa.gov/beginners-guide-to-aeronautics/similarity-parameters/ . The general role of Reynolds similarity supports the flow scaling; its application here is conditional on the stated contactor and tracer assumptions.

The 19 October Word manual describes the original release. This note supersedes its dimensional input limits and export descriptions for the new similarity mode; its CFD dataset and validation discussion still applies.
