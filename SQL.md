# Predictors
`Demographic_Predictors.sql`
- **person_id** — displays patient's id for later combining tables
- **age_at_index** — patients age when they were diagnosed
- **sex** — patient's sex
- **race** — patient's race
- **ethnicity** — patient's ethnicity
- **index_date** — date at which patient was diagnosed

`Labs_Predictors.sql`
- **person_id** — displays patient's id for later combining tables
- **measurement_concept_id** — concept id for given lab
- **measurement_procedure_concept_name** — name of procedure being preformed
- **most_recent_score** — most recent resulting score of lab
- **previous_score** — previous lab score
- **rolling_mean_90d** — rolling 90 day mean of most recent lab
- **rolling_median_90d** — rolling 90 day median of most recent lab
- **abnormal_flag** — returns 1 when most recent score is outside of the given range_high and range_low of the patient's procedure. Otherwise is 0.

`demographic_and_drug_exposure_predictors.sql`
Contains the contents of `Demographic_Predictors.sql` as well as:
- **drug_concept_id** — concept id of the given drug
- **ingredient_level** — main ingredient of drug
- **component_level** — specific drug components
- **brand_level** — drug brand
- **cumulative_days_exposed** — cumulative days exposed to given drug
- **exposed_0_30d** — rolling window exposure flag 0 to 30 from `index_date`
- **exposed_31_90d** — rolling window exposure flag 31 to 90 from `index_date`
- **exposed_91_180d** — rolling window exposure flag 91 to 180 from `index_date`

`Labs_Predictors.sql`
- **person_id** — displays patient's id for later combining tables
- **procedure_group_count_last_180_days** — counts number of distinct procedures within the 180 days before their most recent lab
- **procedure_within_90_days** — returns 1 if patient had any procedures within 90 days leading up to their most recent lab date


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
