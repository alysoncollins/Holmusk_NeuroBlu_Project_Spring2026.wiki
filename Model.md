# NeuroBlu Cognitive Disease Trajectory Classifier

A multiclass machine learning pipeline for predicting cognitive trajectory in patients diagnosed with Alzheimer's disease, dementia, or mild cognitive impairment (MCI). The model classifies each follow-up cognitive assessment as **IMPROVED**, **STABLE**, or **WORSE** relative to the patient's prior score.

---


## Overview

This pipeline extracts a patient cohort from an OMOP-structured clinical database, standardizes cognitive test scores across three validated instruments (MoCA, MMSE, Mini-Cog), and trains multiple tree-based classifiers to predict whether a patient's cognition improved, remained stable, or worsened between assessments.

Each row in the training data represents a single follow-up cognitive assessment for a patient, labeled with the trajectory relative to their previous test.

---

## How to run

To run the project:

1. Download the python script files either from the latest release or directly from the repository.
2. Upload files into a NeuroBlu Code Studio project
3. Select Main.py and click **run file**
4. The first time the project runs it will have to download the cohort dataset, subsequent runs will run based off the saved dataframe in the project
5. Finally the accuracy results will be returned in the console and graphs will be created to show most important features

(More details about graphing in [Results](https://github.com/alysoncollins/Holmusk_NeuroBlu_Project_Spring2026/wiki/Results))(Results page is W.I.P.)


---

## Project Structure

```
.
├── Main.py               # Entry point — loads cohort, splits data, runs all models
├── Models.py             # Classifier definitions and evaluation
├── Graph.py              # SHAP bar and beeswarm plot generation
├── Cutoff_Script.py      # SQL cohort query (Master_Cohort)
```

---

## Data Pipeline

### Cohort Definition

Patients are eligible if they meet **all** of the following criteria:

- Diagnosed with Alzheimer's disease, dementia, or MCI (ICD codes matched via concept name)
- At least one exposure to a target drug on or after their index diagnosis date
- At least 180 days of observation period following their index date
- At least one valid cognitive assessment score recorded after their index date

**Target drugs include:** Leqembi, Kisunla, Rexulti, Namzaric, Aricept, Exelon, Razadyne, Zunveyl, Namenda, Belsomra, Risperdal

The `index_date` is defined as the earliest recorded diagnosis date for the qualifying condition.

### Cognitive Scoring

Scores are standardized across three instruments using a **cutoff-relative normalization** scheme:

| Scale   | Cutoff | Upper Bound | Impaired Threshold |
|---------|--------|-------------|-------------------|
| Mini-Cog | 3.0   | 5.0         | < 3               |
| MMSE    | 24.0   | 30.0        | < 24              |
| MoCA    | 26.0   | 30.0        | < 26              |

The standardized `cutoff_score` is computed as:

```
score == cutoff  →  0
score  < cutoff  →  -(cutoff - score) / cutoff          # negative = impaired
score  > cutoff  →  (score - cutoff) / (upper - cutoff) # positive = above threshold
```

Multiple same-day assessments for the same scale are averaged before scoring.

Scores are windowed to **730 days (2 years)** post index date.

### Drug Exposure Features

For each cognitive assessment, drug exposure is computed across three lookback windows:

| Column Suffix | Window         | Description                        |
|---------------|----------------|------------------------------------|
| `_0_30d`      | 0–30 days      | Active exposure at time of test    |
| `_31_90d`     | 31–90 days     | Recent prior exposure              |
| `_91_180d`    | 91–180 days    | Earlier prior exposure             |
| `_days`       | Full history   | Cumulative days exposed            |

Drugs tracked (by ingredient): `haloperidol`, `lecanemab`, `donanemab`, `brexpiprazole`, `memantine`, `donepezil`, `rivastigmine`, `galantamine`, `benzgalantamine`, `suvorexant`, `risperidone`

---

## Models

All models are trained in `Models.py` and called from `Main.py`. Each function follows the same interface:

```python
Models.randomforest_model(X_train, Y_train, X_test, Y_test, target_names, feature_names)
```

Evaluation output for each model includes a full **classification report** (precision, recall, F1 per class) and overall accuracy.

### Random Forest

```python
RandomForestClassifier(n_estimators=100, random_state=42)
```

### CatBoost

```python
CatBoostClassifier(iterations=500, learning_rate=0.05, depth=6, random_seed=42, verbose=0)
```


### LightGBM

```python
LGBMClassifier(n_estimators=500, learning_rate=0.05, max_depth=6, random_state=42, verbose=-1)
```

### XGBoost

```python
XGBClassifier(n_estimators=500, learning_rate=0.05, max_depth=6, random_state=42,
              eval_metric='mlogloss', verbosity=0)
```

---

## Feature Importance

Each model reports the **top 10 features** by mean importance across all targets via `get_feature_importance()`:

```python
importance_df['average_importance'] = importance_df.mean(axis=1)
importance_df.sort_values('average_importance', ascending=False).head(10)
```

---


## Target Variable

The target `trajectory` is derived from the change in `cutoff_score` between consecutive assessments for the same patient:

| Label      | Condition                          |
|------------|------------------------------------|
| `IMPROVED` | `cutoff_score > prev_score`        |
| `STABLE`   | `cutoff_score == prev_score`       |
| `WORSE`    | `cutoff_score < prev_score`        |

> `BASELINE` rows (first assessment, no prior score) are excluded from training via `WHERE prev_score IS NOT NULL` in the SQL.

Labels are integer-encoded with `LabelEncoder` prior to training. The train/test split uses `stratify=TargetY` to preserve class proportions.

---

## Dependencies

```
neuroblu
scikit-learn
catboost
lightgbm
xgboost
shap
matplotlib
numpy
pandas
```

> **Compatibility patches** are applied in `Graph.py` for mismatched library versions:
> ```python
> np.bool = bool    # shap/numpy mismatch
> np.int  = int     # shap/numpy mismatch
> pd.Int64Index   = pd.Index   # shap/pandas 2.0 mismatch
> pd.Float64Index = pd.Index
> pd.UInt64Index  = pd.Index
> ```
