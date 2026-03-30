# Predictors


# Outcomes
### Outcome standardization methods:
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
