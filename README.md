# Student Burnout Prediction & Productivity Analysis

## Project Overview

This project performs Exploratory Data Analysis (EDA), feature engineering, and machine learning regression modeling (Linear Regression, RFECV, Decision Tree, and Random Forest) on the **Student Productivity and Digital Distraction Dataset** from Kaggle to predict student productivity score.

## System & Software Requirements

* **Platform:** Google Colaboratory ([colab.research.google.com](https://colab.research.google.com/))  
* **Browser:** Any modern web browser (Google Chrome, Mozilla Firefox, Microsoft Edge, or Apple Safari)  
* **Account:** A standard Google Account (required to access Google Colab)  
* **Runtime Environment:** Python 3.13 (or Python 3.10+)  
* **Hardware:** Standard Colab CPU Runtime (no GPU/TPU required)  
* **Internet Access:** Required to access Google Colab and automatically download the dataset via `kagglehub`

### Required Python Libraries & Versions

All required packages come pre-installed in the standard Google Colab environment:

* `kagglehub >= 0.2.0` (Used to fetch the Kaggle dataset programmatically)  
* `pandas >= 2.0.0` (Data manipulation and DataFrames)  
* `numpy >= 1.24.0` (Numerical operations and percentile calculations)  
* `matplotlib >= 3.7.0` (Data visualization and plotting)  
* `seaborn >= 0.12.0` (Statistical visualizations and heatmaps)  
* `scikit-learn >= 1.3.0` (Preprocessing, cross-validation, and ML regressors)

## Step-by-Step Instructions on How to Run the Code

1. **Open the Notebook in Google Colab:**  
   * Navigate to [https\://colab.research.google.com/](https://colab.research.google.com/) in your web browser and sign in with your Google Account.  
   * Select **File \> Open Notebook \> GitHub** and enter the repository’s URL ([https\://github.com/najjamcgee/Quantifying-Cognitive-Load](https://github.com/najjamcgee/Quantifying-Cognitive-Load))&nbsp;  
2. **Connect to a Runtime:**

   * Click the **Connect** button in the top-right corner of the notebook interface to initialize a standard Python 3 CPU runtime.  
3. **Verify Dependencies (Optional):**

   * All required libraries (`kagglehub`, `pandas`, `numpy`, `matplotlib`, `seaborn`, and `scikit-learn`) are pre-installed in Google Colab.  
   * If you ever encounter a `ModuleNotFoundError` for `kagglehub`, add a temporary code cell at the top of the notebook and run:

```py
!pip install kagglehub
```

4. **Execute the Entire Notebook:**

   * In the top menu bar, click **Runtime \> Run all** (or use the keyboard shortcut `Ctrl + F9` on Windows/Linux or `Cmd + F9` on macOS).  
   * If prompted with a *"Warning: This notebook was not authored by Google"* dialog, click **Run anyway**.  
5. **Monitor Execution:**

   * The notebook will run sequentially from top to bottom.  
   * **Execution Time Note:** The **Decision Tree Tuning** cell (`GridSearchCV`) tests 280 hyperparameter combinations across 5-fold cross-validation and takes approximately **5 to 6 minutes** to finish. All other cells will complete within a few seconds.

## Dataset Information

* **Dataset:** `sehaj1104/student-productivity-and-digital-distraction-dataset`  
* **Access:** The notebook automatically downloads and extracts the dataset CSV file into the Colab temporary runtime environment using `kagglehub.dataset_download(...)`. No manual CSV upload or Kaggle API key configuration is needed.

&nbsp;
