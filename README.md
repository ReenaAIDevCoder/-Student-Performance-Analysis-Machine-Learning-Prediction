# Student Performance Analysis & Machine Learning Prediction

## 📌 Project Overview

This project performs an end-to-end analysis of student academic performance using Python and Machine Learning.

The project analyzes student-related demographic, educational, and test-preparation factors and develops machine learning models for:

1. **Mathematics Score Prediction** — Regression
2. **Student Performance Category Prediction** — Classification

The complete workflow is implemented in a Jupyter Notebook, starting from data exploration and visualization to model training, evaluation, hyperparameter tuning, cross-validation, and model persistence.

---

## 🎯 Objectives

* Analyze factors associated with student academic performance.
* Perform exploratory data analysis (EDA).
* Visualize relationships between student characteristics and scores.
* Engineer useful features from the available data.
* Predict students' mathematics scores using regression models.
* Classify students into different performance categories.
* Compare multiple machine learning algorithms.
* Optimize the selected model using hyperparameter tuning.
* Evaluate model stability using cross-validation.
* Save trained models for future use.

---

## 📂 Dataset

The project uses the **Students Performance** dataset containing information about students' demographic and educational characteristics.

### Dataset Size

* **1000 student records**
* **8 original features**

### Features

| Feature                       | Description                                          |
| ----------------------------- | ---------------------------------------------------- |
| `gender`                      | Student gender                                       |
| `race/ethnicity`              | Student race/ethnicity group                         |
| `parental level of education` | Parent's highest education level                     |
| `lunch`                       | Type of lunch received                               |
| `test preparation course`     | Whether the student completed the preparation course |
| `math score`                  | Mathematics score                                    |
| `reading score`               | Reading score                                        |
| `writing score`               | Writing score                                        |

Additional features were created during the analysis, including:

* `average score`
* `performance`

---

## 🔬 Project Workflow

```text
Dataset
   ↓
Data Loading
   ↓
Data Understanding
   ↓
Data Quality Checks
   ↓
Exploratory Data Analysis
   ↓
Data Visualization
   ↓
Feature Engineering
   ↓
Statistical & Correlation Analysis
   ↓
Regression
   ↓
Hyperparameter Tuning
   ↓
Cross Validation
   ↓
Classification
   ↓
Model Evaluation
   ↓
Best Model Selection
   ↓
Model Persistence
   ↓
Final Insights & Conclusion
```

---

# 📊 Exploratory Data Analysis

The project performs analysis of:

* Gender distribution
* Race/ethnicity
* Parental education
* Lunch type
* Test preparation course
* Mathematics scores
* Reading scores
* Writing scores
* Average student scores
* Performance categories

### Visualizations

The notebook includes:

* Count plots
* Bar charts
* Histograms
* Distribution plots
* Box plots
* Scatter plots
* Correlation heatmap

---

# 🤖 Machine Learning — Regression

## Target Variable

```text
math score
```

### Features Used

* Gender
* Race/ethnicity
* Parental level of education
* Lunch
* Test preparation course
* Reading score
* Writing score

Categorical variables were encoded using **One-Hot Encoding**.

### Models Implemented

* Linear Regression
* Decision Tree Regressor
* Random Forest Regressor
* Gradient Boosting Regressor

### Evaluation Metrics

* Mean Absolute Error (MAE)
* Mean Squared Error (MSE)
* Root Mean Squared Error (RMSE)
* R² Score

The models were compared using their evaluation metrics, with lower RMSE and higher R² indicating better performance.

---

# ⚙️ Hyperparameter Tuning

Hyperparameter optimization was performed using:

```text
GridSearchCV
```

The Random Forest regression model was tuned using parameters such as:

* Number of estimators
* Maximum tree depth
* Minimum samples required for splitting
* Minimum samples required at a leaf

The tuned model was subsequently evaluated on the test set.

---

# 🧪 Cross Validation

**5-fold cross-validation** was used to evaluate the stability of the tuned regression model.

Cross-validation helps determine whether the model's performance is consistent across different subsets of the dataset.

---

# 🧠 Machine Learning — Classification

A separate classification task was developed to categorize students based on their average academic performance.

### Performance Categories

```text
Excellent
Good
Average
Needs Improvement
```

### Classification Models

* Logistic Regression
* Decision Tree Classifier
* Random Forest Classifier

### Evaluation Metrics

* Accuracy
* Precision
* Recall
* F1 Score
* Confusion Matrix

The best classification model was selected based on its evaluation performance.

---

# 🔍 Feature Importance

Feature importance analysis was performed using the Random Forest regression model to identify the features that contribute most to mathematics score predictions.

This provides additional interpretability and helps understand which variables are most useful for prediction.

---

# 💾 Saved Models

The project saves trained machine learning models using `joblib`.

```text
student_math_score_model.pkl
student_math_score_best_model.pkl
student_performance_classifier.pkl
```

These saved models can be loaded later without retraining the algorithms.

---

# 🛠️ Technologies Used

### Programming Language

* Python

### Data Analysis

* Pandas
* NumPy

### Data Visualization

* Matplotlib
* Seaborn

### Machine Learning

* Scikit-learn

### Model Persistence

* Joblib

### Development Environment

* Jupyter Notebook

---

# 📁 Project Structure

```text
Student-Performance-Analysis/
│
├── StudentsPerformance.csv
│
├── Student_Performance_Analysis.ipynb
│
├── student_math_score_model.pkl
│
├── student_math_score_best_model.pkl
│
└── student_performance_classifier.pkl
```

---

# 📈 Key Insights

The analysis indicates that student performance varies across demographic and educational factors.

Important observations include:

* Reading and writing scores have a strong relationship with mathematics performance.
* Test preparation status is associated with differences in student performance.
* Parental education level is associated with differences in average scores.
* Lunch type shows differences in average academic performance.
* Multiple machine learning algorithms can be used to model student mathematics performance.
* Hyperparameter tuning and cross-validation help improve and validate model performance.
* Classification models can be used to categorize students into different performance levels.

> **Note:** These observations represent relationships in the dataset and should not be interpreted as causal relationships.

---

# ⚠️ Limitations

* The dataset contains a limited number of student records.
* The dataset represents a specific educational population and may not generalize to all schools or regions.
* Important factors such as attendance, study hours, previous academic performance, teacher quality, and school resources are not available.
* Model performance depends on the quality and distribution of the available data.
* Observational relationships do not necessarily imply causation.

---

# 🚀 Future Improvements

Possible future improvements include:

* Collecting a larger and more diverse dataset.
* Adding attendance and study-hour information.
* Including previous academic performance.
* Adding socioeconomic and school-related features.
* Testing additional machine learning algorithms.
* Applying advanced hyperparameter optimization techniques.
* Using SHAP for model explainability.
* Developing an interactive Streamlit application.
* Creating an interactive student analytics dashboard.
* Monitoring model performance on new student data.

---

# 💡 Learning Outcomes

Through this project, the following practical skills were developed:

* Data preprocessing
* Exploratory Data Analysis
* Data visualization
* Feature engineering
* Categorical encoding
* Regression
* Classification
* Model evaluation
* Hyperparameter tuning
* Cross-validation
* Feature importance analysis
* Model persistence using Joblib
* End-to-end machine learning workflow

---

# 👩‍💻 Author

**Reena Shah**

B.Tech — Artificial Intelligence & Data Science

---

## ⭐ Conclusion

This project demonstrates an end-to-end machine learning workflow for analyzing and predicting student academic performance. It combines exploratory analysis, visualization, regression, classification, model optimization, evaluation, and model persistence into a single practical Data Science project.
