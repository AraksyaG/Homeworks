# Homework 3 – Survival Analysis

In this homework, I analyze telecom customer churn using parametric survival models. I compare four distributions, select significant variables, calculate customer lifetime value (CLV) and estimate an annual retention budget.

## Files

- `survival_analysis.ipynb` – code, results and report
- `telco.csv` – dataset
- `requirements.txt` – required Python libraries
- `outputs/` – saved model, figures and results

## How to run

Python 3.11 or newer is required by the specified dependencies.

Install the libraries using:

`python -m pip install -r requirements.txt`

Open `survival_analysis.ipynb` and run all cells in order.

## Results

Log-Normal was selected as the final model with six significant variables. Plus service was the most valuable customer category. Under the assumed churn risk threshold and campaign success rate, the estimated annual retention budget limit is 96,760 AMD. Different budget scenarios are also explored in the notebook.