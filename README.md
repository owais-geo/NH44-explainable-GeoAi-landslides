# Explainable, Leakage-Free GeoAI for Landslide Susceptibility Along NH-44 (Chenab Basin, J&K)

**[Explore the Live Interactive Susceptibility Map →](https://owais-geo.github.io/NH44-explainable-GeoAi-landslides/)**

An end-to-end, reproducible Geospatial Data Science workflow mapping calibrated landslide susceptibility across a **5,245.9 km²** (25 km buffer) corridor along the **Udhampur–Ramban–Banihal** section of National Highway 44 (NH-44) in Jammu & Kashmir. Rather than relying on default random train/test splits, this project explicitly audits **spatial data leakage**, **spatial autocorrelation in residuals**, **probability calibration**, **survey accessibility bias**, and **model explainability (SHAP)**.

![NH-44 Calibrated Landslide Susceptibility Map](figures/fig6_corridor_susceptibility_map.png)

---

## Key Quantitative Findings

* **Spatial Leakage Exposed:** Standard 5-fold Random CV inflated XGBoost ROC-AUC by **+0.0242** (`0.9497` → `0.9255`) and LightGBM by **+0.0237**, whereas linear Logistic Regression shifted by only **+0.0028**—demonstrating how tree models exploit spatial autocorrelation when evaluated randomly.
* **Road-Bias Audit Passed:** Dropping `dist_road_m` reduced Spatial-CV XGBoost ROC-AUC modestly (`0.9255` → `0.9007`), confirming genuine physical learning of Himalayan slope, elevation, fault, and extreme rainfall controls beyond road-access mapping bias.
* **61.7% Reduction in Spatial Residual Clustering:** Global Moran's I (`k = 8` KNN in EPSG:32643) dropped from **+0.5429** (raw landslide labels) to **+0.2078** (XGBoost Spatial-CV residuals), outperforming Logistic Regression (**+0.2549**).
* **48.8% Calibration Error Reduction:** Isotonic calibration inside Spatial Block CV lowered Expected Calibration Error (ECE) from **0.0514** to **0.0263** (`Brier = 0.1094`, `AUC = 0.9237`).
* **Concentrated Infrastructure & Population Exposure:** Only **7.6%** of the corridor (**396.5 km²**) falls in High or Very High calibrated risk (`P >= 60%`), yet it encompasses **189,634 residents (12.6%)** and **204.5 of 297.1 OSM carriageway-km (68.8%)** of NH-44.

---

## Data & Feature Engineering

* **Landslide Inventory (`n = 481` positives):** Filtered from 30,842 Geological Survey of India (GSI) records to the 25 km NH-44 corridor (`509` raw), followed by deterministic **60 m spatial thinning** in UTM Zone 43N (`EPSG:32643`) to remove same-slope duplicates.
* **Constrained Pseudo-Absences (`n = 481` negatives):** Stratified 1:1 sampling in Google Earth Engine strictly on slopes `> 5°`, outside permanent water bodies (ESA WorldCover class 80), and `>= 500 m` outside any known GSI slide (`962` master samples, zero missing values).
* **Predictor Screening (VIF):** Computed 17 predictors from Copernicus GLO-30 DEM, MERIT Hydro, CHIRPS Daily monsoon P95 rainfall (2019–2024), Sentinel-2 monsoon NDVI (2022–2024), ESA WorldCover, GSI 1:250k Lineaments (`417` local faults), and OpenStreetMap roads (`4,545` segments). Removed 3 collinear features (`rain_monsoon_mm`, `log_spi`, `relief_150m`), reducing all remaining continuous VIFs below **4.32** (`slope VIF = 1.56`).

---

## Validation Benchmark (5-Fold Random CV vs. 5 km Spatial Block CV)

Partitioned across **203 unique 5 km × 5 km spatial tiles** using `StratifiedGroupKFold`.

| Model | Random CV AUC | Spatial Block CV AUC | Leakage Gap | Spatial PR-AUC | Spatial F1 | Spatial Brier | Road-Free Spatial AUC |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Logistic Regression** | 0.9058 | 0.9030 | +0.0028 | 0.9057 | 0.8247 | 0.1232 | 0.9008 |
| **XGBoost (Selected)** | **0.9497** | **0.9255** | +0.0242 | **0.9314** | **0.8379** | **0.1116** | **0.9007** |
| **LightGBM** | 0.9456 | 0.9218 | +0.0237 | 0.9290 | 0.8253 | 0.1164 | 0.8959 |

![Spatial CV Residual Diagnostics and Calibration Curve](figures/fig2_diagnostics_calibration.png)

---

## Explainable GeoAI (Out-of-Fold Spatial-CV SHAP)

SHAP values were computed strictly **out-of-fold** so every site is explained by a model that never saw its 5 km spatial tile. Top global drivers by mean `|SHAP|`:

1. **Monsoon NDVI (`1.2394`)**
2. **Distance to Road (`1.2262`)**
3. **Slope (`0.7211`)**
4. **Elevation (`0.5963`)**
5. **Extreme Monsoon Rain P95 (`0.2670`)**
6. **Distance to Stream (`0.2223`)**
7. **Distance to GSI Fault (`0.1460`)**

![Global SHAP Beeswarm Plot](figures/fig3_shap_beeswarm.png)

---

## Corridor Exposure Summary (100 m Calibrated Grid · 524,595 Pixels)

| Calibrated Risk Zone | Area (km²) | Area (%) | WorldPop Residents | NH-44 (Carriageway-km*) | All Roads (Carriageway-km*) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Very Low (0–20%) | 3,070.7 | 58.5% | 571,929 | 0.5 | 4.2 |
| Low (20–40%) | 1,159.0 | 22.1% | 429,883 | 24.1 | 524.6 |
| Moderate (40–60%) | 619.6 | 11.8% | 311,402 | 68.0 | 1,139.0 |
| **High (60–80%)** | **227.0** | **4.3%** | **113,732** | **85.9** | **790.2** |
| **Very High (80–100%)** | **169.5** | **3.2%** | **75,902** | **118.6** | **1,014.7** |

*\*Road lengths reflect OpenStreetMap multi-lane dual-carriageway and link geometries rather than single-line route distance.*

---

## Responsible GeoAI Audit & Limitations

* **Post-failure NDVI confounding:** Recent 2022–2024 Sentinel-2 NDVI ranks #1 partly due to root-cohesion physics, but also because historical GSI slides stripped slope vegetation prior to imagery acquisition. Pre-event imagery is required for prospective forecasting.
* **Survey accessibility bias:** Median distance to roads is 48.3 m for recorded landslides versus 1,022.7 m for constrained negatives, reflecting easier field reporting along transport corridors. Both the Road-Free ablation (`AUC 0.9007`) and dual-carriageway exposure framing transparently bound this effect.
* **Residual spatial clustering (`Moran's I = +0.2078`):** Remaining localised clustering indicates unmodelled geotechnical controls—such as fractured Murree shale lithology, dip-slope orientation, and active highway widening—that warrant integration of high-resolution lithological maps in future work.

---

## Tech Stack
`Google Earth Engine` · `Python` · `GeoPandas` · `Rasterio` · `XGBoost` · `LightGBM` · `Scikit-Learn` · `PySAL (esda / libpysal)` · `SHAP` · `Folium`
