# LoanTap Credit Risk Assessment

This repository contains a Jupyter notebook that explores loan data and builds a credit-risk model to predict whether a loan applicant is likely to fully repay the loan or default.

## Project Overview

LoanTap is an online lending platform that wants to evaluate the creditworthiness of applicants for personal loans. The notebook focuses on:

- understanding borrower behavior through exploratory data analysis (EDA)
- cleaning and preparing the loan dataset for modeling
- engineering meaningful features
- training a logistic regression model for classification
- evaluating model performance and discussing business trade-offs between precision and recall

## Notebook Objective

The main goal is to build an underwriting layer that can help determine whether a credit line should be extended to a customer while balancing:

- opportunity loss from rejecting creditworthy applicants
- business loss from approving applicants who may default

## What the Notebook Covers

1. Exploratory Data Analysis
   - distribution of loan outcomes
   - relationships between loan status and important features
   - correlation analysis among numerical variables

2. Data Preprocessing
   - dropping irrelevant columns
   - handling missing values
   - treating outliers
   - encoding categorical variables
   - scaling numerical features

3. Feature Engineering
   - creating new derived variables such as credit history length and loan-to-income ratio
   - converting categorical target labels into numeric form

4. Model Building
   - splitting the data into train/test sets
   - training a logistic regression classifier
   - inspecting feature coefficients

5. Model Evaluation
   - accuracy, precision, recall
   - ROC-AUC and precision-recall curves
   - confusion matrix and classification report

## Key Insights from the Analysis

- Higher loan amounts and installment values are strongly associated with higher repayment burden.
- Lower loan grades (such as E, F, and G) show a higher tendency toward default.
- The model indicates that loan grade and sub-grade are important predictors of credit risk.
- The notebook highlights the trade-off between precision and recall, which is critical for lending decisions.

## Required Dependencies

The notebook uses Python libraries such as:

- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- statsmodels

## How to Run

1. Open the notebook file: LoanTap_CreditRisk_Assessment.ipynb
2. Make sure the dataset file named logistic_regression.csv is available in the same folder.
3. Run the cells sequentially to reproduce the analysis and model results.

## File Structure

- LoanTap_CreditRisk_Assessment.ipynb - main analysis notebook
- README.md - project summary and usage guide
- logistic_regression.csv - dataset of LoanTap

## Summary

This notebook provides a practical end-to-end workflow for credit-risk assessment using machine learning, with a focus on both analytical insight and business decision-making.
