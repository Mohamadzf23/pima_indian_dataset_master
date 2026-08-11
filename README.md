# Diabetes Prediction Using Machine Learning

This project predicts whether a patient has diabetes using supervised machine learning on the Pima Indians Diabetes dataset.

## Project Overview

The notebook performs data inspection, basic cleaning, exploratory analysis, model training, and performance comparison across four classification models:

- Logistic Regression
- Decision Tree
- Random Forest
- K-Nearest Neighbors (KNN)

The models are evaluated using:

- Accuracy
- F1-Score
- Confusion Matrix

## Dataset

The project uses a medical dataset with 768 samples and 9 columns:

- Pregnancies
- Glucose
- BloodPressure
- SkinThickness
- Insulin
- BMI
- DiabetesPedigreeFunction
- Age
- Outcome

The target variable is `Outcome`, where:

- `0` means no diabetes
- `1` means diabetes

## Data Preprocessing

The notebook checks for invalid zero values in the following features:

- Glucose
- Insulin
- SkinThickness
- BloodPressure
- BMI

These zero values are replaced with the median of the non-zero values:

- Glucose: 117.0
- Insulin: 125.0
- SkinThickness: 29.0
- BloodPressure: 72.0
- BMI: 32.3

After replacement, the notebook confirms that these invalid zero values are removed.

## Models Used

The following classification models are trained and compared:

- Logistic Regression
- Decision Tree
- Random Forest
- KNN with `n_neighbors=10`

## Evaluation Results

Final test-set results reported in the notebook:

| Model | Accuracy | F1-Score |
|---|---:|---:|
| Logistic Regression | 0.753247 | 0.641509 |
| Decision Tree | 0.720779 | 0.619469 |
| Random Forest | 0.746753 | 0.654867 |
| KNN | 0.740260 | 0.622642 |

Random Forest confusion matrix:
`[[78, 21], [18, 37]]`

KNN confusion matrix:
`[[81, 18], [22, 33]]`

## Visualizations

The notebook includes:

- Correlation analysis
- Confusion matrix heatmaps for Random Forest and KNN
- Accuracy comparison bar chart
- F1-score comparison bar chart

## Key Findings

- Logistic Regression achieved the highest accuracy in the final comparison table.
- Random Forest achieved the highest F1-score.
- The performance gap among the four models is relatively small.
- Median imputation for invalid zero values was used before model training.

## Libraries Used

- NumPy
- Pandas
- Matplotlib
- Seaborn
- scikit-learn

## Conclusion

This project demonstrates a complete binary classification workflow for diabetes prediction, including data cleaning, exploratory analysis, model training, and model comparison. Among the tested models, Logistic Regression produced the best accuracy, while Random Forest produced the best F1-score.
