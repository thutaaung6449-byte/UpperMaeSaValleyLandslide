# Landslide Susceptibility Mapping Models

This repository contains Jupyter Notebook implementations for landslide susceptibility mapping in the Upper Mae Sa Valley, Chiang Mai, Thailand, integrating 1-m drone-derived LiDAR terrain metrics and field-sampled soil geotechnical properties across four modeling approaches: **AHP**, **FR**, **IV-CNN**, and **Random Forest**.

| Notebook | Model | Description |
| :--- | :--- | :--- |
| `AHP_model.ipynb` | Analytic Hierarchy Process (AHP) | Knowledge-driven multi-criteria weighting and susceptibility mapping. |
| `FR_model.ipynb` | Frequency Ratio (FR) | Bivariate statistical analysis of landslide conditioning factors. |
| `IV_CNN_Model.ipynb` | Information Value – CNN (IV-CNN) | Deep learning hybrid model combining Information Value with a Convolutional Neural Network, including SHAP interpretability analysis. |
| `Random_Forest_Model.ipynb` | Random Forest (RF) | Machine learning ensemble model with monotonic constraints, cross-validation, and susceptibility map generation. |
