# Global Vaccine Supply Chain & Life Expectancy Prediction

**Course:** MIS444 — Predictive Analytics in Business | **Student ID:** 22204104  
**Dataset:** [Life Expectancy (WHO) — Kaggle](https://www.kaggle.com/datasets/kumarajarshi/life-expectancy-who) (`data/Life_Expectancy_Data.csv`, 2,938 rows × 22 columns)

---

## Project Files

- [MIS444_project_22204104.ipynb](MIS444_project_22204104.ipynb) — Self-contained Jupyter Notebook (34 cells, 8 charts, 0 errors)
- `data/Life_Expectancy_Data.csv` — WHO dataset (includes 16 years of Bangladesh records, `3.97%` missing data, `0.00%` duplicates)

## Model Performance (`80/20` Split — `586` Test Records, 5 Selected Features)

| Regression Model | Train $R^2$ | Test $R^2$ | MAE (yrs) | MAPE | RMSE (yrs) |
|---|---:|---:|---:|---:|---:|
| **Random Forest (Tuned)** | 99.43% | **96.44%** | **1.12** | **1.68%** | **1.76** |
| Random Forest (Before Tuning) | 97.38% | 95.45% | 1.39 | 2.07% | 1.98 |
| Decision Tree (Tuned) | 97.31% | 93.86% | 1.55 | 2.30% | 2.30 |
| Decision Tree (Before Tuning) | 100.00% | 92.55% | 1.46 | 2.18% | 2.54 |
| Neural Network (`MLPRegressor`, Tuned) | 93.68% | 92.39% | 1.78 | 2.69% | 2.57 |
| Neural Network (`MLPRegressor`, Before Tuning) | 92.96% | 92.15% | 1.80 | 2.72% | 2.61 |
| Linear Regression (Baseline) | 75.08% | 74.98% | 3.36 | 5.17% | 4.65 |

### `GridSearchCV` Improvement (5-Fold CV on `X_train_selected`)
- **Decision Tree:** `92.55%` → **`93.86%`** (**`+1.32 pp`**)
- **Random Forest:** `95.45%` → **`96.44%`** (**`+0.99 pp`**)
- **Neural Network (MLP):** `92.15%` → **`92.39%`** (**`+0.24 pp`**)
- **5-Fold Cross-Validation (`Random Forest Tuned`):** $R^2 = 95.43\% \pm 0.46\%$.
- **Bonus Appendix — Binary Classification (`Longevity Target >= 70 yrs`):** `Neural Network (MLPClassifier)` achieved **`95.22%` Accuracy** and **`98.73%` ROC-AUC**.
