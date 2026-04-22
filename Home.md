# NeuroBlu Cognitive Disease Trajectory Classifier Wiki

> **USI CS483 Capstone — Spring 2026**
> Client: [Holmusk](https://www.holmusk.com) (NeuroBlu Platform)

This wiki documents the full machine learning pipeline for identifying clinical variables associated with cognitive trajectory in patients diagnosed with Mild Cognitive Impairment (MCI), Dementia, or Alzheimer's disease. Use the sidebar or the links below to navigate.

---

## Navigation

| Section | Description |
|---|---|
| [Model](#Model) | Walkthrough of the classifier machine learning model|
| [SQL](#SQL) | Explanation of exploratory and model SQL queries |
|[Visualization](https://github.com/alysoncollins/Holmusk_NeuroBlu_Project_Spring2026/wiki/Shap-Visualization) | Explanation of graphing function |

---

## Project Overview

This project builds a machine learning pipeline to identify which clinical variables — including drugs, lab values, procedures, and demographics are associated with better or worse cognitive outcomes over time.

Data is sourced from the **NeuroBlu platform**, which structures clinical data using the **OMOP Common Data Model (CDM)**. The pipeline covers:

1. **Cohort construction** — identifying eligible patients via SQL on the NeuroBlu platform
2. **Feature engineering** — drug exposure windows, lab values, demographics
3. **Score standardization** — normalizing Mini-Cog, MoCA, and MMSE to a common cutoff-relative scale
4. **Model training** — tree-based classifiers predicting cognitive trajectory
5. **Explainability** — SHAP bar and beeswarm plots for global feature importance

### Research Question

> Which clinical variables (drugs, labs, procedures, demographics) are most predictive of cognitive trajectory — **Improved**, **Stable**, or **Worse** — in patients with MCI, Dementia, or Alzheimer's disease?

---

## Team

| Name | Role |
|---|---|
| Alyson Collins | Team Lead, Documentation + SQL |
| Evan Schleter | Model Engineer + SQL |
| Eli Gubbins | Model Engineer + SQL |
| Lily Meyer | Research + Documentation |

---

## Project Timeline

| Phase | Dates | Focus |
|---|---|---|
| 1 — Discovery & Research | Feb 2 – Feb 13 | Literature review, standardization plan, data familiarization |
| 2 — Cohort & Preprocessing | Feb 14 – Mar 6 | Cohort construction, preprocessing, standardization function |
| 3 — Feature Engineering | Mar 7 – Mar 27 | Extract cognitive scores and predictors, build longitudinal dataset |
| 4 — Modeling & Evaluation | Mar 28 – Apr 10 | Train XGBoost, LightGBM, Random Forest |
| 5 — Visualization & Analysis | Apr 11 – Apr 17 | SHAP analysis, plots, interpretation |
| 6 — Finalization | Apr 18 – Apr 24 | Final documentation, presentation, model refinement |

---

## Background

This project is part of an ongoing multi-semester research collaboration between USI and Holmusk:

| Semester | Course | Focus |
|---|---|---|
| Fall 2024 | CS483 | Drug lookup tool, SQL exploration, OMOP data model research |
| Spring 2025 | CS461/CS483 | ML model to detect and clean invalid `days_supply` values using Isolation Forest |
| Fall 2025 | CS483 | Anomaly detection on lab measurements (temperature, BMI, systolic BP, pulse rate) |
| **Spring 2026** | **CS483** | **Identifying outcome drivers in cognitive decline ← current** |

---

## Platform Access

| Resource | Link |
|---|---|
| NeuroBlu Coding Environment | [app.neuroblu.ai](https://app.neuroblu.ai) |
| Shared Files | Microsoft Teams / OneDrive — USI-Holmusk NeuroBlu Research group |

---

*For detailed documentation on any component, use the wiki sidebar or the [Navigation](#Navigation) table above.*
