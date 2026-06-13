# Assignment 2: Regression and Classification Modeling on World Bank Inflation Data

Parham Moshashaei 402111389

This project applies regression and classification models to the World Bank inflation dataset:

`API_FP.CPI.TOTL.ZG_DS2_en_csv_v2_287.csv`

It turns one real-world economic dataset into three supervised learning tasks:

- **Regression**: predict the exact inflation rate
- **Binary classification**: predict whether inflation is high
- **Multiclass classification**: predict one of four inflation regimes

## Dataset

The original World Bank file is in wide country-by-year format.  
The notebook reshapes it into long format and creates time-based features such as:

- lagged inflation values
- rolling mean and rolling standard deviation
- short-term trend
- year and decade

Hyperinflation values above $100$ percent are excluded.

## Models Used

### Regression

- Linear Regression
- Ridge Regression
- LASSO Regression
- Kernel Ridge Regression

### Binary Classification

- Logistic Regression
- Linear SVM
- Kernel SVM
- KNN
- Decision Tree
- Random Forest

### Multiclass Classification

- One-vs-Rest Logistic Regression
- Multinomial Logistic Regression
- Multiclass SVM
- KNN
- Decision Tree
- AdaBoost
- XGBoost
- LightGBM
- CatBoost

## Evaluation Metrics

### Regression

- MSE
- MAE
- MAPE
- $R^2$

Main metric: **MAE**

### Binary Classification

- Accuracy
- Precision
- Recall
- F1-score
- AUC
- Confusion matrix
- ROC curve
- Precision-Recall curve

Main metric: **F1-score**

### Multiclass Classification

- Accuracy
- Precision / Recall / F1
- Macro F1
- Micro F1
- Weighted F1
- Log loss

Main metric: **Macro F1**

## Plots Included

- Inflation distribution plots
- Class balance plots
- Actual vs predicted regression plot
- Residual plots
- Confusion matrices
- ROC and Precision-Recall curves
- PCA-based decision boundary plots
- Misclassification plots
- Calibration curves
- Feature importance plots

## Notebook Structure

1. Import libraries
2. Load the dataset
3. Inspect columns
4. Reshape to long format
5. Exploratory analysis
6. Feature engineering
7. Create classification targets
8. Train-test split
9. Preprocessing
10. Regression models
11. Binary classification models
12. Multiclass classification models
13. Visualizations
14. Discussion and conclusion

## Requirements

Typical dependencies:

- numpy
- pandas
- matplotlib
- seaborn
- scikit-learn
- xgboost
- lightgbm
- catboost

## How to Run

1. Put the CSV file in the same folder as the notebook.
2. Open the notebook in Jupyter.
3. Run cells from top to bottom.
4. If optional libraries are missing, the notebook will still run with the available ones.

## Notes

- The split is time-based:
  - training: years before 2015
  - testing: years from 2015 onward
- The notebook avoids using future information when predicting past values.
- Metrics and plots are chosen to match the structure of inflation data and the class imbalance problem.

## Author

Prepared for Assignment 2 on regression and classification modeling.
