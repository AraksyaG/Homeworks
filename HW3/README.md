# Homework 3 – Survival Analysis

In this homework, I analyze telecom customer churn using parametric survival models. I compare four distributions, select significant variables, calculate customer lifetime value (CLV), and estimate an annual retention budget.

## Files

- `survival_analysis.ipynb` – code, results and report
- `telco.csv` – dataset
- `requirements.txt` – required Python libraries
- `outputs/` – saved model, figures and results

## How to run

Install the required libraries:

`pip install -r requirements.txt`

Open `survival_analysis.ipynb` and run all cells in order.

## Results

The Log-Normal AFT model was selected as the final model. Six significant variables were identified, and Plus service was found to be the most valuable customer category. Under the stated assumptions, the estimated annual retention budget limit is 96,760 AMD.