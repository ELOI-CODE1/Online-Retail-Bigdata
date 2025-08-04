# Online Retail Data Analysis & Clustering
 
<h5>IZABAYO Eloi</h5>
<h5>ID:27131</h5>

## Overview

This project analyzes and segments customers from the [Online Retail.xlsx](Online%20Retail.xlsx) dataset using data cleaning, exploratory data analysis (EDA), and machine learning (K-Means clustering). The workflow is implemented in [cleanindRetailData.ipynb](cleanindRetailData.ipynb).

## Workflow

### 1. Data Cleaning

- **Remove missing CustomerIDs**  
  Rows with missing `CustomerID` are dropped.
- **Remove negative or zero quantities**  
  Only transactions with positive `Quantity` are kept.
- **Convert InvoiceDate to datetime**  
  Ensures correct time-based analysis.
- **Add TotalPrice column**  
  `TotalPrice = Quantity * UnitPrice` is computed for each row.

### 2. Exploratory Data Analysis (EDA)

- **Descriptive statistics**  
  Summary statistics for numerical columns.
- **Top 10 most sold products**  
  Bar chart of the most frequently sold items.
- **Sales by country**  
  Top 10 countries by total revenue.
- **Monthly revenue trend**  
  Time series plot of monthly sales.

### 3. Machine Learning: Customer Segmentation

- **RFM Table Creation**  
  - Recency: Days since last purchase.
  - Frequency: Number of purchases.
  - Monetary: Total spent.
- **Data Scaling**  
  Standardizes RFM values.
- **K-Means Clustering**  
  Segments customers into 3 clusters.
- **Model Evaluation**  
  Silhouette score is calculated for cluster quality.

### 4. Innovation: Automatic RFM Labeling

- Customers are labeled as `VIP`, `Loyal`, or `Other` based on RFM quantiles.

### 5. Exporting Results

- Cleaned data exported to [cleaned_online_retail_data.csv](cleaned_online_retail_data.csv).
- Final data exported to [CleanedRetailData.xlsx](CleanedRetailData.xlsx).

## How to Run

1. Install dependencies:
    ```sh
    pip install pandas matplotlib seaborn scikit-learn openpyxl
    ```
2. Open and run all cells in [cleanindRetailData.ipynb](cleanindRetailData.ipynb).

## Files

- [Online Retail.xlsx](Online%20Retail.xlsx): Raw dataset.
- [cleanindRetailData.ipynb](cleanindRetailData.ipynb): Main analysis notebook.
- [cleaned_online_retail_data.csv](cleaned_online_retail_data.csv): Cleaned CSV output.
- [CleanedRetailData.xlsx](cleaned_online_retail_data.xlsx): Final Excel output.

---

**Replace the image and name placeholders above with your own.**