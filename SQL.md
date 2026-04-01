# Predictors

### Demographic Predictors
`Demographic_Predictors.sql` — Returns patient-level demographic information at time of diagnosis. All queries return the following fields:
- **person_id** — patient identifier for joining tables
- **age_at_index** — patient's age at time of diagnosis
- **sex** — patient's sex
- **race** — patient's race
- **ethnicity** — patient's ethnicity
- **index_date** — date of diagnosis

### Lab Predictors
`Labs_Predictors.sql` — Returns lab measurement data and derived metrics relative to each patient's most recent result. All queries return the following fields:
- **person_id** — patient identifier for joining tables
- **measurement_concept_id** — concept ID for the given lab
- **measurement_procedure_concept_name** — name of the procedure being performed
- **most_recent_score** — most recent resulting score of the lab
- **previous_score** — previous lab score
- **rolling_mean_90d** — rolling 90-day mean of the most recent lab
- **rolling_median_90d** — rolling 90-day median of the most recent lab
- **abnormal_flag** — returns `1` when the most recent score falls outside `range_high` or `range_low` for the patient's procedure; otherwise `0`

### Demographic and Drug Exposure Predictors
`demographic_and_drug_exposure_predictors.sql` — Contains all fields from `Demographic_Predictors.sql`, plus the following drug exposure fields:
- **drug_concept_id** — concept ID of the given drug
- **ingredient_level** — main ingredient of the drug
- **component_level** — specific drug components
- **brand_level** — drug brand
- **cumulative_days_exposed** — cumulative days exposed to the given drug
- **exposed_0_30d** — rolling window exposure flag, 0–30 days from `index_date`
- **exposed_31_90d** — rolling window exposure flag, 31–90 days from `index_date`
- **exposed_91_180d** — rolling window exposure flag, 91–180 days from `index_date`

### Procedure Predictors
`Labs_Predictors.sql` — Returns procedure utilization metrics relative to each patient's most recent lab date. All queries return the following fields:
- **person_id** — patient identifier for joining tables
- **procedure_group_count_last_180_days** — count of distinct procedures in the 180 days before the patient's most recent lab
- **procedure_within_90_days** — returns `1` if the patient had any procedures within 90 days leading up to their most recent lab date; otherwise `0`# Predictors

### Demographic Predictors
`Demographic_Predictors.sql` — Returns patient-level demographic information at time of diagnosis. All queries return the following fields:
- **person_id** — patient identifier for joining tables
- **age_at_index** — patient's age at time of diagnosis
- **sex** — patient's sex
- **race** — patient's race
- **ethnicity** — patient's ethnicity
- **index_date** — date of diagnosis

### Lab Predictors
`Labs_Predictors.sql` — Returns lab measurement data and derived metrics relative to each patient's most recent result. All queries return the following fields:
- **person_id** — patient identifier for joining tables
- **measurement_concept_id** — concept ID for the given lab
- **measurement_procedure_concept_name** — name of the procedure being performed
- **most_recent_score** — most recent resulting score of the lab
- **previous_score** — previous lab score
- **rolling_mean_90d** — rolling 90-day mean of the most recent lab
- **rolling_median_90d** — rolling 90-day median of the most recent lab
- **abnormal_flag** — returns `1` when the most recent score falls outside `range_high` or `range_low` for the patient's procedure; otherwise `0`

### Demographic and Drug Exposure Predictors
`demographic_and_drug_exposure_predictors.sql` — Contains all fields from `Demographic_Predictors.sql`, plus the following drug exposure fields:
- **drug_concept_id** — concept ID of the given drug
- **ingredient_level** — main ingredient of the drug
- **component_level** — specific drug components
- **brand_level** — drug brand
- **cumulative_days_exposed** — cumulative days exposed to the given drug
- **exposed_0_30d** — rolling window exposure flag, 0–30 days from `index_date`
- **exposed_31_90d** — rolling window exposure flag, 31–90 days from `index_date`
- **exposed_91_180d** — rolling window exposure flag, 91–180 days from `index_date`

### Procedure Predictors
`Labs_Predictors.sql` — Returns procedure utilization metrics relative to each patient's most recent lab date. All queries return the following fields:
- **person_id** — patient identifier for joining tables
- **procedure_group_count_last_180_days** — count of distinct procedures in the 180 days before the patient's most recent lab
- **procedure_within_90_days** — returns `1` if the patient had any procedures within 90 days leading up to their most recent lab date; otherwise `0`

# Outcomes
### Outcome standardization methods
**Percentage formula**

$$
\text{Percentage} = \frac{\text{Raw Score}}{\text{Max Score}} \times 100
$$

**Relative cutoff score formula**

$$
\text{Relative Cutoff Score} = \begin{cases}
  -\dfrac{\text{Danger Line} - \text{Raw Score}}{\text{Danger Line}} & \text{if Raw Score} < \text{Danger Line} \\
  +\dfrac{\text{Raw Score} - \text{Danger Line}}{\text{Max Score} - \text{Danger Line}} & \text{if Raw Score} \geq \text{Danger Line}
\end{cases}
$$

Raw Score - The measurement_as_value given in the measurement table.

Max Score - The highest score that can be received on a given cognitive test.

Danger Line - The highest value of a cognitive test that points toward cognitive decline.


### Percentage Query Files
Each test has its own dedicated SQL file for querying standardized percentage based scores. All queries return a `patient_id`, `datetime`, 'measurement_as_value', and a standardized score, and rely on `ml.scale` to get the measurements for the specific test.

- **`MMSE.sql`** — Returns `patient_id`, `datetime`, `measurement_as_value`, and a percentage score for the Mini-Mental State Examination (MMSE).
- **`MOCA.sql`** — Returns `patient_id`, `datetime`,`measurement_as_value`, and a percentage score for the Montreal Cognitive Assessment (MoCA).
- **`Mini-Cog.sql`** — Returns `patient_id`, `datetime`,`measurement_as_value`, and a percentage score for the Mini-Cog assessment. 

### Relative Cutoff Score Files

These files query a relative cutoff score for each test — a normalized score centered on the clinical danger line, where negative values fall below the threshold and positive values fall above it. All queries return a `patient_id`, `datetime`, `measurement_as_value`, and a standardized score, and rely on `ml.scale` to get the measurements for the specific test.

- **`MMSE_Cutoff.sql`** — Returns  `patient_id`, `datetime`,`measurement_as_value`, and a relative cutoff 
  score for MMSE. 
- **`MOCA_Cutoff.sql`** — Returns `patient_id`, `datetime`,`measurement_as_value`, and a relative cutoff 
  score for MoCA. 
- **`Mini-Cog_Cutoff.sql`** — Returns `patient_id`, `datetime`,`measurement_as_value`, and a relative cutoff 
  score for Mini-Cog.
### Master Queries
These files combine results across all three tests into a single unified output using `UNION ALL`, making it easy to analyze or visualize all assessments together.


- **`Master_Percentage.sql`** — A union of `MMSE.sql`, `MOCA.sql`, and `Mini-Cog.sql`. Returns percentage scores for all three tests in a single result set, with a column identifying which test each row belongs to.
- **`Master_Cutoff.sql`** — A union of `MMSE_Cutoff.sql`, `MOCA_Cutoff.sql`, and `Mini-Cog_Cutoff.sql`. Returns relative cutoff scores for all three tests in a single result set, with a column identifying which test each row belongs to.
