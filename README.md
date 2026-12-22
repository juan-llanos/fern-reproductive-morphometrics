# 🌿 Reproductive Biology of *Nephrolepis* sp.: A Morphometric and Statistical Analysis

*A data science case study on fern reproductive biology, from raw field data to a validated, reusable field-sampling method.*


## Overview

This project began with a simple biological question: does a fern frond's morphometry (length, width, area) relate to how many sori it produces, and is there a recognizable spatial pattern in where those sori appear along the frond? The shape-factor estimation and the reduced-sampling protocol were not part of the original plan, they emerged organically once the morphometric and spatial analyses were done, as practical byproducts of the imputation and curve-shape work already required to answer the original question.

This is exploratory biological research first, and a methods case study second: every step (which correlation coefficient, which regression, which correction) is chosen and justified by what the data actually shows, not applied by default. `n_sori_total` is treated throughout as a countable trait, not as a direct proxy for reproductive output, sorus size, sporangia count per sorus, and spore viability all contribute to actual reproductive capacity and were outside this project's scope. Where the analysis genuinely doesn't support a claim (e.g., no robust relationship between frond size and sori density), the notebooks say so rather than reaching for a positive result.

The dataset comes from original field and image-analysis measurements on 24 individual fronds of *Nephrolepis* sp., collected at the Jardín Botánico de Medellín (Medellín, Antioquia, Colombia), with sori counted at the row level along each frond's fertile zone. One individual (H15) had incomplete data, missing both its total sori count and its entire row-level distribution, which motivated the imputation methodology that runs through the middle of this project. A second data-quality issue, unrelated to missingness, is detailed in The Data section below.

## Repository Structure

```
├── assets/
│   ├── frond_photos/         # Reference photos for individual fronds (H01-H24)
│   ├── sori_photos/          # Close-up detail of sori row distribution
│   └── method_screenshots/
├── data/
│   ├── raw/                  # Original, unmodified field data
│   └── processed/            # Cleaned/imputed datasets produced by each notebook
├── notebooks/
│   ├── 01_data_cleaning.ipynb
│   ├── 02_total_sori_imputation.ipynb
│   ├── 03_spatial_distribution_imputation.ipynb
│   ├── 04_sori_density_engineering.ipynb
│   ├── 05_frond_shape_factor.ipynb
│   └── 06_sori_estimation_reduced_sampling.ipynb
├── outputs/
│   └── figures/               # Exported summary figures (one or more per notebook)
├── src/
│   └── plotting.py           # Shared plotting helpers (e.g. per-frond heatmaps)
├── .gitignore
├── LICENSE
├── README.md
├── requirements.txt
└── run_pipeline.py           # Runs all notebooks in order
```

Each notebook reads its inputs from `data/processed/` (written by the previous notebook) and exports its own output there, so the pipeline runs end-to-end in numeric order.

## The Data

Two raw datasets, one row per unit of observation:

| Dataset | Granularity | Key columns |
|---|---|---|
| `fronds.csv` | One row per individual (24 total) | `individual_id`, `frond_length_cm`, `frond_width_cm`, `leaf_area_cm2`, `n_sori_total` |
| `sori.csv` | One row per pinna-pair position along a frond (1,921 total) | `individual_id`, `row_id`, `n_sori_per_row` |


`leaf_area_cm2` was measured via digital image analysis (ImageJ); the rest via direct physical/field measurement. Sori were counted on one side of each pinna pair (bilateral symmetry assumed) and doubled to represent the full pair.

Two data-quality issues drive much of the project's methodology:
- **Individual H15** has no row-level sori records at all (100% missing at the row level) and no total sori count either.
- **Individual H19** showed a discrepancy between its recorded total and the sum of its row-level counts, traced to a genuine data-entry error and corrected against the original field records (see `01_data_cleaning`).


## Data Collection & Image Processing

Morphometric measurements and reproductive counts were extracted from original field specimens using standardized digital photography and image analysis tools.

### Study site and sampling
All measurements come from 24 individual plants of *Nephrolepis* sp. growing at the Jardín Botánico de Medellín. One frond per individual was measured and photographed (`H01`–`H24`), so each row of `fronds.csv` corresponds to a different plant. Length and width were taken directly on the frond, area was extracted from the photographs (see below), and sori were counted row by row along the fertile zone. The sampling was not designed to be random or representative of any wider population, so the results describe these 24 individuals and should be read with that in mind.


### 1. Primary Biological Data
A total of 24 individual fronds (`H01`–`H24`) were photographed under a standardized manual setup (flat against a white background with a scale line, minimizing shadows) to assess overall morphology and row-level sori distribution along the fertile zone.

| Representative Frond Sample (`H03`) | Fertile Zone Detail — Sori Rows (`H01`) | Representative Frond Sample (`H14`) |
| :---: | :---: | :---: |
| <img src="assets/frond_photos/H03.jpg" width="220"/> | <img src="assets/sori_photos/H01.jpg" width="220"/> | <img src="assets/frond_photos/H14.jpg" width="220"/> |

*The full collection of original frond photographs is available in the [`assets/frond_photos/`](assets/frond_photos/) directory.*

### 2. Area Extraction via ImageJ
Total surface area for each frond was quantified using **ImageJ** through standardized scale calibration, color thresholding, and automated boundary extraction.

![ImageJ Area Measurement Workflow](assets/method_screenshots/imagej_area_measurement.png)
*Figure 1: Digital image processing workflow in ImageJ showing color thresholding and direct frond area calculation.*



## The Pipeline

| # | Notebook | What it does | Key techniques |
|---|----------|---------------|-----------------|
| 01 | **Data Cleaning** | Standardizes column names/types and runs three validation checks (ID uniqueness, referential integrity between datasets, aggregate vs. row-level consistency). Confirms H15's missing data is a complete individual-level gap, and traces H19's discrepancy back to a data-entry error, corrected against original field records. | Data auditing, cross-dataset validation |
| 02 | **Total Sori Imputation** | Imputes H15's missing total sori count. Distribution diagnostics (skewness, Shapiro-Wilk) justify Spearman over Pearson correlation. Compares OLS vs. Theil-Sen regression; Cook's distance and leverage analysis reveal a high-influence individual (H13) that shifts OLS coefficients by 30–50%, motivating the more robust Theil-Sen estimator for the final imputation. | Shapiro-Wilk, Spearman + Bonferroni, Cook's distance/leverage, **Theil-Sen regression** |
| 03 | **Spatial Distribution Imputation** | Imputes *how* H15's sori are distributed along the frond, not just the total. After Benjamini-Hochberg correction across 20 simultaneous tests, no morphometric predictor for curve shape survives at the original 5-point resolution; a sensitivity check at finer resolution (n=10) surfaces a handful of significant point-position correlations on raw counts, but they disappear once each curve is scaled by the frond's own mean sori per fertile row (0 of 40), so they reflect frond size rather than curve shape. Implements a weighted KNN-donor method instead (K=9, selected via leave-one-out cross-validation), validated per-individual (mean Pearson r = 0.784). A baseline check shows most of that fit comes from the bell shape all fronds share: a plain average of all donors already reaches 0.761, so morphometric matching adds only a little. | Benjamini-Hochberg correction, weighted KNN-donor imputation, leave-one-out cross-validation, baseline comparison |
| 04 | **Sori Density Engineering** | Tests whether larger fronds pack sori more densely, or just proportionally more. After Bonferroni correction, no density relationship survives; a complementary log-log allometric regression (b ≈ 0.55–0.56) cannot rule out isometric growth. A sensitivity check excluding the imputed H15 (Section 5.4) confirms the allometric exponent is stable regardless of its inclusion. Sori count is treated as a countable trait, not as reproductive output. | Pearson/Spearman + Bonferroni, allometric scaling, Theil-Sen robustness check |
| 05 | **Frond Shape Factor** | Derives a shape coefficient K for this sample so leaf area can be estimated as `K · length · width`, without image analysis. Two estimation methods (ratio-average, no-intercept regression) converge closely (K ≈ 0.49–0.50). | No-intercept OLS vs. ratio-average, error analysis with photographic validation of outliers |
| 06 | **Sori Estimation via Reduced Sampling** | Validates estimating an individual's total sori count from a small number of sampled rows instead of counting every row of the fertile zone (29–62 rows in this sample), using numerical integration. Going from 5 to 9 sampled points lowers the error for most individuals (paired Wilcoxon: p=0.003 for the trapezoidal rule). At 9 points the three methods do not differ significantly on typical error, so the final choice rests on worst-case behavior: the trapezoidal rule, which cannot overshoot sharp sori peaks the way Simpson's rule can. | Simpson's rule, trapezoidal rule, hybrid averaging, Wilcoxon signed-rank test |



## Key Methods Used

- **Robust statistics**: Spearman over Pearson where normality/outliers are violated (verified via Shapiro-Wilk and skewness, not assumed); Theil-Sen regression as a robust alternative to OLS.

- **Multiple comparison correction**: Bonferroni and Benjamini-Hochberg, applied wherever more than one simultaneous hypothesis test is run.

- **Influence diagnostics**: Cook's distance, leverage, and studentized residuals to identify and reason about high-influence observations rather than removing them blindly.

- **Imputation**: regression-based (Theil-Sen) for a scalar target, validated via Cook's distance, leverage, and predicted-vs-observed fit; weighted KNN-donor reconstruction for a full distribution shape, validated with leave-one-out cross-validation. Imputed values are flagged (`is_imputed`) throughout, so downstream analysis can include or exclude them explicitly.

- **Allometric scaling**: log-log regression to test isometric vs. non-isometric growth.

- **Numerical integration**: A 9-point reduced-sampling protocol (trapezoidal rule) estimates total sori count with a ~4.5% median error on the 23 fronds used to develop it (an in-sample figure), counting about 80% fewer rows for a typical frond (9 rows instead of a median of 47).



## Conclusions

Across the six notebooks, three threads tie the project together:

1. **Frond size and total sori count are related, but not simply.** Sori count correlates moderately with all four morphometric predictors tested (frond length, width, leaf area, and pinna-row count; Spearman rho 0.56–0.67, notebook 02). Leaf area, despite combining length and width, does not predict sori count better than either dimension alone, but the four coefficients are too close to rank at n = 23, so this should not be read as a real difference.

2. **Sori are not distributed proportionally to size once density is considered.** Normalizing sori count by leaf area (notebook 04) reveals a directional trend: larger fronds show lower sori density, and the log-log exponent estimated with OLS is b≈0.55, below the value of 1 expected under proportional scaling. Neither result is statistically confirmed at this sample size, and the direction of the departure from proportionality depends on the estimator: a standardized major axis (SMA) fit, which allows for measurement error in leaf area, gives an exponent above 1 (notebook 04, Section 5.5). This is the project's most open-ended finding, and the one most worth revisiting with a larger sample. This result also holds when the imputed individual (H15) is excluded (notebook 04, Section 5.4), confirming it is not an artifact of that imputation.

3. **Two field-friendly shortcuts came out of understanding the data's structure well enough to simplify it.** The shape factor (K≈0.50, notebook 05) estimates leaf area from two linear measurements instead of image analysis; the reduced-sampling protocol (notebook 06, 9 points via the trapezoidal rule) estimates total sori count from a fraction of the rows a full count would require. Neither was the original goal, both are practical byproducts of the deeper analysis.

**A cross-notebook signal worth noting.** H20 stands out in three notebooks: it is the worst case in the KNN leave-one-out validation (notebook 03), the only individual above the Cook's distance threshold in the allometric model (notebook 04), and one of the sharp-peak individuals in notebook 06. These are different diagnostics, but they look at the same plant, and H20 has the shortest fertile zone of the 23 observed individuals (29 rows) and the lowest sori count (482). The three flags most likely reflect one atypical trait rather than three separate confirmations, so H20 is a good candidate for closer inspection in future work.

**Scope and limitations.** This project characterizes patterns in sori count and spatial distribution, it does not measure reproductive capacity directly. Two fronds with the same sori count are not necessarily equally reproductive: sorus size, sporangia count per sorus, and spore viability all matter and were not measured here. The sample size (n=24, with one individual imputed) is also a limiting factor specifically for the density and allometric questions; results there are reported as directionally suggestive rather than statistically confirmed, and documented as such rather than overstated. All individuals come from a single site (Jardín Botánico de Medellín), so the findings cannot be extended to other populations or growing conditions without further sampling.

Some limits come from the data and design themselves. H15's total sori count is a model prediction with a wide plausible range, and the pipeline carries it forward as a single value; only notebook 04 checks what happens when it is excluded. The leave-one-out validation in notebook 03 gives each held-out frond its true sori total, whereas for H15 only an estimate exists, so the validation is somewhat more favorable than the real imputation case, and the number of donors (K=9) was chosen on that same validation. Frond age, maturity and light conditions were not recorded, so the low sori counts of some individuals (H08, H19 and H20, for example) could reflect developmental stage as much as size. Finally, the 9-point protocol of notebook 06 was evaluated on the 23 fronds used to choose it and has not been tested on new material.




## Tech Stack

Python · pandas · numpy · matplotlib · seaborn · scipy.stats · statsmodels · scikit-learn


## Running the Pipeline

**Requirements:** Python 3.12 and [Anaconda](https://www.anaconda.com/) or Miniconda.

Notebooks are numbered and designed to be run in order (01 → 06); each reads the processed output of an earlier notebook rather than the raw data directly (with the exception of `01`, which reads the raw files).

```bash
git clone https://github.com/juan-llanos/fern-reproductive-morphometrics.git
cd fern-reproductive-morphometrics
conda create -n helechos_env python=3.12 -y
conda activate helechos_env
pip install -r requirements.txt
jupyter notebook notebooks/01_data_cleaning.ipynb
```

To run the whole pipeline without opening Jupyter, use `python run_pipeline.py`. It executes the notebooks in order and saves their outputs in place; `--from 4` starts at notebook 04.


## Author

**Juan Felipe Llanos Pérez** — data analysis and biological fieldwork.

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
