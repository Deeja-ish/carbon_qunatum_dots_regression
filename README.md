# Machine-Learning-Guided Design of Nitrogen-Doped Carbon Quantum Dots

End-to-end machine learning pipeline for predicting optical properties (emission peak wavelength and quantum yield) of nitrogen-doped carbon quantum dots (CQDs) and proposing high-QY green-emitting synthesis recipes (**520 ± 15 nm at 360 nm excitation**).

## Dataset & Cleaning

- **Raw Data:** 40,911 optical measurements across 8,000 synthesis batches from 6 labs (`LAB_A`–`LAB_F`).
- **Cleaning Pipeline:**
  - Dropped 831 exact duplicates (`40,911 → 40,080` rows).
  - Standardized mixed casing, whitespace, and synonyms in `carbon_source` and `solvent` (`H2O → water`, `EtOH → ethanol`, `'dmf ' → dmf`).
  - Converted Kelvin temperatures (`> 300`) to °C and minute strings in `time_h` to hours.
  - Set `n_to_c_ratio = 0.0` where `nitrogen_source == 'none'` and masked impossible `quantum_yield_pct` values (`< 0` or `> 100`) as `NaN`.
  - Separated into measurement-level emission data (`df_emission`) and batch-level QY data (`df_batches`).

## Modeling & Validation

To prevent data leakage, `batch_id`, `lab_id`, and post-synthesis TEM **`particle_size_nm`** were excluded from all model features. Preprocessing (`SimpleImputer`, `StandardScaler`, `OneHotEncoder`) was fit strictly inside scikit-learn `Pipeline` objects.

### Emission Peak Wavelength (`GroupShuffleSplit` by `batch_id`)

| Model | MAE (nm) | RMSE (nm) | R² |
| :--- | :---: | :---: | :---: |
| **GradientBoostingRegressor** | **7.99** | **10.05** | **0.971** |
| XGBRegressor | 8.27 | 10.34 | 0.969 |
| RandomForestRegressor | 8.70 | 10.98 | 0.965 |
| Ridge | 9.00 | 11.37 | 0.962 |
| Mean Baseline | 46.90 | 58.62 | 0.000 |

### Quantum Yield (`LeaveOneGroupOut` across 6 unseen labs)

| Model | MAE (%) | RMSE (%) | R² |
| :--- | :---: | :---: | :---: |
| **RandomForestRegressor** | **1.80** | **3.42** | **0.863** |
| GradientBoostingRegressor | 2.78 | 4.56 | 0.760 |
| DecisionTreeRegressor | 2.57 | 5.08 | 0.693 |
| Ridge | 5.69 | 8.36 | 0.187 |
| Mean Baseline | 6.42 | 9.35 | -0.015 |

## Explainability & Inverse Design

- **SHAP Analysis:** Confirmed a non-linear optimum for QY around 180–200 °C, moderate reaction times, moderate `n_to_c_ratio`, and `citric_acid`. Emission wavelength is shifted strongly red by phenylenediamines, `DMF`, higher temperature, and longer excitation wavelengths.
- **Recipe Optimization:** Generated 50,000 candidate recipes across the 8 synthesis variables, filtered to predicted green emission (`510–530 nm` at 360 nm excitation), ranked by predicted QY, and saved the top 10 to `recipes.csv`.

## Scored Results (`recipes.csv`)

Scoring with `python generate_cqd_data.py --score recipes.csv`:

- **Target Hit Rate:** **10 / 10** recipes inside the green target window (`505–535 nm`)
- **Emission Range:** `507.7 – 522.6 nm` (mean: `515.33 nm`)
- **True Quantum Yield:** `33.6% – 50.1%` (mean: `39.03%`, vs. `6.61%` overall dataset mean)
- **Top Recipe:** `citric_acid` + `ethylenediamine` in `DMF` at `181.7 °C`, `11.36 h`, `n_to_c_ratio = 1.69`, `pH = 5.31`, purified by **column chromatography** → **510.9 nm emission, 50.1% QY**
