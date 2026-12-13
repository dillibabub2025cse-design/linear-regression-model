# Simple regression: BMI and diabetes progression

A short notebook fitting one-predictor ordinary least squares regression on real data, interpreting its coefficients, and plotting residuals.

## Run it

**Google Colab:** Upload `simple_regression_diabetes.ipynb`, then choose **Runtime ? Run all**.

**Locally:** Use Python 3.10 or newer, install the packages, and start Jupyter:

```bash
python -m pip install scikit-learn pandas matplotlib notebook
python -m notebook
```

Open `simple_regression_diabetes.ipynb` and run all cells. The dataset is included with scikit-learn, so no separate data download is needed.

## What it covers

- Fits a straight-line model using normalized BMI as the sole predictor and the diabetes progression measure as the outcome.
- Prints the fitted intercept, slope, R?, and RMSE, then explains the coefficients in context.
- Plots residuals against fitted values and as a histogram, with guidance for reading both plots.

The dataset is scikit-learn's diabetes dataset: [dataset documentation](https://scikit-learn.org/stable/datasets/toy_dataset.html#diabetes-dataset). The example is descriptive; it does not establish causation or provide medical advice.
