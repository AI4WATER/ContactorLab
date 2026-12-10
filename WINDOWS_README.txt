CONTACTOR LAB — OFFLINE CFD SURROGATE

1. Extract this zip into a folder.
2. Double-click ContactorLab.html or Start_ContactorLab.cmd.
3. Use current Microsoft Edge or Google Chrome. No Internet, Python or OpenFOAM is needed.
4. Full-scale basin mode accepts municipal-scale dimensions, plate thickness and flow per basin, with feet and US MGD conversions. Full-scale predictions are enabled only for baffle counts that pass the current publication criteria; see full_scale/reports/model_card.md. For the existing model choose Ratios & scale or Dimensions & flow.
5. Qualified full-scale tracer models also show outlet concentration and cumulative RTD with t10 and curve-derived BF. See full_scale/reports/RTD.md. Export JSON, RTD CSV/PNG, velocity CSV or a PNG contour, then use the Save link in the preview.

See full_scale/README.md for the new municipal envelope, CFD status and geometry restrictions. See DIMENSIONLESS.md for scale reconstruction, coupled limits and fixed geometry assumptions. Larger physical scales are similarity predictions, not newly validated CFD. This is a preliminary model of the training CFD method. Review reports/model_card.md for measured accuracy and limitations. Inputs outside the supported design family are rejected. This portable browser GUI is not a native Windows .exe.
