# Diabetes Disease Risk Prediction

### (Using Machine Learning)

*Machine Learning – Project Based Learning (PBL)*

A Machine Learning project focused on predicting the likelihood of diabetes using patient health parameters and multiple classification algorithms.

## Academic Information

| *Field* | *Details* |
|---|---|
| University | Brainware University |
| Course | BCA (MAWT) |
| Student Name | Swarnali Dhali |
| Student Code | BWU/BCM/24/001 |
| Subject | Machine Learning |
| Project Type | Project Based Learning (PBL) |
| Project Topic | Diabetes Disease Risk Prediction |

## Project Overview

Diabetes is a chronic health condition that affects how the body regulates blood glucose levels.

This project uses Machine Learning techniques to analyze patient health data and predict the likelihood of diabetes based on various medical parameters.

The system trains and compares multiple classification algorithms to identify the most suitable model for diabetes risk prediction.

It also provides an interactive interface where users can enter patient health information and obtain a model-generated prediction.

## Objectives

* Analyze patient health data related to diabetes.
* Perform data cleaning and preprocessing.
* Handle missing and invalid measurement values.
* Train multiple Machine Learning classification models.
* Compare model performance using evaluation metrics.
* Identify the best-performing model.
* Predict diabetes risk through an interactive interface.

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Seaborn
* KaggleHub
* Jupyter Notebook / Kaggle Notebook
* IPyWidgets
* Joblib

## Dataset

*Pima Indians Diabetes Dataset*

Source: [Kaggle – Pima Indians Diabetes Database](https://www.kaggle.com/datasets/sandipkolay/pimadb)

The dataset contains 768 patient records and 9 columns, including 8 medical and demographic input features and one target column (Outcome).

The dataset is downloaded automatically using KaggleHub.

### Dataset Features

* Pregnancies
* Glucose
* Blood Pressure
* Skin Thickness
* Insulin
* BMI
* Diabetes Pedigree Function
* Age
* Outcome (Target Variable)

## Machine Learning Algorithms

This project implements and compares three classification algorithms:

*1. Logistic Regression*

* Maximum iterations: 1000
* StandardScaler for feature scaling
* Median-based missing-value imputation

*2. Random Forest Classifier*

* 200 decision trees
* Balanced class weights
* Random state of 42

*3. Decision Tree Classifier*

* Balanced class weights
* Random state of 42

The best-performing model is selected based on ROC-AUC score.

## Project Workflow

1. Dataset acquisition and loading
2. Data exploration and visualization
3. Data cleaning and preprocessing
4. Handling missing values
5. Training and testing split (80:20)
6. Training multiple classification models
7. Model performance comparison
8. Best model selection using ROC-AUC
9. Classification report generation
10. Confusion matrix visualization
11. ROC curve analysis
12. Interactive diabetes risk prediction
13. Saving the trained model

## Model Evaluation

The models are evaluated using:

* Accuracy
* Precision
* Recall
* F1-Score
* ROC-AUC
* Classification Report
* Confusion Matrix
* ROC Curve

### Model Performance

The following results were obtained during the project execution:

| *Model* | *Accuracy* | *ROC-AUC* |
|---|---:|---:|
| Logistic Regression | 70.78% | 81.30% |
| Random Forest | 74.03% | 81.23% |
| Decision Tree | 71.43% | 66.07% |

*Best Model by ROC-AUC:* Logistic Regression

## Interactive Prediction System

The project includes an interactive prediction form using IPyWidgets.

Users can enter the following details:

* Number of pregnancies
* Glucose level
* Blood pressure
* Skin thickness
* Insulin level
* BMI
* Diabetes Pedigree Function
* Age

The trained model processes the entered values and generates a diabetes risk prediction along with its estimated probability.

Note: This project is developed for educational purposes and does not replace professional medical diagnosis.

## Model Saving

The selected model is saved using Joblib for future use.

*Saved Model:* diabetes_prediction_model.pkl

## How to Run

1. Download or clone this repository.
2. Open diabetes_prediction.ipynb using Kaggle Notebook, Google Colab, or Jupyter Notebook.
3. Install the required dependencies.
4. Execute the notebook cells sequentially.
5. Allow KaggleHub to download the dataset.
6. Explore the model evaluation results and interactive prediction interface.

## Repository Contents

text
Diabetes-Prediction-ML/
│
├── diabetes_prediction.ipynb
└── README.md


---

*Developed by:* Swarnali Dhali  
*Student Code:* BWU/BCM/24/001  
*BCA (MAWT)*  
*Brainware University*

Machine Learning Project Based Learning (PBL)
