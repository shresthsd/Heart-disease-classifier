# Heart Disease Classification Project

This repository contains an end-to-end machine learning project to predict whether or not a patient has heart disease based on clinical attributes.

## Dataset
The project uses the **UCI Heart Disease Dataset** (specifically the Cleveland clinic data). 
- The dataset file is saved as `heart-disease.csv`.
- Features include patient attributes such as age, sex, chest pain type (`cp`), resting blood pressure (`trestbps`), serum cholesterol (`chol`), fasting blood sugar (`fbs`), maximum heart rate achieved (`thalach`), and more.
- The target variable is `target` (1 = heart disease, 0 = no heart disease).

## Objective
The goal is to build a machine learning model capable of predicting heart disease with high accuracy (target: 95% accuracy during proof of concept).

## Models Used
The project implements and compares three classification models from Scikit-Learn:
1. **Logistic Regression**
2. **K-Nearest Neighbors (KNN)**
3. **Random Forest Classifier**

## Setup and Usage
1. Make sure you have the required Python libraries installed:
   ```bash
   pip install numpy pandas matplotlib seaborn scikit-learn
   ```
2. Run the Jupyter Notebook:
   ```bash
   jupyter notebook end-to-end-heart-disease-classification.ipynb
   ```
