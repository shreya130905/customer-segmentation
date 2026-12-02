# E-commerce Customer Segmentation

This project explores October 2019 e-commerce events and groups customers by their activity and purchasing behavior. The analysis is in [notebook.ipynb](./notebook.ipynb).

## Analysis

- Cleans event data, including missing brand/category values and zero-price rows.
- Explores event types and builds user-level behavioral and purchasing features.
- Scales features and applies K-Means clustering with four clusters, then assigns descriptive segment labels.
- Calculates Recency, Frequency, and Monetary (RFM) scores.
- Builds a weekly purchase-cohort retention table.

## Data

The notebook reads `2019-Oct.csv` from this folder. It is from Kaggle's [eCommerce behavior data from multi category store](https://www.kaggle.com/datasets/mkechinov/ecommerce-behavior-data-from-multi-category-store) dataset.

The notebook loads the full CSV and then samples 50,000 rows, so it still needs enough memory to read the full file. A smaller `sample_ecommerce.csv` is also included, but the notebook currently uses `2019-Oct.csv`.

## Setup and run

In PowerShell, from the project folder:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook notebook.ipynb
```

In VS Code, open `notebook.ipynb`, select the `.venv` Python kernel, and choose **Run All**.
