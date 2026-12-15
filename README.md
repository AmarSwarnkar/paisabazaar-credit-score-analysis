# Paisabazaar Banking Credit Score Analysis

An exploratory data analysis project examining how customer financial behavior relates to credit scores. The analysis is presented in a Jupyter notebook and focuses on patterns that can inform credit-risk assessment.

## Project objectives

- Explore customer and financial variables, including income, debt, payment delays, and credit utilization.
- Compare financial behavior across credit-score categories.
- Use visualizations and correlation analysis to surface relationships and business-relevant observations.

## Notebook

[`paisabazaar-credit-score-analysis.ipynb`](paisabazaar-credit-score-analysis.ipynb) contains the complete analysis.

[![Open in Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/AmarSwarnkar/paisabazaar-credit-score-analysis/blob/main/paisabazaar-credit-score-analysis.ipynb)

## Dataset

The notebook downloads the dataset from Google Drive when run. An internet connection is required. The data contains customer financial and payment-behavior fields, with `Credit_Score` as the outcome category.

## Run the project

### Google Colab

Open the notebook with the Colab badge above, then choose **Runtime → Run all**. The notebook installs or imports the libraries it uses and downloads the dataset.

### Locally

```bash
git clone https://github.com/AmarSwarnkar/paisabazaar-credit-score-analysis.git
cd paisabazaar-credit-score-analysis
python -m pip install pandas numpy matplotlib seaborn plotly gdown jupyter
jupyter notebook paisabazaar-credit-score-analysis.ipynb
```

## Tools

Python, pandas, NumPy, Matplotlib, Seaborn, Plotly, and Google Colab.

## Author

[Amar Swarnkar](https://github.com/AmarSwarnkar)
