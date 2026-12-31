# Exoplanet Classification with XGBoost and SHAP Interpretability

Classification of Kepler Objects of Interest (KOIs) from 10 transit and stellar features, comparing three models and using SHAP values to study how the best one makes decisions.

![Transit method](docs/transit_method_en.png)

## Problem

NASA's Kepler telescope searched for exoplanets using the transit method. Each transit-like signal is a KOI, labeled `CONFIRMED`, `CANDIDATE` or `FALSE POSITIVE`. The cumulative catalog used here has 9,564 KOIs, 2,748 of them confirmed planets.

## Models

- **Logistic Regression:** L2 regularization, standardized features.
- **XGBoost:** native missing-value handling, untransformed features.
- **Neural Network:** MLP with two hidden layers (64, 32), standardized data.

## Experiments

1. Three classes.
2. Binary (`CONFIRMED` vs `FALSE POSITIVE`), with and without class weights.
3. Interpretability: XGBoost SHAP values clustered with K-Means and projected with UMAP.

## Results

Binary classification:

| Model               | F1    | ROC-AUC | PR-AUC |
|---------------------|-------|---------|--------|
| XGBoost             | 0.900 | 0.977   | 0.957  |
| Neural Network      | 0.823 | 0.939   | 0.881  |
| Logistic Regression | 0.756 | 0.888   | 0.768  |

XGBoost correctly classifies 94% of false positives and 91% of confirmed planets.

## Interpretability

The most influential features are `koi_prad`, `koi_model_snr` and `koi_period`.

![SHAP clusters](docs/umap_clusters_en.png)

False-positive clusters match rejection types (eclipsing binaries and non-transit-like signals). Errors are concentrated in the mixed region.

## Data

[NASA Exoplanet Archive](https://exoplanetarchive.ipac.caltech.edu/), KOI cumulative table. The dataset is not included in this repository: download it and place it in `data/`.

## How to run

```bash
pip install -r requirements.txt
jupyter notebook NOTEBOOK_NAME.ipynb
```

## Future work

- Apply the log transform in the neural network.
- Use the analysis on `CANDIDATE` objects to prioritize follow-up.
- Incorporate light curves.

## Poster

![Project poster](docs/poster.png)

## Authors

Francisco Trumper and Lara Royan, Universidad de San Andrés.
