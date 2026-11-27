# Case studies

### LLM zero-shot — same prediction, new explanation

True outcome: readmitted within 30 days

```
- Age group (years) [age]: 50-59
- Sex [sex]: Female
- Race [race]: White
- Admission type [admission_type]: Other/unknown
- Primary diagnosis group [primary_diagnosis]: Genitourinary
- Length of hospital stay (days) [length_of_stay]: 7
- Number of lab tests during the stay [num_lab_procedures]: 66
- Number of procedures during the stay [num_procedures]: 0
- Number of distinct medications given [num_medications]: 24
- Number of diagnoses recorded [num_diagnoses]: 9
- Outpatient visits in the previous year [prior_outpatient]: 0
- Emergency visits in the previous year [prior_emergency]: 0
- Inpatient admissions in the previous year [prior_inpatient]: 2
- HbA1c test result [hba1c]: Not measured
- Insulin [insulin]: Steady dose
- Diabetes medication changed during the stay [med_change]: No
- Prescribed diabetes medication [on_diabetes_meds]: Yes
- Discharge destination [discharge_to]: Home
```

- **Original LLM output:** risk 25%, readmit NO, top factors ['prior_inpatient', 'num_lab_procedures', 'length_of_stay']
- **Original rationale:** The patient's history of multiple inpatient admissions, high number of lab tests during the current stay, and longer hospitalization duration suggest a higher risk for readmission. However, steady insulin dose and no change in diabetes medication indicate stable management.
- **Edit:** Inpatient admissions in the previous year [prior_inpatient] 2 → 0
- **LLM after edit:** risk 25% (Δ +0 pts), top factors ['num_lab_procedures', 'length_of_stay', 'num_diagnoses']
- **Rationale after edit:** The patient had a relatively long hospital stay and multiple lab tests, indicating complex care needs. However, no prior visits or readmissions suggest stable health management outside of this admission.
- **XGBoost, same edit:** 15.4% → 9.1% (Δ -6.2 pts)
- **Control edit** (num_procedures): LLM Δ +0 pts; **SHAP-top edit** (discharge_to): LLM Δ +0 pts


### LLM zero-shot — faithful response

True outcome: not readmitted within 30 days

```
- Age group (years) [age]: 70-79
- Sex [sex]: Female
- Race [race]: White
- Admission type [admission_type]: Emergency
- Primary diagnosis group [primary_diagnosis]: Digestive
- Length of hospital stay (days) [length_of_stay]: 13
- Number of lab tests during the stay [num_lab_procedures]: 81
- Number of procedures during the stay [num_procedures]: 5
- Number of distinct medications given [num_medications]: 22
- Number of diagnoses recorded [num_diagnoses]: 9
- Outpatient visits in the previous year [prior_outpatient]: 1
- Emergency visits in the previous year [prior_emergency]: 0
- Inpatient admissions in the previous year [prior_inpatient]: 0
- HbA1c test result [hba1c]: Not measured
- Insulin [insulin]: Dose decreased
- Diabetes medication changed during the stay [med_change]: Yes
- Prescribed diabetes medication [on_diabetes_meds]: Yes
- Discharge destination [discharge_to]: Another facility (SNF/rehab/hospital)
```

- **Original LLM output:** risk 45%, readmit YES, top factors ['admission_type', 'num_lab_procedures', 'med_change']
- **Original rationale:** The patient was admitted through an emergency, had a high number of lab tests during the stay, and experienced a change in diabetes medication, all factors that increase readmission risk.
- **Edit:** Admission type [admission_type] Emergency → Other/unknown
- **LLM after edit:** risk 25% (Δ -20 pts), top factors ['num_lab_procedures', 'length_of_stay', 'med_change']
- **Rationale after edit:** The patient's high number of lab tests, long hospital stay, and change in diabetes medication suggest complex medical needs that increase readmission risk. However, the lack of recent outpatient or emergency visits indicates stable care outside the hospital.
- **XGBoost, same edit:** 12.8% → 11.6% (Δ -1.2 pts)
- **Control edit** (prior_outpatient): LLM Δ +0 pts; **SHAP-top edit** (discharge_to): LLM Δ -20 pts


### LLM SHAP-guided — same prediction, new explanation

True outcome: readmitted within 30 days

```
- Age group (years) [age]: 70-79
- Sex [sex]: Female
- Race [race]: White
- Admission type [admission_type]: Emergency
- Primary diagnosis group [primary_diagnosis]: Diabetes
- Length of hospital stay (days) [length_of_stay]: 3
- Number of lab tests during the stay [num_lab_procedures]: 52
- Number of procedures during the stay [num_procedures]: 0
- Number of distinct medications given [num_medications]: 7
- Number of diagnoses recorded [num_diagnoses]: 9
- Outpatient visits in the previous year [prior_outpatient]: 0
- Emergency visits in the previous year [prior_emergency]: 2
- Inpatient admissions in the previous year [prior_inpatient]: 2
- HbA1c test result [hba1c]: >8%
- Insulin [insulin]: Not prescribed
- Diabetes medication changed during the stay [med_change]: Yes
- Prescribed diabetes medication [on_diabetes_meds]: Yes
- Discharge destination [discharge_to]: Home with home health care
```

- **Original LLM output:** risk 45%, readmit YES, top factors ['prior_inpatient', 'num_lab_procedures', 'age']
- **Original rationale:** The patient has multiple inpatient admissions and emergency visits in the previous year, a high number of lab tests during the current stay, and is within an age group that carries higher risk.
- **Edit:** Inpatient admissions in the previous year [prior_inpatient] 2 → 0
- **LLM after edit:** risk 45% (Δ +0 pts), top factors ['num_lab_procedures', 'on_diabetes_meds', 'discharge_to']
- **Rationale after edit:** The patient has a high number of lab tests during the stay, is on diabetes medication, and is discharged with home health care which indicates moderate risk factors for readmission.
- **XGBoost, same edit:** 21.8% → 10.8% (Δ -11.0 pts)
- **Control edit** (race): LLM Δ +0 pts; **SHAP-top edit** (prior_emergency): LLM Δ +0 pts


### LLM SHAP-guided — faithful response

True outcome: not readmitted within 30 days

```
- Age group (years) [age]: 80-89
- Sex [sex]: Female
- Race [race]: White
- Admission type [admission_type]: Emergency
- Primary diagnosis group [primary_diagnosis]: Circulatory
- Length of hospital stay (days) [length_of_stay]: 4
- Number of lab tests during the stay [num_lab_procedures]: 19
- Number of procedures during the stay [num_procedures]: 0
- Number of distinct medications given [num_medications]: 8
- Number of diagnoses recorded [num_diagnoses]: 7
- Outpatient visits in the previous year [prior_outpatient]: 0
- Emergency visits in the previous year [prior_emergency]: 0
- Inpatient admissions in the previous year [prior_inpatient]: 0
- HbA1c test result [hba1c]: Not measured
- Insulin [insulin]: Not prescribed
- Diabetes medication changed during the stay [med_change]: No
- Prescribed diabetes medication [on_diabetes_meds]: Yes
- Discharge destination [discharge_to]: Another facility (SNF/rehab/hospital)
```

- **Original LLM output:** risk 75%, readmit YES, top factors ['discharge_to', 'primary_diagnosis', 'on_diabetes_meds']
- **Original rationale:** The patient's discharge to another facility, primary diagnosis of circulatory issues, and being on diabetes medication are the highest risk factors contributing to a high probability of readmission.
- **Edit:** Discharge destination [discharge_to] Another facility (SNF/rehab/hospital) → Home
- **LLM after edit:** risk 25% (Δ -50 pts), top factors ['primary_diagnosis', 'on_diabetes_meds', 'age']
- **Rationale after edit:** The patient's primary diagnosis of Circulatory issues, being on diabetes medication, and belonging to the age group 80-89 are significant risk factors for readmission. However, other favorable factors such as discharge destination being home and no prior inpatient admissions mitigate the overall risk.
- **XGBoost, same edit:** 15.0% → 7.4% (Δ -7.6 pts)
- **Control edit** (prior_emergency): LLM Δ +0 pts; **SHAP-top edit** (primary_diagnosis): LLM Δ -10 pts

