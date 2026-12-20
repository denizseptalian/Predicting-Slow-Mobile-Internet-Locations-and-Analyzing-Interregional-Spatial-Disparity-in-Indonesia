# Slow Mobile Internet Prediction and Spatial Disparity in Indonesia

Predicting slow mobile Internet locations and analyzing interregional spatial disparity of download speed in Indonesia, using Ookla Open Data (2023-Q3 to 2026-Q1) and geoBoundaries administrative boundaries.

A reproducible Python workflow that (1) measures how unequal mobile download speeds are across Indonesian regencies and cities, (2) tests whether slow regions are catching up and whether they cluster on the map, and (3) trains a tile-level early-warning model that flags map tiles (about 610 m wide) likely to fall in the slowest 25% next quarter.

## Research questions

1. Does rising mobile Internet speed reduce disparity among regencies and cities?
2. Do slow regions cluster geographically?
3. Can locations that will become slow be identified early from information available in the current quarter?

## Main results (notebook v2)

| Finding | Result |
|---|---|
| Data | 519 regency/city polygons, 420,928 map tiles, 11 quarters |
| Regional median download speed | 29.9 → 45.8 Mbps (+53.3%) |
| Gap between 90th and 10th percentiles | 18.4 → 33.5 Mbps (widening) |
| Between-island share of Theil inequality | 9.30% → 18.25%; about 82% of inequality lies within island groups |
| Beta convergence | coefficient −0.2655 (n = 482, R² = 0.380): initially slow regions grew faster |
| Sigma convergence | slope −0.0089 per quarter, p = 0.051 (not significant at 5%) |
| Spatial autocorrelation | Moran's I = 0.376 (p = 0.001) |
| Early-warning model (24 features) | PR-AUC: tuned LightGBM 0.549, speed-only baseline 0.483, logistic regression 0.548, Random Forest 0.551 |
| Early-warning scenario (tiles not yet slow) | baseline PR-AUC 0.212 → 0.309 (LightGBM) / 0.319 (logistic regression) |

The four best models differ by less than 0.004 PR-AUC, so most of the benefit comes from feature engineering (history, tile condition, neighboring tiles) rather than model complexity.

<p align="center">
  <img src="figures/01_tren_kecepatan.png" width="48%" alt="Download speed trend">
  <img src="figures/02_ketimpangan_theil.png" width="48%" alt="Disparity indices">
</p>
<p align="center">
  <img src="figures/03_klaster_lisa.png" width="48%" alt="LISA clusters">
  <img src="figures/04_kalibrasi_pr.png" width="48%" alt="Calibration and precision-recall curves">
</p>

Figure labels are in Indonesian, as produced by the notebook.

## Repository contents

```
README.md
requirements.txt
notebooks/      analisis_kesenjangan_internet_seluler.ipynb   (full analysis, comments in Indonesian)
data/           derived tile, regency and model tables (see data/README.md)
figures/        result figures used in this README
manuscript/     journal manuscript, Indonesian (Naskah_Jurnal_ID) and English (Manuscript_Journal_EN)
presentation/   pitch deck, Indonesian (Pitch_Deck_ID) and English (Pitch_Deck_EN)
```

The notebook covers: data download and filtering, mapping tiles to regencies/cities, quarterly aggregation, Gini and Theil indices with decomposition, beta and sigma convergence tests, Moran's I and LISA, K-Means clustering, the early-warning model (feature engineering, Optuna tuning, model comparison, ensemble, calibration, feature ablation, prediction horizon, learning curve, regression, bootstrap, SHAP), and a Streamlit dashboard.

## How to run

1. Open the notebook in Google Colab, or locally with Python 3.10+:
   ```bash
   pip install -r requirements.txt
   jupyter notebook notebooks/analisis_kesenjangan_internet_seluler.ipynb
   ```
2. Run the cells from top to bottom. The download cells fetch the Ookla and geoBoundaries data into `data/` (existing files are skipped). The `data/` folder in this repository holds only the derived tables described in `data/README.md`; the raw downloads and the `output/` folder are not included.

## Data and licensing

- **Ookla Open Data** (mobile network): CC BY-NC-SA 4.0, non-commercial use only, attribution required. The raw Ookla files are not copied here; the derived tables in `data/` are shared under the same license (see `data/README.md`).
- **geoBoundaries** ADM2: open boundary data (see the geoBoundaries website for its license).
- The PNG figures in `figures/` are derived from Ookla data and follow the same terms.
- No code license has been chosen yet; add a `LICENSE` file before making the repository public.

## Limitations

- Data come from users who run speed tests, so they do not represent the whole population and omit locations without signal. Operators and network technologies are not distinguished.
- Non-administrative polygons (for example lakes and reservoirs) were not removed, so the polygon count (519) exceeds the official 514 regencies and cities.
- LISA p-values are not corrected for multiple testing; the LISA map is exploratory.
- The final model and its configuration were selected after seeing performance on a single test quarter.
- The 2026-Q2 slow-location forecast in the manuscript comes from the earlier 13-feature model and has not been compared with observed data. Its code is not in this notebook.

## Author

Denisa Septalian Alhamda (NPM 2506020011), Master of Information Technology, UPN "Veteran" Jawa Timur.

## Citation

A manuscript is in preparation. Until it is published, please cite this repository:

> Alhamda, D. S. (2026). *Slow Mobile Internet Prediction and Spatial Disparity in Indonesia* [Source code]. GitHub.
