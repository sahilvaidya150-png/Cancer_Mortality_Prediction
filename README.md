# 🧬 Cancer Mortality Rate Prediction

A machine-learning regression project exploring whether the available dataset features can be used to estimate a cancer mortality-rate target.

> **Research/learning project only.** It is not a medical diagnostic tool, patient-level risk calculator, or substitute for clinical judgment.

## Objective

Explore relationships between dataset features and the mortality-rate target, prepare the data for regression, train baseline models, and evaluate prediction error.

## Technologies

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- scikit-learn
- Jupyter Notebook

## Workflow

1. Inspect the dataset schema, units, and provenance.
2. Check missing values, duplicates, and invalid values.
3. Perform exploratory data analysis.
4. Define the target and predictors.
5. Split data into training and test sets.
6. Fit preprocessing on training data only.
7. Train and compare regression baselines.
8. Evaluate predictions and inspect residuals.

## Models listed in the project

- Linear Regression
- Polynomial Regression

## Evaluation

Add the actual notebook results here after rerunning the analysis:

| Metric | Result |
|---|---:|
| MAE | _Add measured value_ |
| MSE | _Add measured value_ |
| RMSE | _Add measured value_ |
| R² | _Add measured value_ |

Do not publish placeholder values as model results. Include the split strategy and random seed alongside the metrics.

## Run locally

```bash
git clone https://github.com/sahilvaidya150-png/Cancer_Mortality_Prediction.git
cd Cancer_Mortality_Prediction
python -m pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook
```

Open the project notebook and run all cells in order.

## Limitations

- Dataset source, target definition, units, and representativeness must be documented.
- Aggregate mortality patterns must not be interpreted as individual clinical predictions.
- A single split can produce unstable performance estimates.
- Correlation does not imply causation.

## Recommended next steps

- Add the dataset citation and data dictionary.
- Add a pinned `requirements.txt`.
- Use a reproducible train/test split and cross-validation.
- Compare against a simple baseline.
- Add residual plots and measured results.
- Include a clear disclaimer in any app or demo.

## Author

**Sahil Vaidya** · [GitHub](https://github.com/sahilvaidya150-png)
