# ChurnSight
## Customer Churn Prediction for Retail Banking

> Predicting customer churn using behavioral analytics, relationship signals, financial indicators, digital engagement, and business-cost optimization.

---

# Team

**Team Name:** ChurnSight
**Team Members:**
- Manya Singh (Team Leader)
- Arikta Das
- Krishita Gupta

---

# Project Overview

Customer churn is one of the highest-impact business problems in banking and financial services.

This project predicts whether a customer is likely to **churn (close their account or become inactive)** in an upcoming period using customer profile data, transactional activity, banking relationships, product usage, digital engagement, complaint history, and marketing interaction.

The solution combines:

- Exploratory Data Analysis (EDA)
- Feature Engineering
- Leakage Prevention
- Ensemble Machine Learning
- Threshold Optimization
- Business Cost Minimization

The final objective was not only to maximize predictive performance but also to optimize business outcomes.

---

# Problem Statement

Given:

- Customer Profile
- Banking Relationship
- Transaction Behavior
- Product Holdings
- Loan & Credit Behavior
- Digital Engagement
- Complaint History
- Marketing Response

Predict:

```text
churn
0 → Customer Retained
1 → Customer Churned
```

---

# Dataset Information

## Training Dataset

```text
ChurnZero_dataset_v1.csv
```

Contains:

- 8,101 customer records
- Target variable included (`churn`)

---

## Test Dataset

```text
ChurnZero_test_v1.csv
```

Contains:

- 2,026 customer records
- Target excluded

---

## Dataset Categories

| Category | Example Features |
|----------|------------------|
| Customer Profile | age, gender, occupation |
| Relationship & Tenure | tenure_months |
| Transaction Behaviour | monthly_transaction_count |
| Product Holding | fixed_deposit_flag |
| Loan Behaviour | emi_payment_delay_count |
| Digital Engagement | mobile_app_login_count |
| Complaint Behaviour | unresolved_complaint_count |
| Marketing Behaviour | campaign_response_count |

Total Features:

```text
97
```

---

# Project Pipeline

```text
Data Loading
     ↓
EDA
     ↓
Missing Value Treatment
     ↓
Feature Engineering
     ↓
Leakage Prevention
     ↓
Categorical Encoding
     ↓
5-Fold Cross Validation
     ↓
Ensemble Training
     ↓
Threshold Optimization
     ↓
Business Evaluation
     ↓
Final Submission
```

---

# Exploratory Data Analysis

The following analyses were performed:

### Missing Values Analysis

- Missing value detection
- Missingness pattern analysis
- Missing-as-information strategy

Example:

```text
app_rating_given
```

was treated as:

- Missing indicator feature
- Missing values filled separately

---

### Distribution Analysis

Generated:

- Churn Distribution
- Boxplots
- Correlation Heatmaps
- Category-wise Churn Analysis

Saved outputs:

```text
outputs/

eda_churn_distribution.png
eda_boxplots.png
eda_categorical_churn.png
eda_correlation_heatmap.png
```

---

# Feature Engineering

Custom business-oriented features were created.

## Missing Information

```python
app_rating_missing
```

---

## Product Breadth

```python
product_count
```

---

## Digital Engagement

```python
total_login_count
digital_txn_per_login
```

---

## Complaint Intensity

```python
unresolved_ratio
escalation_ratio
complaints_per_tenure
```

---

## Payment Stress

```python
emi_stress
```

---

## Transaction Behaviour

```python
txn_per_month
```

---

## Balance Health

```python
balance_to_income_ratio
```

---

## Credit Trend

```python
credit_util_trend
```

---

# Data Leakage Prevention

The following variables were removed to avoid future information leakage:

```text
retention_offer_received
retention_offer_accepted
last_campaign_response_days
last_contacted_days
```

Additional removals:

```text
credit_card_flag
customer_id
```

---

# Modeling Approach

## Ensemble Architecture

### Model 1

```text
HistGradientBoostingClassifier
Weight: 70%
```

Purpose:

- Strong nonlinear learning
- Fast convergence
- Robust regularization

---

### Model 2

```text
RandomForestClassifier
Weight: 30%
```

Purpose:

- Diverse decision boundaries
- Variance reduction

---

## Final Prediction

```text
Final Probability

=
0.7 × HistGradientBoosting
+
0.3 × RandomForest
```

---

# Validation Strategy

## Cross Validation

```text
Stratified K Fold
n_splits = 5
```

Why:

- Preserve churn distribution
- Reliable OOF estimates

---

# Evaluation Metrics

## Primary Metric

```text
PR-AUC
```

---

## Secondary Metric

```text
F1 Score (Positive Class)
```

---

## Business Metric

False Negative Cost:

```text
₹40,000
```

False Positive Cost:

```text
₹500
```

---

# Final Results

| Metric | Value |
|--------|------|
| OOF PR-AUC | ~0.9995 |
| OOF F1 | ~0.99 |
| Optimal Threshold | 0.16 |
| Estimated Cost | ₹136,500 |
| Test Churn Rate | ~16.2% |

---

# Business Summary

Estimated:

```text
False Negatives: 3

False Positives: 33
```

Estimated Cost:

```text
₹136,500
```

The optimized threshold minimizes business loss while preserving recall.

---

# Top Churn Drivers

Key signals identified:

1. balance_decline_percentage
2. total_digital_logins
3. total_trans_count
4. customer_lifetime_value
5. unresolved_complaint_count
6. email_open_rate
7. complaint_resolution_time
8. satisfaction_score
9. branch_visit_count
10. relationship_manager_interaction_count

---

# Repository Structure

```text
ChurnSight/

├── README.md

├── data/
│   ├── raw/
│   └── processed/

├── notebooks/
│   └── ChurnZero_ChurnSight_Code.ipynb

├── src/
│   ├── feature_engineering.py
│   ├── train_cv.py
│   ├── threshold_optimization.py
│   ├── inference.py
│   └── utils.py

├── outputs/
│   ├── eda_churn_distribution.png
│   ├── eda_boxplots.png
│   ├── feature_importance.png
│   ├── pr_curve.png
│   └── threshold_cost_curve.png

├── submissions/
│   └── ChurnZero_ChurnSight_Predictions.csv

├── presentation/
│   └── ChurnZero_ChurnSight_Presentation.pptx

├── requirements.txt

└── LICENSE
```

---

# Installation

Clone repository:

```bash
git clone <repository-url>
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run:

```bash
jupyter notebook
```

Open:

```text
notebooks/ChurnZero_ChurnSight_Code.ipynb
```

---

# Requirements

```text
numpy
pandas
matplotlib
seaborn
scikit-learn
jupyter
```

Install:

```bash
pip install -r requirements.txt
```

---

# Reproducibility

Random seeds used:

```text
random_state = 42
```

Validation:

```text
5 Fold Stratified CV
```

---