# Customer Segmentation (RFM + K-Means)

Customer segmentation on an October 2019 e-commerce event dataset, using RFM analysis, K-Means clustering and cohort retention.

## Dataset
Download "2019-Oct.csv" from Kaggle: "eCommerce behavior data from multi category store".
Put it in the same folder as notebook.ipynb.

## Run
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook notebook.ipynb

## What it does
1. Cleans the data (missing brand and category, zero prices)
2. Builds user-level features
3. Clusters users with K-Means and names the segments
4. Computes RFM scores and a weekly cohort retention table