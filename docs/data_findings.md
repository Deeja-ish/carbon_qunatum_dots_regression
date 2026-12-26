# Carbon Quantum Dots (CQDs): Data Audit & Cleaning Plan

## 1. Project Overview

* **Dataset:** `cqd_synthesis_raw.csv` (raw optical measurements of nitrogen-doped carbon quantum dots)
* **Shape:** `40,911` rows $\times$ `14` columns across `8,000` unique synthesis batches (`batch_id`)
* **Project Goals:**
  1. Predict **emission peak wavelength** (`emission_peak_nm`, measurement-level) and **photoluminescence quantum yield** (`quantum_yield_pct`, batch-level) using non-linear models (comparing mean baseline, Ridge, Random Forest, Gradient Boosting, and optional MLP).
  2. Propose synthesis recipes for **green-emitting dots ($520 \pm 15\text{ nm}$ at $360\text{ nm}$ excitation)** with the highest possible quantum yield.

---

## 2. Column-by-Column Audit Summary

| Column | Raw Type | unique / categories | Null Count | Description & Issues Found |
| :--- | :--- | :--- | :--- | :--- |
| `batch_id` | String | `8,000` batches | `0` | Unique identifier per synthesis batch. Multiple rows share a `batch_id` (measured at different excitation wavelengths). |
| `lab_id` | String | `6` (`LAB_A`–`LAB_F`) | `0` | Laboratory where synthesis/measurement took place. Clean; used for Leave-One-Lab-Out validation. |
| `carbon_source` | String | `10` raw $\rightarrow$ `5` true | `0` | Mixed casing and spaces vs. underscores (e.g., `'Citric Acid'` vs. `'citric_acid'`, `'Orange Peel'` vs. `'orange_peel'`, `'O-Phenylenediamine'` vs. `'o-phenylenediamine'`, `'P-Phenylenediamine'` vs. `'p-phenylenediamine'`, `'Glucose'` vs. `'glucose'`). |
| `nitrogen_source` | String | `4` (`none`, `urea`, `ethylenediamine`, `ammonia`) | `0` | Clean. |
| `solvent` | String | `6` raw $\rightarrow$ `3` true | `0` | Mixed formulas, abbreviations, casing, and trailing whitespace: `['water', 'H2O']`, `['ethanol', 'EtOH']`, `['DMF', 'dmf ']`. |
| `purification` | String | `3` (`filtration`, `column`, `dialysis`) | `0` | Clean. |
| `temperature_C` | Float | Continuous | `0` | Synthesis temperature in $^\circ\text{C}$. **Issue:** values $> 300$ (ending in `.15`) are in **Kelvin** mixed into a Celsius column. |
| `time_h` | String | Continuous (mixed units) | `0` | Reaction time in **hours**, **Issue:** stored as string because a subset of rows are labeled in minutes (e.g., `"84 min"`). |
| `n_to_c_ratio` | Float | Continuous | `1,148` | Molar nitrogen-to-carbon ratio. Missing values occur where `nitrogen_source == 'none'` (and any true missing values). |
| `pH` | Float | Continuous | `7,287` | Solution pH of the reaction. Missing values require leakage-free imputation inside the ML pipeline. |
| `particle_size_nm` | Float | Continuous | `14,521` | TEM particle size (nm). **Post-synthesis leakage feature:** only known *after* synthesis; exclude from recipe-design models. |
| `quantum_yield_pct` | Float | Continuous | `2,831` | **Photoluminescence Quantum Yield (%)** — photons emitted per 100 photons absorbed ($0\text{–}100\%$). **Issue:** contains impossible values $> 100\%$. |
| `excitation_nm` | Float | Continuous | `0` | Excitation wavelength (nm) used during fluorescence measurement. |
| `emission_peak_nm` | Float | Continuous | `429` | Emission peak wavelength (nm). Target variable for the optical-measurement model. |

* **Exact Duplicate Rows:** `831` rows.

---

## 3. Final Cleaning Plan (Step-by-Step)

### Step 1: Deduplication

* Remove the `831` **exact duplicate rows**.
* For any remaining duplicate `(batch_id, excitation_nm)` pairs, average numeric optical measurements per `(batch_id, excitation_nm)` so each wavelength reading per batch appears once.

### Step 2: Standardize Categorical Text Labels

* **`carbon_source`:** Trim whitespace, convert to lowercase, and replace spaces with underscores (`" "` $\rightarrow$ `"_"`), collapsing `10` raw strings into **5 clean categories**.
* **`solvent`:** Strip trailing/leading whitespace (fixes `'dmf '`), and map consistently into **3 clean categories**:
  * `'H2O'` $\rightarrow$ `'water'`
  * `'EtOH'` $\rightarrow$ `'ethanol'`

### Step 3: Standardize Numeric Units & Data Types

* **`temperature_C`:** For all rows where `temperature_C > 300`, subtract $273.15$ to convert Kelvin to Celsius ($^\circ\text{C}$).
* **`time_h`:** Leave numeric values already in hours untouched. For every string entry containing `"min"` (regardless of whether it is less than or greater than 60), strip `"min"`, cast to float, and divide by $60.0$ to convert to hours. Cast the entire column to `float`.

### Step 4: Handle Domain Errors & Physical Bounds

* **`n_to_c_ratio`:** Where `nitrogen_source == 'none'` and `n_to_c_ratio` is missing, set to `0.0`.
* **`quantum_yield_pct`:** Replace impossible values ($> 100\%$ or $< 0\%$) with `NaN` rather than deleting the entire row, so valid `emission_peak_nm` readings from the same batch are preserved.

### Step 5: Handle Missing Values & Leakage Prevention

* **`emission_peak_nm` (`429` nulls):** Drop rows with missing `emission_peak_nm` *only* when preparing the emission-wavelength modeling dataset (never impute a target).
* **`pH` (`7,287` nulls) & remaining `n_to_c_ratio` nulls:** **Do not** fill globally before splitting. Impute inside a scikit-learn `Pipeline` (e.g., median imputation) after train/test splitting to prevent data leakage.
* **`particle_size_nm` (`14,521` nulls):** Exclude from predictive models intended for proposing new synthesis recipes, because TEM particle size is only measurable *after* synthesis is completed.

### Step 6: Export Two Clean Modeling Datasets

1. **`cqd_clean_measurements.csv`** *(one row per `(batch_id, excitation_nm)`)* — used to train and evaluate the **emission peak wavelength** model.
2. **`cqd_clean_batches.csv`** *(one row per `batch_id`, $\approx 8,000$ rows)* — used to train and evaluate the **quantum yield (`quantum_yield_pct`)** model, dropping rows where `quantum_yield_pct` is `NaN`.

## 4. Validation & Next Milestones Reminder

* **Split honestly:** Group splits by `batch_id` (so the same batch never appears in both train and test), and run **Leave-One-Lab-Out** cross-validation across `lab_id`.
* **Next step:** Proceed to **Milestone 2 (Explore)** to analyze how `temperature_C`, `time_h`, `n_to_c_ratio`, and `solvent` relate to emission peak wavelength and quantum yield.
