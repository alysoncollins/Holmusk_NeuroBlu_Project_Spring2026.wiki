# SHAP Visualization Module

This page documents the graphs.py script, which generates three types of SHAP (SHapley Additive exPlanations) visualizations for trained classification models. These plots help explain model predictions by showing how each feature contributes to the output for a given class.

---

## Overview

The module exposes one public entry point — `shap_plots` — which orchestrates all three chart types. Internally it delegates to three private plot functions, one per chart type.

```
shap_plots(model, X_test, feature_names, target_names, model_name)
    ├── plot_bar(...)         → <model>_shap_bar_<target>.png
    ├── plot_violin(...)      → <model>_shap_violin_<target>.png
    └── plot_tornado(...)     → <model>_shap_tornado_<target>.png
```

One set of three charts is produced per entry in `target_names` which represents the .

---

## Requirements

| Package | Notes |
|---|---|
| `shap` | Core SHAP computation |
| `matplotlib` | Plot rendering |
| `numpy` | Array operations |
| `pandas` | `pd.Index` compatibility shims at module top |

The module includes compatibility shims at import time to handle deprecated `pd.Int64Index`, `pd.Float64Index`, and `pd.UInt64Index` attributes, and patches `np.bool` / `np.int` for older SHAP versions.

This is necessary for NeuroBlu's Platform at the moment because of the versions of both libraries installed 

---

## Entry Point

### `shap_plots(model, X_test, feature_names, target_names, model_name)`

Computes SHAP values for the test set and generates all three plot types for every target class.

**Parameters**

| Parameter | Type | Description |
|---|---|---|
| `model` | sklearn-compatible estimator | Trained classifier. |
| `X_test` | `np.ndarray` or `pd.DataFrame` | Test feature matrix. DataFrames are automatically converted to a NumPy array. |
| `feature_names` | list of str | Feature names corresponding to columns in `X_test`. |
| `target_names` | list of str | Class label names. One plot set is saved per name. |
| `model_name` | str | Prefix used in plot titles and output filenames. |

**SHAP value shape normalization**

After computing values, the module normalizes the output to a consistent `(n_samples, n_features, n_outputs)` 3-D array:

- If `shap_values` is a list (one array per class), it is stacked along axis 2.
- If `shap_values` is 2-D (binary CatBoost output), a new axis is added so downstream code always slices on the third dimension.

For binary classification models such as CatBoost that return a single output array, both target classes reference the same SHAP values (the positive class).

---

## Plot Functions

### Bar Chart — `plot_bar`

**Output file:** `<model_name>_shap_bar_<target>.png`

Displays the **mean absolute SHAP value** for the top 10 most important features as a horizontal bar chart. Higher bars indicate features that, on average, shift the model's prediction further from the baseline — in either direction.

**Key behavior**

- Ranks features by `mean(|SHAP|)` across all test samples.
- Selects the top 10 features by that ranking.
- Uses a single `steelblue` color; direction is not encoded (use the Tornado plot for that).

**When to use:** Quick importance ranking; communicating "which features matter most" to a non-technical audience.

---

### Violin Plot — `plot_violin`

**Output file:** `<model_name>_shap_violin_<target>.png`

Shows the **distribution of SHAP values** for the top 10 features, split by whether the feature value for each sample is above or below that feature's median.

| Color | Meaning |
|---|---|
| Red (`#E74C3C`) | Samples where the feature value is at or above the median |
| Blue (`#2E86AB`) | Samples where the feature value is below the median |

**Key behavior**

- For each of the top 10 features (ranked by `mean(|SHAP|)`), two violin bodies are overlaid at the same y-position.
- A violin is only drawn when the sub-group contains more than one sample.
- A dashed vertical line at x = 0 marks the decision boundary between "pushes prediction up" and "pushes prediction down."

**When to use:** Understanding whether a high feature value consistently increases or decreases the prediction, and how much variance there is in that relationship.

---

### Tornado Plot — `plot_tornado`

**Output file:** `<model_name>_shap_tornado_<target>.png`

Displays the **average positive and negative SHAP contribution** for the top 10 features, sorted by total spread. This gives a directional summary of each feature's influence.

| Color | Meaning |
|---|---|
| Red (`#E74C3C`) | Mean SHAP when the feature pushes the prediction *toward* the target class |
| Blue (`#2E86AB`) | Mean SHAP when the feature pushes the prediction *away from* the target class |

**Key behavior**

- Positive contributions (`sv > 0`) and negative contributions (`sv < 0`) are averaged separately per feature.
- Features are ranked by `mean_pos - mean_neg` (total spread), so the most directionally impactful features appear at the top.
- Both bars share the same y-axis position, growing in opposite directions from x = 0.

**When to use:** Identifying features with strong directional effects; communicating trade-offs (a feature that sometimes helps and sometimes hurts will show two visible bars of similar length).

---

## Output Files

All plots are saved to the **current working directory** as 150 DPI PNG files. The naming convention is:

```
<model_name>_shap_bar_<target>.png
<model_name>_shap_violin_<target>.png
<model_name>_shap_tornado_<target>.png
```

For example, calling `shap_plots(..., target_names=["Churn", "No Churn"], model_name="XGBoost")` produces six files:

```
XGBoost_shap_bar_Churn.png
XGBoost_shap_bar_No Churn.png
XGBoost_shap_violin_Churn.png
XGBoost_shap_violin_No Churn.png
XGBoost_shap_tornado_Churn.png
XGBoost_shap_tornado_No Churn.png
```

