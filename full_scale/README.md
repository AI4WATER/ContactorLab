# Full-scale U.S. municipal basin development

## Current status

Updated 2026-11-13T20:17:15.275632+00:00. Attempted campaign status: {'complete': 171, 'failed': 51}. Fitted on 132 training and 39 held-out cases. Released BF/velocity counts: 3, 5, 7, 9, 11. Released tracer counts: 5, 7, 9, 11.

See [model card](reports/model_card.md), [round 2 results](reports/round2_results.md), and [RTD method](reports/RTD.md). Failed CFD labels remain excluded and no publication threshold was relaxed.

## U.S. sizing basis

There is no universal U.S. disinfection-tank size. The chosen envelope is an engineering study range informed by published municipal examples, not a national percentile range or a regulatory design standard. Drinking-water clearwells and wastewater chlorine-contact basins serve different treatment requirements; their dimensions inform scale, not a shared CT requirement.

- The Texas Water Development Board Region M planning document (2011), Figure 7-2-1, gives conceptual clearwell tanks for 3–15 MGD plants. Its tank-size table spans 65–120 ft length, 15–80 ft width and 10 ft depth, with two tanks. These are conceptual examples, not a representative survey of U.S. plants.
  https://www.twdb.texas.gov/waterplanning/rwp/plans/2011/M/Region_M_2011_RWP_Amendment.pdf
- Pottstown's municipal sewer-system review describes two chlorine-contact tanks, each 76 × 27 ft with 11 ft sidewall depth and serpentine channels. Sidewall depth is not automatically operating water depth. The geometry is not the over/under layout modeled here.
  https://pottstown.org/DocumentCenter/View/755/JMT---Final-Report-Comprehensive-Review-of-Sanitary-Sewer-System_Dec2014
- EPA's Disinfection Profiling and Benchmarking guidance relates effective contact time to theoretical detention time and baffling factor, with tracer studies used to characterize actual hydraulics. This app does not calculate regulatory disinfectant CT or demonstrate pathogen inactivation.
  https://www.epa.gov/sites/default/files/2020-06/documents/disprof_bench_3rules_final_508.pdf

## Proposed per-basin envelope

| Input | SI range | Approximate U.S. units |
|---|---|---|
| Length | 5–60 m | 16.4–196.9 ft |
| Width | 2–25 m | 6.6–82.0 ft |
| Operating water depth | 2–6 m | 6.6–19.7 ft |
| Flow through one basin | 5–2,000 L/s | 0.114–45.65 US MGD |
| Baffle plate thickness | 0.05–0.50 m | 2.0–19.7 in |
| Internal baffles | 3, 5, 7, 9, 11 | Discrete |

Dimensions are internal fluid dimensions; H excludes freeboard. Thickness is a hydraulic geometry input, not a structural wall design. The flow envelope includes low-flow and large-basin conditions and is not a claim that every combination is feasible. Split plant flow among operating parallel basins according to actual hydraulics; equal split is only an assumption. Review peak-flow and minimum-level conditions separately.

Coupled screening limits: 1 ≤ L/H ≤ 15; 0.5 ≤ W/H ≤ 8; 0.25 ≤ clear-chamber-width/H ≤ 2.5; opening velocity 0.005–0.5 m/s; equivalent-opening Re 10,000–3,000,000. Opening Fr ≤ 0.3 is a provisional low-free-surface-effect screening choice, not proof that a rigid lid is accurate. Fixed g/H=1/7, smooth walls, periodic flow, constant water nu=1e-6 m²/s, passive tracer, turbulent Schmidt number 0.7 and 0.02τ pulse remain assumptions. No temperature, roughness or inlet-plumbing variation is represented.

A working pilot is L=20 m, W=5 m, H=4 m, N=7, thickness=0.20 m and Q=200 L/s (4.565 MGD). Its geometric water volume is 372.57 m³, nominal residence time 31.05 min and opening Re approximately 133,512. These hydraulic calculations do not establish its BF.

## CFD and training workflow

The domain has 120 planned training designs and 30 independent held-out designs (24/6 per baffle count). Latin-hypercube candidate pools and maximin selection use dimensionless features, with physical screening. Full-scale labels are never mixed with the original lab labels. Plate thickness is included in field extraction and GP features.

The pilot coarse mesh uses maximum dx=H/40, dy=H/84 (12 cells over each gap), and 24 graded width cells. The refined pilot doubles resolution in each direction (roughly 8× cells). These are initial settings, not demonstrated mesh independence. The standard k-epsilon/wall-function closure and bounded upwind scalar are retained for comparability; wall y+, residuals, mesh and timestep sensitivity need review at these larger Reynolds numbers.

From the parent project directory:

```bash
# Design list is already generated; do not regenerate over completed data.
bash surrogate/full_scale/run.sh --pilot --ranks 8
bash surrogate/full_scale/run.sh --pilot --level fine --ranks 8
bash surrogate/full_scale/run_all.sh
```

`run_all.sh` uses three concurrent cases, eight MPI ranks each (24 ranks). It runs all reserved designs, then fits the separate full-scale model and repackages the GUI. Numerical gates are inherited from the audited CFD workflow; failed cases remain excluded. There is no relaxation of gates to make a case publishable. Warm starts are disabled for this initial domain.

A baffle-count model is eligible for preliminary browser publication only after at least 16 accepted training cases and 5 held-out cases, BF MAE ≤0.05 and mean velocity relative L2 error ≤20%. These are interpolation screening criteria, not physical validation. The pilot, mesh/time sensitivity, y+ and model-convergence review must additionally be assessed before qualification for design. The released GUI continues to label any eligible prediction preliminary.

The full-scale model is written to `full_scale/models/model.json`; the browser file is `web/full_scale_model.js`. Existing `models/model.json` remains the lab model. No new statistical confidence or experimental accuracy is implied by expanding the input form.

The completed campaign used two concurrent cases × eight ranks plus eight ranks for tracer recovery. Current accuracy estimates are held-out CFD comparisons, not experimental validation.

## Outlet tracer curves

The 9/11-baffle models include outlet pulse curves, cumulative RTD, t10 and curve-derived BF. The main BF card uses the RTD crossing when available; the separate scalar BF is retained for comparison. See [RTD method and validation](reports/RTD.md).

## Round 2 expansion — November 2, 2026

72 additional designs are reserved for 3, 5 and 7 baffles: 16 training and 8 held-out designs per count. The cumulative plan is now 222 designs (168 training, 54 held-out). Separate seeded candidate pools and maximin input-space selection fill gaps relative to all reserved geometries; no held-out CFD output or error was used to choose these cases. Original split assignments remain unchanged. Failed simulations remain excluded.

`run_round2.sh` runs only the supplemental manifest with three eight-rank workers, then retrains the flow and tracer models, evaluates held-out cases and repackages the app. Existing thresholds remain unchanged. Adding cases does not guarantee qualification. Progress is in `reports/round2_console.log` and individual `data/runs/fs_r2_*/status.json`. The existing release remains available during CFD execution.
