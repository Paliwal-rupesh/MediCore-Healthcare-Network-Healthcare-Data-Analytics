# MediCore Healthcare Network: Hospital Management Analytics

A data analytics project on a fictional multi-specialty hospital network, built with **Python (Pandas, Matplotlib, Seaborn)** in a Jupyter notebook. It joins four normalized tables (patients, doctors, appointments, medical records) and turns them into evidence-based answers for hospital management: where demand sits, where patients wait, where appointments are lost, and how billing, insurance coverage and out-of-pocket costs are distributed.

## Dashboard

![MediCore monthly management dashboard, January to December 2025](MediCore_Dashboard.png)

*Monthly management dashboard: six headline KPIs with sample sizes, monthly demand and billing, no-show rate by quarter, load and waiting time by hour, workload per doctor by department, and the split of billed amounts between insurance coverage and patient out-of-pocket. Billed amounts are not cash collected or profit.*

## Contents
1. [Project overview](#project-overview)
2. [Dataset](#dataset)
3. [Repository structure](#repository-structure)
4. [Approach](#approach)
5. [Business requirements covered](#business-requirements-covered)
6. [Key findings](#key-findings)
7. [KPI definitions](#kpi-definitions)
8. [Data quality notes](#data-quality-notes)
9. [Assumptions and limitations](#assumptions-and-limitations)
10. [Privacy and ethics](#privacy-and-ethics)
11. [Author](#author)

## Project overview

Each analysis is written as a stakeholder request (for example the Department Planning Team, the Finance Controller or the COO) and follows the same pattern: a defined metric with a stated denominator, a chart or table, a short interpretation, a recommendation framed as something to investigate or pilot, and the limits of what the data can show.

**Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook, Excel.

## Dataset

One Excel workbook with four related sheets covering **January to December 2025**.

| Sheet | Rows | Primary key | Contents |
|---|---|---|---|
| `Patients` | 100 | `Patient_ID` | Demographics, location, registration date, insurance type, chronic-condition flag |
| `Doctors` | 20 | `Doctor_ID` | Department, specialization, experience, consultation fee, shift, branch |
| `Appointments` | 500 | `Appointment_ID` | Patient and doctor links, schedule, status, wait time, duration, rating, admission flag |
| `Medical_Records` | 360 | `Medical_Record_ID` | One record per completed appointment: diagnosis, tests, treatment, billing |

**Relationships:** Patients (1) to Appointments (many) on `Patient_ID`; Doctors (1) to Appointments (many) on `Doctor_ID`; Appointments (1) to Medical_Records (0 or 1) on `Appointment_ID`. Cancelled, rescheduled and no-show appointments have no medical record.

## Repository structure

```
.
├── README.md
├── Hospital_Management_Analysis.ipynb        # full analysis notebook
├── Healthcare_Data_Analytics_Dataset.xlsx    # source workbook (unchanged)
└── MediCore_Dashboard.png                    # dashboard image shown above
```

## Approach

1. **Load and inspect** all four sheets: shapes, columns, data types and null patterns.
2. **Validate** keys and joins: unique primary keys, no orphan foreign keys, row counts before and after every merge (`validate=` on each `merge`), and the billing arithmetic.
3. **Define** each KPI and its denominator before calculating it.
4. **Analyse** with groupby, crosstab and pivot tables, descriptive statistics and correlation, using completed appointments for waits, durations, ratings and billing.
5. **Visualise** with charts that carry sample sizes and a clear takeaway.
6. **Interpret and recommend**, separating observations from hypotheses that need operational validation.

## Business requirements covered

61 stakeholder requirements across seven modules.

| Module | Requirements |
|---|---|
| **A. Patient demographics and demand** | A01 patient profile, A02 demand by age group, A03 patients and visits by location, A04 first vs repeat visits, A05 chronic vs non-chronic use, A06 insurance mix, A07 department demand ranking, A08 monthly and quarterly demand, A09 city-by-age profile |
| **B. Appointment operations** | B01 status KPIs, B03 outcomes by booking channel, B04 wait-time distribution and peaks, B06 completion by appointment type, B07 duration by appointment type, B09 weekday vs weekend, B10 follow-up profile, B11 ratings summary |
| **C. Doctor and department performance** | C01 doctor workload, C02 department scorecard, C03 duration by specialty, C04 shift workload and waits, C05 doctor ratings with sample sizes, C06 demand vs wait matrix, C07 experience vs workload and ratings, C09 workload outliers, C10 shift demand trend |
| **D. Financial analytics** | D01 monthly billing, D02 bill and treatment cost by department, D03 coverage ratio, D04 out-of-pocket by insurance type, D07 billing by treatment type, D08 high-bill review list, D09 coverage by payer, D10 consultation fee vs bill |
| **E. Medical service patterns** | E01 diagnosis frequency, E02 test-ordering mix, E03 diagnosis by treatment, E04 recovery status, E05 admission rate and length of stay, E07 readmission flags, E08 service use by age and chronic flag, E09 test ordering by department, E10 prescription counts |
| **F. Advanced analytics** | F01 merged analysis frame, F02 correlation heatmap, F03 channel, type and period outcomes, F04 factors linked to ratings, F05 month-by-department heatmap, F06 branch comparison, F07 demand and wait priority grid, F08 validation and QA log, F09 monthly KPI table |
| **G. Executive reporting** | G01 scorecard, G02 ranked issue brief, G03 staffing review proposal, G04 appointment-journey recommendations, G05 financial summary, G06 management dashboard, G07 department improvement proposal, G08 privacy and limitations, G09 sponsor briefing |

## Key findings

All figures come from the synthetic 2025 dataset.

**Demand and completion**
- 500 appointments were scheduled; 360 (72.0%) were completed, 62 cancelled (12.4%), 43 no-shows (8.6%) and 35 rescheduled (7.0%).
- The second half of the year had about 28% more scheduled appointments than the first (281 vs 219).
- **General Medicine serves the most patients** (50 unique patients, 70 completed visits), followed by Pediatrics and Cardiology.
- General Medicine (35.0) and Pediatrics (28.5) carry the most completed visits per doctor, with two doctors each, against 12.7 to 17.0 in other departments. This is workload, not capacity utilization.

**Waits and experience**
- Average wait is 27.2 minutes and average rating is 3.98 out of 5, both flat across the year.
- Waits peak at 10:00 and 17:00 to 18:59 (about 33 minutes vs 24 elsewhere). Visits waiting over 45 minutes are much more likely to be rated 3 or below.
- Outcomes, waits and ratings are similar across booking channels, so channel-specific redesign is not supported by the data.

**No-shows**
- The no-show rate rose from 3.5% in Q1 to about 10% in Q2 to Q4, a difference unlikely to be chance.

**Finance (billed amounts, not cash collected)**
- Total billed: INR 1,391,550 across 360 completed visits (average INR 3,865).
- Insurance covers 44.7% of billed amounts; patients are responsible for 55.3%.
- Private, Employer and Government coverage ratios are almost identical (about 59 to 60%). Self-Pay patients account for 24% of visits but 45% of out-of-pocket spend.
- Monthly billing tracks completed-visit volume closely, and the average bill stays in a narrow range.
- Differences in average bill between departments come mainly from consultation fees, not treatment cost.

**Recommendations (to investigate or pilot)**
1. Pilot appointment reminders, starting in Orthopedics and General Medicine, to address rising no-shows.
2. Pilot a peak-hour booking rebalance in General Medicine, after confirming real doctor rosters.
3. Review whether Self-Pay patients could benefit from coverage or payment support.

## KPI definitions

| KPI | Definition | Denominator |
|---|---|---|
| Scheduled appointments | All appointments in the period | n/a |
| Completion rate | Completed / scheduled | All scheduled appointments |
| No-show rate | No-shows / scheduled | All scheduled appointments |
| Average wait, duration, rating | Mean over completed visits | Completed visits only |
| Completed visits per doctor | Completed visits / doctors assigned | Doctors in the department (workload, not capacity utilization) |
| Total billed | Sum of `Billing_Amount` | Completed visits with a medical record |
| Coverage ratio | Total coverage / total billed | Sum over sum, not an average of row ratios |
| Admission rate | Completed visits with admission required / completed visits | Completed visits |

Billing equals the assigned doctor's consultation fee plus treatment cost, and also equals insurance coverage plus patient out-of-pocket. Both identities hold for all 360 records. **Billed amount is not cash collected, revenue received, margin or profit.**

## Data quality notes

- All primary keys are unique, there are no orphan `Patient_ID` or `Doctor_ID` values, and medical records exist for exactly the completed appointments.
- **92 of 500 appointments (18.4%) are dated before the patient's registration date.** Registration date is therefore not treated as a reliable start date, and registration-based figures only count appointments on or after registration.
- Doctor `Shift` labels do not line up with appointment times, so shift is not used as a roster.
- `Test_Ordered` contains the text value `None` (119 records). Pandas reads this as missing by default, so it is read with `keep_default_na=False` or handled explicitly.
- The `Patients` sheet contains an empty `Experience_Years` column that is not part of that sheet's data dictionary and is ignored.
- Wait time, duration and rating are blank for non-completed appointments by design; they are kept as nulls and never filled with zero.

## Assumptions and limitations

- Synthetic data for a single year: patterns describe this sample only and cannot be generalised to a real population or confirmed as seasonal.
- Small groups: departments have 2 to 3 doctors, most cities have 2 to 6 patients, and some monthly or quarterly figures rest on small counts. Small groups are reported but not interpreted.
- No rosters, clinic hours, slot templates, capacity, costs, payments or claims data are available, so the analysis shows demand and workload, not capacity utilization, profitability or collections.
- Insurance type is recorded at patient level, not per claim.
- Findings are associations, not causes. Recommendations are hypotheses that need validation with real operational data.

## Privacy and ethics

- All patient and doctor records are synthetic; there is no attempt to identify real individuals, and the workbook must not be combined with external personal data.
- Results are reported at group level (department, city, insurance type, age band); individual doctors are not ranked or judged.
- Diagnosis, recovery, readmission and similar fields are simulated categories, not clinical evidence. No treatment or clinical recommendations are made.

## Author

**[Rupesh Paliwal]** | [GitHub](https://github.com/Paliwal-rupesh) | [LinkedIn]( linkedin.com/in/rupesh-paliwal-406b06134)

*Educational project using a synthetic dataset.*
