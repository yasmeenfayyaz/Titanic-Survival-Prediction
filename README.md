# Titanic Survival Prediction

This project focuses on building a Machine Learning model to predict passenger survival on the Titanic using the classic Titanic dataset. This is Task 2 of the Machine Learning Internship at Neurofive Solutions.

## Project Steps
1. **Data Preprocessing:** Handled missing values for 'Age' and 'Embarked' columns.
2. **Feature Selection:** Selected relevant features (`Pclass`, `Sex`, `Age`, `SibSp`, `Parch`, `Fare`, `Embarked`).
3. **Categorical Encoding:** Converted categorical columns using One-Hot Encoding (`pd.get_dummies()`).
4. **Model Training:** Split the data into 80% training and 20% testing sets, then trained a **Logistic Regression** model.

## Model Performance
* **Final Accuracy Score:** 81.01%

### Confusion Matrix
```text
[[90 15]
 [19 55]]
Matrix Interpretation:
True Negatives (90): Passengers who unfortunately did not survive and were correctly predicted by the model.

True Positives (55): Passengers who survived and were correctly predicted by the model.

False Positives (15): Passengers who did not survive but were incorrectly predicted as survivors.

False Negatives (19): Passengers who survived but were incorrectly predicted as non-survivors.
