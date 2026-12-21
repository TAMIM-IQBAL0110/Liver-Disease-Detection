

# Liver Disease Detection Using Machine Learning

## Overview

This project explores machine learning approaches for predicting liver disease using clinical and biochemical attributes from the **Indian Liver Patient Dataset (ILPD)**.

The primary objective is to develop and evaluate multiple classification models, investigate the impact of data preprocessing and class imbalance, and compare predictive performance using comprehensive evaluation metrics.

The project includes exploratory data analysis, feature preprocessing, class balancing, model training, hyperparameter optimization, and performance evaluation.

## Repository

**GitHub:** [Liver-Disease-Detection](https://github.com/TAMIM-IQBAL0110/Liver-Disease-Detection)

## Dataset

**Indian Liver Patient Dataset (ILPD)**

- Initial records: 583
- Missing values: 4
- Duplicate records: 13
- Records after cleaning: 566
- Input features: 10
- Target: Binary classification

### Features

| Feature                    | Description                |
| -------------------------- | -------------------------- |
| Age                        | Patient's age              |
| Gender                     | Patient's gender           |
| Total Bilirubin            | Total bilirubin level      |
| Direct Bilirubin           | Direct bilirubin level     |
| Alkaline Phosphotase       | Alkaline phosphatase level |
| Alamine Aminotransferase   | ALT level                  |
| Aspartate Aminotransferase | AST level                  |
| Total Proteins             | Total protein level        |
| Albumin                    | Albumin level              |
| Albumin and Globulin Ratio | A/G ratio                  |

**Target Classes:**

- `1` – Liver Patient
- `0` – Non-Liver Patient

## Methodology

### 1. Exploratory Data Analysis

- Dataset inspection and statistical analysis.
- Missing-value and duplicate detection.
- Feature distribution analysis.
- Visualization of numerical attributes.

### 2. Data Preprocessing

- Removal of duplicate records.
- Handling missing values.
- Gender encoding.
- Target label mapping.
- Log transformation of selected skewed features.
- Min-Max feature scaling.

### 3. Handling Class Imbalance

SMOTE (Synthetic Minority Over-sampling Technique) is incorporated into the machine learning pipeline to address class imbalance during model training.

### 4. Machine Learning Models

The following classification algorithms are investigated:

| Category          | Algorithms                                |
| ----------------- | ----------------------------------------- |
| Linear            | Logistic Regression                       |
| Tree-based        | Decision Tree, Random Forest, Extra Trees |
| Boosting          | AdaBoost, Gradient Boosting               |
| Advanced Boosting | XGBoost, LightGBM, CatBoost               |
| Kernel-based      | Support Vector Machine (SVM)              |

### 5. Hyperparameter Optimization

- Hyperparameter search using randomized parameter sampling.
- Decision threshold optimization.
- Cross-validation-based model selection.
- Nested cross-validation experiments for performance assessment.

### 6. Model Evaluation

Models are evaluated using multiple performance metrics:

- Accuracy
- Precision
- Recall (Sensitivity)
- Specificity
- F1-score
- ROC-AUC
- Precision-Recall AUC
- Matthews Correlation Coefficient (MCC)
- Confusion Matrix

Special attention is given to recall and specificity to investigate the trade-off between identifying liver patients and correctly identifying non-liver patients.

## Experimental Results

The following table presents a test-set comparison from one of the notebook's evaluated experiments.

| Model               | Accuracy | Precision | Recall | F1-score | ROC-AUC |
| ------------------- | -------: | --------: | -----: | -------: | ------: |
| Decision Tree       |   73.68% |    82.28% | 80.25% |   81.25% |  0.6891 |
| Logistic Regression |   75.44% |    93.44% | 70.37% |   80.28% |  0.8242 |
| SVM (RBF)           |   73.68% |    91.80% | 69.14% |   78.87% |  0.8223 |
| Gradient Boosting   |   72.81% |    91.67% | 67.90% |   78.01% |  0.8083 |
| AdaBoost            |   72.81% |    91.67% | 67.90% |   78.01% |  0.7935 |
| Random Forest       |   71.05% |    90.00% | 66.67% |   76.60% |  0.8217 |
| XGBoost             |   70.18% |    97.96% | 59.26% |   73.85% |  0.8313 |
| LightGBM            |   70.18% |   100.00% | 58.02% |   73.44% |  0.8107 |
| CatBoost            |   68.42% |    95.92% | 58.02% |   72.31% |  0.8436 |
| Extra Trees         |   66.67% |    89.09% | 60.49% |   72.06% |  0.7883 |

*Note: Results represent a particular experimental configuration and may differ across preprocessing, feature-selection, and validation experiments.*

## ROC Curve

The repository includes a ROC curve visualization:

[**View ROC Curve (PDF)**](ieee_fig_roc_curves.pdf)

## Technologies Used

- **Programming Language:** Python
- **Data Processing:** Pandas, NumPy
- **Data Visualization:** Matplotlib
- **Machine Learning:** Scikit-learn
- **Class Imbalance:** Imbalanced-learn (SMOTE)
- **Gradient Boosting:** XGBoost, LightGBM, CatBoost
- **Development Environment:** Jupyter Notebook

## Project Structure

```text
Liver-Disease-Detection/
│
├── ILPD.csv
├── model.ipynb
├── ieee_fig_roc_curves.pdf
└── README.md
```

## Installation and Usage

### 1. Clone the Repository

```bash
git clone https://github.com/TAMIM-IQBAL0110/Liver-Disease-Detection.git
cd Liver-Disease-Detection
```

### 2. Install Dependencies

```bash
pip install numpy pandas matplotlib scikit-learn imbalanced-learn xgboost lightgbm catboost scipy jupyter
```

### 3. Run the Notebook

```bash
jupyter notebook model.ipynb
```

Execute the notebook cells sequentially to reproduce the experiments.

Make sure `ILPD.csv` is available in the repository directory.

## Future Improvements

- Investigate more robust feature-selection techniques.
- Improve sensitivity and specificity through threshold optimization.
- Explore ensemble and hybrid learning approaches.
- Perform external validation using independent datasets.
- Investigate model interpretability using SHAP.
- Evaluate generalization across different clinical datasets.

## Disclaimer

This project is intended for educational and research purposes only. It is not a clinically validated diagnostic system and should not be used as a substitute for professional medical assessment.

## Author

**MD. Tamim Iqbal**

- GitHub: [TAMIM-IQBAL0110](https://github.com/TAMIM-IQBAL0110)




