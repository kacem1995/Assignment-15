# Assignment 15 · Loan default prediction

**Kacem Djilali Beloufa | Willis College · BIA 230**

[Open in Colab](https://colab.research.google.com/github/kacem1995/Assignment-15/blob/main/Assignment_15.ipynb) · [Executed notebook PDF](Assignment_15_Notebook_Outputs.pdf) · [Two-page ethics report](Assignment_15_Ethics_Report.pdf)

## Run the project

Open Assignment_15.ipynb in Google Colab, select Runtime → Run all and upload the original bank-loan.csv from the Willis College assignment when prompted. Alternatively, start Jupyter from a folder containing the notebook and the CSV. The data file is distributed separately by the course. The notebook uses pandas, NumPy, Matplotlib and scikit-learn. The verified run used scikit-learn 1.8.0. No pretrained model, API key or external SHAP dependency is needed.

## What the notebook covers

1. Check missingness and duplicates. Explore distributions, debt relationships and summary statistics using training records.
2. One-hot encode education, scale numeric predictors and test total debt and card share in a five-fold training-only feature comparison.
3. Fit a class-weighted Random Forest. Evaluate the untouched holdout using a confusion matrix, per-class metrics, average precision and impurity-based feature importance.
4. Compute exact grouped SHAP values by enumerating all 16 coalitions of four feature groups and using 32 fixed training records as the background. Verify the attributions sum to the forest score. Audit age-group flag rates, false positives and default recall.
5. Review the two-page ethics report for interpretation, limitations and proposed voluntary outreach.

## Results

Of 850 records, 700 had recorded outcomes. On the 175-row test set the forest detected 33 of 46 defaults and produced 22 false alerts. Accuracy was 80.0%, default-class precision was 60.0% and recall was 71.7%. Younger borrowers were flagged 9.4 percentage points more often; their false-positive rate was 1.3 points higher. Small group denominators limit interpretation.

## Source

The analysis uses bank-loan.csv attached to the assignment. The [IBM SPSS bank loan example](https://www.ibm.com/docs/en/spss-statistics/31.0.0?topic=regression-using-binary-logistic-assess-credit-risk) describes the corresponding sample scenario and its 700 historical and 150 prospective cases.
