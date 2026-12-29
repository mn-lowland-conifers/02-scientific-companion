# 10. Validation Analysis
Part II — Field Validation & Ecosystem Carbon (2025 Season)


## Sections to cover
- 10.1 Measured vs modeled — probability, depth, decomposition fraction, carbon stock; error metrics (RMSE, ME/bias, R^2, concordance); performance by stratum (type/region/condition) 
- 10.2 Above:belowground partitioning — field-measured peat-C:tree-C ratio; corroboration of belowground-dominance conclusion 
- 10.3 Bias diagnosis & feedback — where/why the model under-/over-predicts; spatial reliability map; 


## Validation of the Peat Probability Model

The peat probability model was validated with cross-validation of the training points and with the verification data collected during the 2025 field season.

### Cross-Validation

Two cross-validation methods were used and both are reported.

- **Random cross-validation:** Stratified 5-fold KFold, shuffled.
- **Spatial block cross-validation:** Was used as the primary decision making metric. The state of Minnesota was divided into a 50 km × 50 km grid with all points in the same grid block being placed in the same fold. Blocks are then distributed across 5 folds.

| Metric | Spatial CV | Random CV |
|---|---|---|
| AUC | 0.9642 | 0.9766 |
| Average Precision | 0.9002 | 0.9325 |
| Brier score | 0.0483 | 0.0383 |
| n | 57,134 | 57,134 |

### Accuracy at the 0.362 Threshold

Confusion matrix at the 0.362 threshold (spatial CV):

| | Predicted peat | Predicted non-peat |
|---|---|---|
| **Peat** | 8,551 | 1,846 |
| **Non-peat** | 2,003 | 44,734 |

| Precision | Recall | F1 | Accuracy | Balanced Accuracy |
|---|---|---|---|---|
| 0.810 | 0.822 | 0.816 | 0.933 | 0.890 |

![Precision-recall curve (spatial CV).](figures/prob_lgbm_v2_pr_curve.png)

![Calibration, 10 equal-frequency bins (spatial CV, n = 57,134).](figures/prob_lgbm_v2_calibration.png)

### 2025 Field Verification Data

The modeled peat probability raster was compared with the field measured depth data from 133 sites. Sites with a field depth of 40 cm or more are considered peat.

| | Predicted peat (≥ 0.362) | Predicted non-peat (< 0.362) | Total |
|---|---|---|---|
| **Peat (≥ 40 cm)** | 120 | 7 | 127 |
| **Non-peat (< 40 cm)** | 3 | 3 | 6 |
| **Total** | 123 | 10 | 133 |

The raster and field measurements agree at 92% of sites, and 94% of the peat sites are predicted as peat. Only 6 of the 133 sites are non-peat.

## Validation of the Peat Depth Model Against the 2025 Field Data

The RK2 peat depth model was compared with the 2025 measured depth data at 123 sites. The results are binned for comparison (bias = raster − field, in cm).

| Observed bin (cm) | n | Field mean | Raster mean | Raster range | Bias | MAE | Within ±50 cm |
|---|---|---|---|---|---|---|---|
| 0–40 | 3 | 23 | 111 | 92–126 | +88 | 88 | 0% |
| 40–100 | 22 | 72 | 150 | 79–216 | +78 | 78 | 32% |
| 100–200 | 45 | 152 | 162 | 93–246 | +10 | 32 | 80% |
| 200–300 | 26 | 244 | 165 | 93–250 | −79 | 81 | 19% |
| 300+ | 27 | 417 | 166 | 63–256 | −251 | 251 | 0% |
| **All** | **123** | **212** | **160** | **63–256** | **−52** | **100** | **39%** |

### Bin agreement

The raster predictions and field measurements are in the same depth bin at 33% of sites. Agreement within one bin is 80%, but this is largely due to clustering in the raster predictions at the 100–200cm range, which is next to two other bins. The Spearman rank correlation between observed and predicted depth is 0.18 (p = 0.04) which means there is weak evidence that the deeper sites are receiving deeper depth predictions.

### Figures

::: {#fig-depb layout-ncol=2}
![Scatter](figures/x10_depth_rk2_scatter.png)

![Confusion matrix](figures/x10_depth_rk2_confusion.png)

Field validation of the depth model (n = 123)
:::

- **Scatter plot:** Points sit around the 63–256cm mark across the predicted range and no point reaches the 1:1 line above 256 cm.
- **Confusion matrix:** Most sites land in the 100–200 cm predicted column. All 27 sites deeper than 300 cm are predicted below 300 cm, and 15 of them fall in the 100–200 cm bin.
