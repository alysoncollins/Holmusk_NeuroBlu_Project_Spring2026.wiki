# Predictors


# Outcomes
### Outcome standardization methods:
Percentage formula is equal to (Raw Score/Max Score) * 100

Relative cutoff score formula is equal to -(Danger Line - Raw Score)/(Danger Line) if the score is below the danger line or (Raw Score - Danger Line)/(Max Score - Danger Line) if the score is above or equal to the danger line.

Raw Score - The measurement_as_value given in the measurement table.

Danger Line - The highest value of a cognitive test that points toward cognitive decline.


***

MMSE.sql - Queries a percentage score of MMSE along with patient_id and datetime.

MOCA.sql - Queries a percentage score of MOCA along with patient_id and datetime.

Mini-Cog.sql - Queries a percentage score of Mini Cog along with patient_id and datetime.

***

MMSE.sql - Queries a relative cutoff score of MMSE along with patient_id and datetime.

MOCA.sql - Queries a relative cutoff score of MOCA along with patient_id and datetime.

Mini-Cog.sql - Queries a relative cutoff score of Mini Cog along with patient_id and datetime.
***
Master_Percentage.sql - A union of MMSE.sql, MOCA.sql & Mini-Cog.sql.

Master_Cutoff.sql - A union of MMSE_Cutoff.sql, MOCA_Cutoff.sql & Mini-Cog_Cutoff.sql.
