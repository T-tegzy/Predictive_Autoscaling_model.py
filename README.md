# Predictive Auto-Scaling Project

## Project Title

Design and Evaluation of a Machine Learning-Based Predictive Auto-Scaling Prototype Using Public Cloud Workload Traces

## Project Overview

This project investigates whether machine learning-based workload forecasting can improve cloud auto-scaling decisions. The project uses the Azure Functions Dataset 2019 to predict future invocation demand and compare predictive scaling against fixed and reactive scaling strategies.

## Dataset

The dataset used is the Azure Functions Dataset 2019. It contains public serverless workload traces, including function invocation counts, execution duration statistics, and memory allocation information.

The main modelling target is future invocation count, which represents future workload demand.

## Main Objective

The aim is to design and evaluate a predictive auto-scaling prototype that uses public cloud workload traces to forecast short-term workload demand and support resource allocation decisions.

## Project Structure

```text
predictive-autoscaling-project/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│
├── src/
│   ├── preprocessing.py
│   ├── forecasting.py
│   └── scaling_simulation.py
│
├── outputs/
│   ├── figures/
│   └── tables/
│
├── docs/
│
├── README.md
└── .gitignore
```

## Tools and Technologies

* Python
* Google Colab
* VS Code
* pandas
* pyarrow
* numpy
* matplotlib
* scikit-learn
* statsmodels
* XGBoost

## Planned Workflow

1. Load the Azure Functions dataset.
2. Inspect the dataset structure and data types.
3. Check missing values and duplicate records.
4. Identify workload spikes and inactive functions.
5. Clean and reshape the invocation data.
6. Create forecasting features such as lag values and rolling averages.
7. Create the target variable: future invocation count.
8. Train forecasting models.
9. Build a scaling simulator.
10. Compare fixed, reactive, and predictive scaling.

## Documentation

The preprocessing journey will be documented using Google Colab . Each step will include code, explanation, output, and justification for decisions made.
