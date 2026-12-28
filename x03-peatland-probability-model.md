# 3 Peatland Probability Model

The peatland probability model is the foundational layer of the peatland characteristic mapping workflow. It predicts the likelihood that peat is present at every 10m pixel in Minnesota as a percentage from 0-1. The resulting probability raster was then thresholded into a binary peat mask, which was used as the masking boundary for all other property models, including peat depth, organic decomposition, and carbon stock.

## 3.1 Class Scheme

The model predicts a binary target called `peat_binary`:

| Value | Meaning |
|---|---|
| 1 | Peat present (organic soil) |
| 0 | Peat absent (mineral soil) |

Training points are compiled from three primary sources (see 03-peatland-carbon-modeling ebook Ch. 2): the Minnesota DNR Peat Inventory, NRCS soil survey pedon data (NASIS), and The Minnesota Biological Survey (MBS). The compiled training set (`binary_peat_features_s1_combined.csv`) contains 57,134 points, with a class imbalance of about 3:1 negative:positive (non-peat:peat).

## 3.2 Feature Selection

The covariate stack was reduced in two separate stages before model training:

- **Correlation filter:** 171 initial features were compared in pairs where Pearson |r| ≥ 0.90. The lower variance feature of the pair was dropped leaving 139 features.
- **Recursive Feature Elimination (RFE):** Applied only for Random Forest models, with iterative removal of the lowest importance feature evaluated against spatial cross validation.

Certain covariates were excluded from training regardless of the feature selection outcomes.

- **Circular logic:** Layers that are peat classification products themselves (`histosols`, `npc_peatland_indicator`, gNATSGO organic-soil layers) were found to inflate model performance metrics by creating a reference map of peat layers rather than learning to predict the landscape. An example of this is an early random forest model run that included these layers scored AUC = 0.994 which shows circularity and not actual predictive power.
- **Polygon artifacts:** One-hot encoded categorical layers (`quaternary_geology`, `pennockLandformClass`, `geomorphons`) resulted in edge effects in the spatial inference outputs that traced drawn polygon boundaries. Dropping these layers cost minimal AUC (~0.002 in the initial random forest comparison) for a noticeable gain in visual performance.

The final LightGBM model used 58 features.

## 3.3 Cross-Validation

Two cross-validation methods were run for every model in this project and both are reported.

- **Random cross-validation:** Stratified 5-fold KFold, shuffled, was used as the conventional validation approach. However, because random grouping can place spatially close observations in both the training and validation folds, the model can use these correlated observations which results in artificially high performance estimates.
- **Spatial block cross-validation:** Used as the primary decision making metric. The state of Minnesota was divided into a 50 km × 50 km grid with all points in the same grid block being placed in the same fold. Blocks are then distributed across 5 folds. Because an entire 50 km block is withheld at once, the model cannot always use nearby training points during validation. This produces a lower but more accurate estimate of mapping.

The difference between random and spatial CV scores also helps to quantify the degree of spatial autocorrelation that exists.

## 3.4 Algorithms and Model Selection

Three different algorithms; Random Forest, XGBoost, and LightGBM were run to predict peat probability and the best performing model was selected as the final production model. Other algorithms that were originally tested (GAM, SVM, Logistic Regression, CNN) were dropped because they consistently underperformed on spatial cross-validation AUC or had issues during spatial inference creation.

All probability models were evaluated on spatial block cross-validation AUC as the primary selection criterion, with F1 at optimal threshold and average precision as secondary metrics.

| Model | Spatial CV AUC | Avg Precision | F1 | Brier |
|---|---|---|---|---|
| Random Forest | 0.9567 | 0.8861 | 0.8063 | 0.0520 |
| XGBoost | 0.9615 | 0.8892 | 0.8105 | 0.0556 |
| LightGBM | 0.9624 | 0.8917 | 0.8152 | 0.0542 |
| GAM | 0.9544 | 0.8567 | 0.7958 | 0.0819 |
| SVM RBF | 0.9525 | 0.8528 | 0.8010 | 0.0753 |
| Logistic Regression | 0.9454 | 0.8139 | 0.7757 | 0.0918 |
| CNN 15×15 | 0.8914 | 0.7690 | 0.7313 | 0.2243 |
| CNN 31×31 v3 | 0.9621 | 0.9302 | 0.8527 | 0.0786 |
| **LightGBM V2 (final)** | **0.9642** | **0.9002** | **0.8163** | **0.0483** |

LightGBM was selected as the best performing algorithm for the probability model. The final hyperparameters were:

- `n_estimators = 620`, `learning_rate = 0.0166`
- `num_leaves = 282`, `max_depth = 15`, `min_child_samples = 92`
- `subsample = 0.56`, `colsample_bytree = 0.72`
- `reg_alpha = 3.38`, `reg_lambda = 0.71`

Class imbalance was addressed with `scale_pos_weight` set to the ratio of negative to positive training examples in initial model runs. Unweighted models were used for all final probability maps.

## 3.5 Threshold Selection

Because downstream models and acreage require a binary peat/non peat surface, the continuous probability output was thresholded. The threshold was chosen by sweeping 500 cutoffs (0.01–0.99) across spatial-CV out of fold predictions and evaluating each against several other metrics:

| Metric | Optimal threshold |
|---|---|
| Youden's J | 0.161 |
| Balanced Accuracy | 0.161 |
| F1 | 0.362 |
| Accuracy | 0.466 |
| Matthews Correlation Coefficient (MCC) | 0.466 |

The final threshold selected for the probability model is the median across these metrics: 0.362. This differs from the single-metric (F1-optimal) threshold approach that was used in the initial random forest pipeline which was 0.327. Using multiple metrics rather than just the F1 score was chosen to prevent selecting a threshold that looks good on one criteria but is poorly balanced on others.

## 3.6 Results

### 3.6.1 Accuracy

| Metric | Spatial CV | Random CV |
|---|---|---|
| AUC | 0.9642 | 0.9766 |
| Average Precision | 0.9002 | 0.9325 |
| Brier score | 0.0483 | 0.0383 |

**Confusion matrix at the 0.362 threshold (spatial CV):**

| | Predicted peat | Predicted non-peat |
|---|---|---|
| **Peat** | 8,551 | 1,846 |
| **Non-peat** | 2,003 | 44,734 |

| Precision | Recall | F1 | Accuracy | Balanced Accuracy |
|---|---|---|---|---|
| 0.810 | 0.822 | 0.816 | 0.933 | 0.890 |

### 3.6.2 Probability Surface

The model is then used to create a spatial inference which is a continuous statewide probability of peat raster (10 m, EPSG:5070). This raster was then encoded as a Cloud Optimized GeoTIFF (COG) to create a smaller file for distribution and access.

![Statewide peatland probability.](figures/fig_mn_prob_statewide_tribalmask.png)

![Statewide peat mask at the 0.362 probability threshold.](figures/fig_mn_probbin_statewide_tribalmask.png)

### 3.6.3 Mapped Extent and Threshold Sensitivity

Applying the 0.362 threshold statewide results in a mapped peatland extent of:

| Metric | Value |
|---|---|
| Acres | 7,553,829 |
| Hectares | 3,056,926 |
| Square kilometers | 30,569 |

The mapped extent is dependent on the threshold that is used, which is why multiple metrics were used in the final approach.

| Probability threshold | Mapped acres |
|---|---|
| ≥ 0.25 | 9,189,405 |
| ≥ 0.33 | 7,910,744 |
| **≥ 0.362 (final)** | **7,553,829** |
| ≥ 0.45 | 6,726,459 |
| ≥ 0.50 | 6,302,600 |

### 3.6.4 Downstream Role

The thresholded peat mask (probability ≥ 0.362) defines the spatial mask for every other property model that was created by this project: peat depth, organic decomposition (Fibric/Hemic/Sapric percent), and carbon stock estimate.
