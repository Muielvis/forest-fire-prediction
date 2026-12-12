# Forest Fire Prediction & Analysis

A data science and machine learning project focused on analyzing meteorological and environmental factors to predict forest fire occurrences and burned area severity.

---

## 📋 Project Overview

This repository contains an end-to-end exploratory data analysis (EDA), statistical modeling, and machine learning workflow built around the classic **Forest Fires** dataset. The project investigates relationships between weather conditions, spatial coordinates, Fire Weather Index (FWI) components, and burned area, evaluating both regression and classification approaches.

### Key Objectives
* **Exploratory Data Analysis & Diagnostics:** Assess feature distributions, skewness, and multicollinearity using Variance Inflation Factor (VIF) analysis.
* **Regression Modeling:** Predict burned area using Ordinary Least Squares (OLS) and compare baseline performance against regularized regression models (Ridge, Lasso, ElasticNet).
* **Classification Modeling:** Frame fire severity/occurrence as a classification problem and evaluate predictive performance across standard classification metrics.

---

## 📁 Repository Structure

| File | Description |
| :--- | :--- |
| `forest_fires.ipynb` | Main Jupyter Notebook containing data cleaning, EDA, statistical tests, model training, and visualizations. |
| `forestfires.csv` | Raw dataset containing spatial, temporal, meteorological, and FWI variables. |
| `forestfires.names` | Dataset documentation detailing attribute definitions, background, and citation info. |
| `Summary.csv` | Summary statistics of the dataset features. |
| `forest_fires_vif.csv` | Variance Inflation Factor (VIF) results used to detect multicollinearity among predictors. |
| `forest_fires_ols_model_comparison.csv` | Performance comparison across different OLS regression model specifications. |
| `forest_fires_regularization_test_results.csv` | Evaluation results comparing regularized regression models (e.g., Ridge, Lasso). |
| `forest_fires_classification_metrics.csv` | Evaluation metrics (e.g., Accuracy, Precision, Recall, F1-Score, ROC-AUC) for classification models. |

---

## 📊 Dataset Features

The dataset (`forestfires.csv`) includes 13 attributes:
* **Spatial & Temporal:** `X`, `Y` (spatial coordinates within Montesinho park map), `month`, `day`
* **Fire Weather Index (FWI) System:** `FFMC`, `DMC`, `DC`, `ISI`
* **Meteorological:** `temp` (temperature in °C), `RH` (relative humidity in %), `wind` (wind speed in km/h), `rain` (outside rain in mm/m²)
* **Target Variable:** `area` (burned area of the forest in hectares)

---

## 🛠️ Technologies & Libraries

* **Language:** Python 3
* **Environment:** Jupyter Notebook
* **Data Manipulation:** `pandas`, `numpy`
* **Visualization:** `matplotlib`, `seaborn`
* **Statistical Analysis & ML:** `statsmodels`, `scikit-learn`

---

## 🚀 Getting Started

### 1. Clone the Repository
```bash
git clone https://github.com
cd forest-fire-prediction
```

### 2. Install Dependencies
Ensure you have Python installed, then install the required packages:
```bash
pip install pandas numpy matplotlib seaborn scikit-learn statsmodels jupyter
```

### 3. Run the Notebook
Launch Jupyter Notebook and open `forest_fires.ipynb`:
```bash
jupyter notebook forest_fires.ipynb
```

---

## 📈 Key Outputs & Artifacts

All exported `.csv` files in the root directory serve as reproducible audit logs of the modeling pipeline:
* **Multicollinearity Check:** Review `forest_fires_vif.csv` to inspect feature variance inflation prior to linear modeling.
* **Regression Benchmarks:** Inspect `forest_fires_ols_model_comparison.csv` and `forest_fires_regularization_test_results.csv` to see how feature transformations and regularization impact error metrics ($R^2$, RMSE, MAE).
* **Classification Performance:** Check `forest_fires_classification_metrics.csv` for threshold-based fire detection results.

---

## 👤 Author

**Elvis Munyao**  
GitHub: [@Muielvis](https://github.com/Muielvis)
