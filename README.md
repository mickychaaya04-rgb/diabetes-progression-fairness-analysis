Predicting Diabetes Progression and Auditing Demographic Fairness Using Machine Learning

Author: Mickeala Chaaya
Completed: December 2026

Project Overview

This project investigates the predictive performance and demographic fairness of machine learning models using a publicly available diabetes dataset containing 442 patient records.

The study was motivated by an interest in equitable healthcare AI and the importance of evaluating algorithmic performance across different patient populations.

Methodology

Data exploration and preprocessing using Python.

Development of Logistic Regression and Random Forest models.

Evaluation using classification metrics and ROC-AUC.

Five-fold cross-validation.

Subgroup performance analysis across age and sex.

Bootstrap confidence intervals to quantify statistical uncertainty.

Key Findings

Performance metric

Logistic Regression

Random Forest

Test accuracy

76.4%

74.2%

Test ROC-AUC

0.839

0.810

Mean cross-validation ROC-AUC

0.833

0.774

Sex-related false negative rate gap

19.4 pp

29.7 pp

Age-related false negative rate gap

20.0 pp

20.0 pp

Both models demonstrated a false negative rate of 40% among patients under 50, compared with 20% among patients aged 50 and over.

These exploratory findings highlight the importance of demographic fairness assessments alongside conventional predictive performance metrics. However, limited subgroup sample sizes and wide confidence intervals prevent definitive conclusions regarding systematic algorithmic bias.

Technologies Used

Python

pandas

NumPy

scikit-learn

Matplotlib

Google Colaboratory

Jupyter Notebook

Reproducing the Analysis

Open Diabetes_Progression_Fairness_Analysis.ipynb in Google Colaboratory or Jupyter Notebook and execute all cells sequentially.

The dataset is loaded directly through scikit-learn, requiring no external dataset download.

Dataset

The publicly available scikit-learn Diabetes dataset contains ten baseline variables and a quantitative measure of disease progression after one year.

Dataset documentation: https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_diabetes.html

AI Use Declaration

Generative AI (ChatGPT) was used to support technical learning and help with correct documentation. The author executed the analyses, coding, reviewed the computational outputs and takes responsibility for the final project and its interpretation.

Limitations and Intended Use

This is an exploratory educational project. The binary classification threshold is based on the training dataset's median disease progression outcome rather than a clinically validated threshold.

The models are not intended for clinical deployment or patient-le
