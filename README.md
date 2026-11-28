# Customer Churn Prediction & Segmentation

**Author:** Adélia Bristot | TripleTen academic project, revised for an English-language portfolio.

## Business objective
Model Fitness wants to identify members at risk of cancellation and design targeted retention initiatives. This project combines exploratory analysis, supervised classification and unsupervised customer segmentation.

## Data and methodology
The educational dataset contains 4,000 customer records, 13 predictors and a binary churn outcome. No missing values or exact duplicate rows were found. The analysis uses a stratified 80/20 train/validation split, training-only standardization for logistic regression, random forest, Ward hierarchical clustering and five-cluster K-means (with explicit `n_init=10`). Churn is excluded from clustering.

## Results
Overall churn was 26.525% (1,061 members). Shorter tenure, lower recent attendance and shorter contracts were associated with cancellation.

| Model | Accuracy | Precision | Recall | F1 | ROC AUC |
|---|---:|---:|---:|---:|---:|
| Logistic regression | 93.50% | 89.60% | 85.38% | 87.44% | 0.9780 |
| Random forest | 92.25% | 87.50% | 82.55% | 84.95% | 0.9702 |

Logistic regression performed better on this validation split. The two highest-churn clusters account for 828 of 1,061 cancellations (78.0%). Cluster results differ from the original submission because the number of K-means initializations is now explicitly fixed.

## Recommendations
- Strengthen onboarding and monitor declining attendance.
- Pilot preventive outreach using individual risk scores.
- Investigate travel barriers and offer flexible schedules or digital support.
- Strengthen renewal, referral and group-activity programs.

## Limitations
Associations do not establish causation. The validation split is not an independent final test. Before deployment, verify feature availability at prediction time, validate on future cohorts, assess calibration and fairness, and test interventions against controls.

## Tools
Python, Pandas, NumPy, Matplotlib, Seaborn, SciPy, scikit-learn, Jupyter.

## Reproduce
Place the authorized original TripleTen `gym_churn_us.csv` file next to the notebook (the dataset is not redistributed here). Install dependencies with `python -m pip install -r requirements.txt`, then open `customer_churn_analysis.ipynb` in Jupyter and run all cells.
