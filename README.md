# Hospital Cost Prediction

## Overview

This project aims to predict hospital costs using various regression techniques and feature engineering methods. The goal is to analyze patient and hospital data to build models that can accurately estimate the cost of treatment, helping hospitals optimize resource allocation and improve financial planning.

## Problem Statement

Given a dataset containing patient demographics, medical history, treatment details, and hospital information, the task is to develop predictive models for hospital costs. The project involves:

- Data preprocessing and feature engineering
- Implementing Linear, Lasso, and Ridge Regression models
- Evaluating model performance using cross-validation
- Comparing model outputs and weights

## Project Structure

- `feature_engineering.py`: Scripts for data cleaning and feature creation
- `LinearRegression.py`: Implementation of Linear Regression
- `LassoRegression.py`: Implementation of Lasso Regression
- `RidgeRegression.py`: Implementation of Ridge Regression
- `CrossValidation.py`: Cross-validation routines for model evaluation
- `Part_a.py`, `Part_b.py`, `Part_c.py`: Main scripts for different parts of the assignment
- `verify_part_a.py`, `verify_part_b.py`: Verification scripts for model outputs
- `model_outputfile_a.txt`, `model_outputfile_b.txt`: Model predictions
- `model_weightfile_a.txt`, `model_weightfile_b.txt`: Model weights
- `problemStatement.pdf`: Detailed problem statement

## How to Run

1. Ensure all dependencies are installed (see below).
2. Run the main scripts (`Part_a.py`, `Part_b.py`, `Part_c.py`) to execute different parts of the solution.
3. Use the verification scripts to check model outputs.

## Dependencies

- Python 3.x
- NumPy
- Pandas
- scikit-learn

Install dependencies using:

```powershell
pip install numpy pandas scikit-learn
```

## Usage

To run the linear regression model:

```powershell
python Part_a.py
```

To verify outputs:

```powershell
python verify_part_a.py
```

## Results

Model outputs and weights are saved in the respective `.txt` files for analysis and comparison.

## License

This project is for educational purposes.
