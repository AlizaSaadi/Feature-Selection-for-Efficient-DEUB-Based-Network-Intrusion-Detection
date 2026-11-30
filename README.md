# Feature Selection for Efficient DEUB-Based Network Intrusion Detection

[![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logoColor=white&logo=python)](https://www.python.org/)
[![Jupyter Notebook](https://img.shields.io/badge/Jupyter-F37626?style=flat&logoColor=white&logo=jupyter)](https://jupyter.org/)
[![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logoColor=white&logo=numpy)](https://numpy.org/)
[![pandas](https://img.shields.io/badge/pandas-150458?style=flat&logoColor=white&logo=pandas)](https://pandas.pydata.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logoColor=white&logo=scikitlearn)](https://scikit-learn.org/)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat&logoColor=white)](https://matplotlib.org/)

Research code accompanying the paper **"Feature Selection for Efficient DEUB-Based Network Intrusion Detection"** (Aaleen Zainab, Aliza Saadi, Vanya Shafiq, Nabeelah Maryam).

Network Intrusion Detection Systems (NIDS) built on the **Dynamic Ensemble Undersampling Boosting (DEUB)** method reach F1-scores of 0.99+ on imbalanced traffic data, but training on the full high-dimensional flow dataset makes models large, slow to train, and memory-hungry — a problem for deployment on resource-constrained networks. This project tests whether adding a **Random-Forest-based feature selection step** ahead of DEUB can shrink that cost without hurting detection quality: a "base" pipeline (all 71 flow features) is compared against an "improved" pipeline (top-30 features by RF + permutation importance) across five classifiers.

## How it works

```mermaid
flowchart TD
    A[Flow dataset<br/>27,345 rows x 71 features<br/>BENIGN vs DDoS] --> B[Preprocessing<br/>clean columns, binary labels]
    B --> C[Stratified 70/30 split<br/>train / test]
    C --> D[Base pipeline<br/>all features]
    C --> E[RandomForest importance<br/>+ permutation importance]
    E --> F[Improved pipeline<br/>top-30 features]
    D --> G[Train 5 classifiers<br/>Decision Tree, Random Forest,<br/>KNN, Gradient Boosting,<br/>Logistic Regression]
    F --> G
    G --> H[Evaluate: Accuracy, Precision,<br/>Recall, F1, AUC-ROC]
    G --> I[Measure cost: train time,<br/>inference time, peak memory,<br/>model size]
    H --> J[Final comparison:<br/>base vs improved]
    I --> J
```

## Results

Selecting the top 30 features cut average training time by **44.0%** and model size by **53.2%**, while the best models kept F1-scores at **0.9984 or higher**.

| Algorithm | Mode | Accuracy | Precision | Recall | F1-Score |
|---|---|---|---|---|---|
| Decision Tree | base | 0.9991 | 0.9987 | 0.9982 | 0.9984 |
| Decision Tree | improved | 0.9989 | 0.9987 | 0.9973 | 0.9980 |
| Gradient Boosting | base | 0.9993 | 0.9987 | 0.9987 | 0.9987 |
| Gradient Boosting | improved | 0.9995 | 1.0000 | 0.9982 | 0.9991 |
| KNN | base | 0.9946 | 0.9855 | 0.9951 | 0.9903 |
| KNN | improved | 0.9927 | 0.9803 | 0.9934 | 0.9868 |
| Logistic Regression | base | 0.9881 | 0.9869 | 0.9694 | 0.9781 |
| Logistic Regression | improved | 0.9800 | 0.9943 | 0.9327 | 0.9625 |
| Random Forest | base | 0.9995 | 1.0000 | 0.9982 | 0.9991 |
| Random Forest | improved | 0.9991 | 1.0000 | 0.9969 | 0.9984 |

Random Forest and Gradient Boosting hold up best under feature reduction — Gradient Boosting's F1 even ticks up slightly (+0.0004), while Random Forest dips by only 0.0007.

## Tech stack

- Python, pandas, numpy
- scikit-learn (models, `train_test_split`, `permutation_importance`, metrics)
- joblib (model serialization), psutil / tracemalloc (resource profiling)
- matplotlib (training-time comparison plot)

## Repository contents

```
.
├── Implementation.ipynb    # full experiment: preprocessing, base vs improved pipelines, evaluation
├── Research Paper.pdf      # accompanying paper with methodology and full results
└── LICENSE
```

## Usage

1. Install dependencies:
   ```
   pip install pandas numpy scikit-learn joblib psutil matplotlib
   ```
2. Place a preprocessed CICIDS-style flow dataset as `preprocessed_combine.csv` (or `combine.csv`) in the repo root, with a `Label` column.
3. Run `Implementation.ipynb` top to bottom. It will:
   - split the data and cache `train_data_for_experiments.csv` / `test_data_for_experiments.csv`
   - train the base and improved pipelines for all five classifiers
   - write `results_iteration02.csv`, `results_iteration04.csv`, `combined_results.csv`, `final_results_summary.csv`, and `training_time_comparison.png`

## License

MIT — see [LICENSE](LICENSE).
