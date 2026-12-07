# Student Performance Prediction System

## Project Overview
The Student Performance Prediction System is a machine learning project that predicts students' examination scores based on various academic, personal, and lifestyle-related factors. The project uses data analysis and regression techniques to identify important factors influencing student performance.

## Objectives
- Analyze factors affecting students' examination scores.
- Perform data cleaning and exploratory data analysis.
- Identify important features influencing exam performance.
- Build and compare multiple machine learning regression models.
- Select the best-performing model for score prediction.

## Dataset
- **Dataset:** Student Performance Factors
- **Records:** 6,607
- **Features:** 19 input features and 1 target variable
- **Target Variable:** `Exam_Score`

The dataset includes factors such as attendance, hours studied, previous scores, tutoring sessions, sleep hours, and other student-related attributes.

## Technologies Used
- Python
- Jupyter Notebook
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Joblib

## Project Workflow
1. Data Loading
2. Data Cleaning and Preprocessing
3. Exploratory Data Analysis (EDA)
4. Feature Selection
5. Train-Test Split
6. Model Training
7. Model Testing and Evaluation
8. Student Performance Prediction
9. Model Saving and Loading

## Machine Learning Models
The following regression algorithms were implemented and evaluated:
- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor

## Model Evaluation

The models were evaluated using Mean Absolute Error (MAE), Mean Squared Error (MSE), Root Mean Squared Error (RMSE), and R-squared (R²).

| Model | MAE | MSE | RMSE | R² |
|---|---:|---:|---:|---:|
| Linear Regression | 0.4524 | 3.2560 | 1.8044 | 0.7696 |
| Decision Tree | 1.7421 | 12.5061 | 3.5364 | 0.1152 |
| Random Forest | 1.0841 | 4.6904 | 2.1657 | 0.6682 |

## Final Model
Linear Regression was selected as the final model because it achieved the lowest MAE and RMSE and the highest R² score among the evaluated models.

## Project Files
- `Student_Performance_Prediction.ipynb` – Jupyter Notebook containing the complete project workflow.
- `StudentPerformanceFactors.csv` – Dataset used for analysis and model training.
- `student_performance_model.pkl` – Trained Linear Regression model.
- `student_preprocessor.pkl` – Saved preprocessing object.
- `Student_Performance_Prediction_Project_Report.docx` – Detailed project report.
- `Student_Performance_Prediction_Presentation.pptx` – Final project presentation covering the workflow, analysis, model evaluation, and results.

## Conclusion
The project demonstrates how machine learning regression techniques can be used to analyze student-related factors and predict examination scores. Among the evaluated models, Linear Regression provided the best performance on the test dataset.

