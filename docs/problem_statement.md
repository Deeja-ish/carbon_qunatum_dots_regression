# Machine-learning-guided design of nitrogen-doped carbon quantum dots

## Background

CQD optical properties depend on precursors and synthesis conditions in non-linear, interacting ways, so trial-and-error optimisation is slow.

## Problem

Using the synthesis records, (1) predict emission peak wavelength and quantum yield (QY), and (2) propose synthesis recipes for **green-emitting dots (520 ± 15 nm at 360 nm excitation) with the highest possible QY**.

## Data

One row per optical measurement. A batch (`batch_id`) is measured at several excitation wavelengths.
Columns: batch_id, lab_id, carbon_source, nitrogen_source, solvent, temperature_C, time_h, n_to_c_ratio (molar), pH, purification, particle_size_nm (TEM), quantum_yield_pct, excitation_nm, emission_peak_nm.
The data is raw: expect inconsistencies.

## Milestones

1. **Audit and clean.** Document every problem found and how you handled it.
2. **Explore.** How do temperature, time, doping and solvent relate to emission and QY?
3. **Model.** Compare a mean baseline, Ridge, random forest and gradient boosting (MLP optional). QY is a batch-level property, so model it with one row per batch.
4. **Validate honestly.** Split by batch_id, then try leaving one lab out. Report MAE, RMSE and R². Decide whether particle_size_nm is allowed, given that you only know it after synthesis.
5. **Explain and design.** Use SHAP, then search new recipes (random search or Bayesian optimisation). Save your top 10 as recipes.csv, with the eight synthesis columns as named above, and score them: `python generate_cqd_data.py --score recipes.csv`
