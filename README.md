# Electricity Consumption Prediction

A small beginner-friendly Python project that uses a linear regression model to estimate hourly electricity consumption from the hour of day and temperature.

> **Sample data only:** `data/electricity_sample.csv` contains 24 illustrative, synthetic hourly observations. It is not real utility data and should not be used for billing, operational, or safety decisions. A model trained on this tiny sample is only a learning example.

## Run in Google Colab

1. Open [`notebooks/electricity_consumption_prediction.ipynb`](https://colab.research.google.com/github/keshaboinarajukumar-png/Electricity_predictions/blob/main/notebooks/electricity_consumption_prediction.ipynb) in Google Colab.
2. Choose **Runtime → Run all**. The notebook downloads the sample CSV from this repository and imports the libraries it needs.
3. Review the chart and test-set error, then edit the example input values in the final cell to try a prediction.

## Run locally

Python 3.9 or newer is recommended.

```bash
git clone https://github.com/keshaboinarajukumar-png/Electricity_predictions.git
cd Electricity_predictions
python -m venv .venv
```

Activate the virtual environment:

- macOS/Linux: `source .venv/bin/activate`
- Windows PowerShell: `.venv\Scripts\Activate.ps1`

Install the packages and start Jupyter:

```bash
python -m pip install pandas matplotlib scikit-learn notebook
jupyter notebook
```

Open `notebooks/electricity_consumption_prediction.ipynb` and run the cells in order. If running outside Colab, change the CSV-loading cell to:

```python
df = pd.read_csv("../data/electricity_sample.csv")
```

## What the notebook covers

- Loading and inspecting a CSV with pandas
- Plotting sample hourly consumption with matplotlib
- Splitting data into training and test sets
- Fitting a scikit-learn `LinearRegression` model
- Checking mean absolute error and making an example prediction

The example is intentionally simple; real forecasting needs substantially more representative data and careful validation.