# clasificacion-exoplanetas-kepler

Exoplanet Classification with XGBoost and SHAP Interpretability

Classification of Kepler Objects of Interest (KOIs) from 10 transit and stellar features, comparing three models and using SHAP values to study how the best one makes decisions.

Transit method

Problem

NASA's Kepler telescope searched for exoplanets using the transit method. Each transit-like signal is a KOI, labeled CONFIRMED, CANDIDATE or FALSE POSITIVE. The cumulative catalog used here has 9,564 KOIs, 2,748 of them confirmed planets.

Models
Logistic Regression: L2 regularization, standardized features.
XGBoost: native missing-value handling, untransformed features.
Neural Network: MLP with two hidden layers (64, 32), standardized data.
Experiments
Three classes.
Binary (CONFIRMED vs FALSE POSITIVE), with and without class weights.
Interpretability: XGBoost SHAP values clustered with K-Means and projected with UMAP.
