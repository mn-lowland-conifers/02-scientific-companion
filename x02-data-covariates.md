# 2. Data & Covariates

Each model in this project is created using two types of input. The first is the point observations used to train and validate the models. The second is a statewide covariate raster stack, which is sampled at each point location to train the models and is used to create the spatial predictions that become the final raster map products. This section goes over the methods of curation and consolidation of this data. Additional information on the parameters, software, and implementation are documented in the technical ebook (03-peatland-carbon-modeling).

## 2.1 Study Area and Peatland Definition

The study area of this project is the entire state of Minnesota. Peat occurrence is treated as a spatial prediction target and is not synonymous with wetlands or mapped organic soils. Peat presence was defined from the point data observations described below and represented with the binary target `peat_binary`, where 1 denotes peat present and 0 denotes peat absent. Peat probability, peat depth, and peat decomposition are modeled as separate targets.

## 2.2 Reference and Training Data

### 2.2.1 Point Observations

Training and validation observations were compiled from three primary sources. Together, these sources created a spatially distributed dataset across the state.

- **Minnesota Peat Inventory:** A dataset collected by the Minnesota DNR during the 1970s and 1980s. It contains probe measurement peat depths across peatlands in Minnesota as well as laboratory analyzed data including von Post decomposition class, bulk density, carbon content, ash content, among other metrics at a horizon level.
- **NASIS pedon data:** The National Soil Information System (NASIS) is the USDA Natural Resources Conservation Service (NRCS) database that populates soil survey. The dataset contains soil profile descriptions of mineral and organic soils across the United States.
- **Minnesota Biological Survey (MBS) relevé data:** The MBS relevé dataset contributes presence and absence observations derived from native plant community classifications. Peat associated community types are coded as peat present and non-peat (upland) communities are coded as peat absent. Because these labels are inferred from plant community type and not directly measured they only populate peat occurrence.

### 2.2.2 Curation by Model Type

The three data sources were combined and filtered depending on which model the resulting dataset trains, producing three separate point CSVs:

| Dataset | Target | N |
|---|---|---|
| Probability | `peat_binary` (1/0) | 57,134 |
| Depth | `depb` (cm) | 8,223 |
| Composition | `Fibric_pct`, `Hemic_pct`, `Sapric_pct` | 18,041 |

**Probability:** The peat probability models were trained on the peat binary presence/absence dataset compiled from the DNR peat inventory, NASIS, and the MBS. One of the preprocessing decisions made was to exclude observations that contained an organic layer thickness of 1–20cm. These shallow observations often represent "duff layers" or thin accumulations of organic matter such as leaf litter on the forest floor and do not indicate the presence of a true histosol. After applying this filter the final training dataset contained 57,134 points.

**Depth:** The target, `depb`, is peat depth in centimeters. Depth is a masked regression problem where rather than training on the full point set, the model is trained only on locations that (1) have a measured depth greater than zero and (2) fall within the probability model's peat mask.

**Composition:** The composition model is able to answer "how decomposed is it?" This distinction matters because more decomposed (Sapric) peat is denser than less decomposed (Fibric) peat. Training data comes from MN DNR Peat Inventory and NASIS with horizon-level decomposition classifications that are restricted to the top 50 cm of the profile. `Unknown_pct`, which is an uncertain category in the raw pedon data, was dropped, and the classes are normalized to sum to 100% per training point.

### 2.2.3 Wetland and Soil Reference Layers

**National Wetlands Inventory (NWI):** Wetland polygons were rasterized and classified by Cowardin code into three groups: non-wetland, wetland, and lowland conifer (PFO4/PSS4/PFO2/PSS2 plus other codes with "/4"). Model experimentation found that the 3 class coding gave no improvement over a binary wetland/non-wetland coding. Binary encoding was kept in the final random forest model because it preserved meaningful wetland/non-wetland discrimination without creating polygon artifacts. The final LightGBM models use the 3 class coding.

**gNATSGO organic soils:** The gNATSGO raster was used to classify organic soils into 8 taxonomic classes as well as a binary "any organic component" layer. Both gNATSGO derived layers ended up being excluded from probability model training as predictors because they are peat classification products and including them caused circular logic. They were retained as reference/validation layers and used selectively in other peat property models.

## 2.3 Covariate Stack

Environmental covariates including features such as terrain, hydrology, vegetation, climate, and landscape were curated as spatial raster data. All covariates were aligned to the same 10m grid in EPSG:5070 (NAD83 / Conus Albers Equal Area) which allows layers from different sources to be stacked and used in model training. In total, there were 172 candidate features before any filtering was completed.

### 2.3.1 Elevation and Elevation Derivatives

**Source:** USGS 3D Elevation Program (3DEP), 10m resolution

The 3DEP digital elevation model (DEM) was mosaicked statewide and used to compute terrain derivatives with WhiteboxTools. Derivatives that are impacted by water flow were computed separately by HUC8 watershed instead of statewide.

- **Statewide:** Slope, aspect, hillshade, and curvature. These derivatives only require local information and do not depend on upstream drainage areas.
- **By HUC8 watershed:** The DEM was first hydrologically conditioned so that waterflow can run continuously throughout the landscape, then derivatives of D8 and D-infinity flow accumulation, deviation from mean elevation, and relative topographic position were calculated. A 5km buffer was placed around each HUC8 boundary to avoid edge effects during this process.
- **Topographic wetness index (TWI):** Calculated from D-infinity flow accumulation and slope.

### 2.3.2 Sentinel-2 Imagery

**Source:** Sentinel-2 from Google Earth Engine (GEE), 2019–2024

Sentinel-2 imagery was composited in GEE into spring (April–May), summer (June–August), and fall (September–October) medians. Cloud masking was applied to all 3 seasons and snow and ice were also masked for spring and fall.

- **Spectral bands and indices:** Each seasonal composite has ten spectral bands and two derived indices: the normalized difference vegetation index (NDVI), which indicates vegetation health and density, and the normalized difference moisture index (NDMI), which is sensitive to surface moisture.
- **Tasseled Cap:** Tasseled Cap Transformation compresses multiband data into single bands that can better track soils, urban areas, and vegetation. Brightness, Greenness, and Wetness components were computed from the Sentinel-2 imagery using Landsat 8 coefficients (Baig et al., 2014).

### 2.3.3 Sentinel-1 Radar Imagery

**Source:** Sentinel-1 from Google Earth Engine (GEE), 2019–2024

Sentinel-1 synthetic aperture radar (SAR) data was composited in GEE for the same three seasons, combining ascending and descending passes. Each seasonal composite includes VV backscatter (dB), VH backscatter (dB), and the VV/VH ratio.

### 2.3.4 Climate

**PRISM** 30-year climate normals were used for mean annual precipitation, mean July maximum temperature, mean annual temperature, and mean January minimum temperature. All four were resampled to 10m using bilinear interpolation.

### 2.3.5 Distance Features

Euclidean distance rasters to water bodies, streams, and roads were computed from Minnesota statewide vector layers (MnDOT Roadway Routes; DNR RiversStreams; DNR HydroFeatures) using GDAL proximity tools. Waterbody edge is the distance from the pixel to the closest edge of the water body it is in, showing the distance to shore. Roads was removed from the final probability model due to artifacts.

### 2.3.6 Excluded Layers

Certain covariates were excluded from training regardless of the feature selection outcomes.

**Circular logic:** Layers that are peat classification products themselves (`histosols`, `npc_peatland_indicator`, gNATSGO organic-soil layers) were found to inflate model performance metrics by creating a reference map of peat layers rather than learning to predict the landscape.

**Polygon artifacts:** Three one-hot encoded categorical layers: quaternary geology classification, Pennock landform class, and geomorphons were tested early in the project and eventually excluded from all production models. These layers produced polygon shaped artifacts in the spatial inference outputs.

## 2.4 Land Cover Mask

NLCD bare earth, water, and urban were masked out. A layer with ag (includes hayland) masked as well was also made.

## 2.5 Computing Environment and Reference Grid

All covariate processing and model training was performed on the Minnesota Supercomputing Institute (MSI) Agate cluster (AMD EPYC, SLURM batch scheduling).

Every covariate is aligned to a reference grid (gNATSGO 10m MUKEY) using `gdalwarp` with bilinear resampling for the continuous covariates and nearest-neighbor for categorical covariates. The shared reference grid allows covariates coming from different sources to be stacked together and read pixel-for-pixel across the entire state boundary.

## 2.6 Candidate Feature Set Summary

Combining all covariate groups above, the feature stack totaled 172 features before any filtering. Two reduction stages were then applied:

1. **Correlation filtering** (Pearson |r| ≥ 0.90, dropping the lower variance feature of each correlated pair)
2. **Recursive Feature Elimination**, applied only for Random Forest models

Final feature counts and the specific covariates retained are included in the model's results in Ch. 3 (Probability), Ch. 4 (Depth), and Ch. 5 (Composition).

## References

Baig, M. H. A., Zhang, L., Shuai, T., and Tong, Q. (2014). Derivation of a tasselled cap transformation based on Landsat 8 at-satellite reflectance. *Remote Sensing Letters*, 5(5), 423–431.
