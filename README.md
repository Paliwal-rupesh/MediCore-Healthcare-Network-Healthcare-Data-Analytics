# MediCore Healthcare Network: Healthcare Data Analytics

An end-to-end analysis of appointments, doctors, patients and billing for a fictional multi-specialty hospital network, built with **Python (Pandas, Matplotlib, Seaborn)**. The project turns four normalized tables into decision-ready findings for hospital management: where demand sits, where patients wait, where appointments are lost, and how billing, coverage and out-of-pocket costs are distributed.

> **Synthetic data notice:** all records are synthetic and created for education. They do not describe real patients, doctors or hospitals, and nothing here should be used to support clinical or operational decisions in a real setting.

---

## Table of contents
1. [Business context](#business-context)
2. [Dashboard preview](#dashboard-preview)
3. [Dataset](#dataset)
4. [Repository structure](#repository-structure)
5. [Workflow](#workflow)
6. [Requirements covered](#requirements-covered)
7. [Key findings](#key-findings)
8. [KPI definitions](#kpi-definitions)
9. [Data quality notes](#data-quality-notes)
10. [Assumptions and limitations](#assumptions-and-limitations)
11. [Privacy and ethics](#privacy-and-ethics)
12. [How to reproduce](#how-to-reproduce)

---

## Business context

MediCore Healthcare Network wants an evidence-led view of patient demand, appointment efficiency, doctor workload, financial patterns and service use. Each analysis is framed as a stakeholder request (for example, the Department Planning Team, the Finance Controller or the COO), with a defined metric, a stated denominator, an interpretation, a recommendation to investigate or pilot, and the limits of what the data can show.

## Dashboard preview

![MediCore monthly management dashboard, January to December 2025](images/MediCore_Dashboard.png)

*Monthly management dashboard (requirement G06): six headline KPIs with sample sizes, monthly demand and billing, no-show rate by quarter, load and wait by hour, workload per doctor by department, and the split of billed amounts between insurance coverage and patient out-of-pocket. Synthetic data. Billed amounts are not cash collected or profit.*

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

> Adjust the names below to match your repository.

```
.
├── README.md
├── Hospital_Management_Analysis.ipynb        # full analysis notebook (runs top to bottom)
├── Healthcare_Data_Analytics_Dataset.xlsx    # source workbook (unchanged)
├── images/
│   └── MediCore_Dashboard.png                # dashboard shown in this README (G06)
├── outputs/
│   ├── Monthly_KPIs.xlsx / .csv              # monthly KPI table (F09)
│   └── charts/                               # exported figures
└── requirements.txt
```

## Workflow

1. **Load and inspect** all four sheets: shapes, columns, dtypes, null patterns.
2. **Validate** keys and joins: unique primary keys, no orphan foreign keys, row counts before and after every merge (`validate=` on each `merge`), and billing arithmetic.
3. **Define** each KPI with an explicit denominator before calculating it.
4. **Build analysis frames** with deliberate joins; assert that no rows are gained or lost.
5. **Analyse and visualise** with groupby, crosstab/pivot, descriptive statistics and charts that carry sample sizes.
6. **Interpret** patterns, separate observations from hypotheses, and state limitations.
7. **Recommend** actions framed as investigations or pilots, not guaranteed fixes.

## Requirements covered

> Edit this table to match exactly what is in your notebook.

| Module | Requirement | Topic |
|---|---|---|
| A. Demographics and demand | A01 | Patient demographic profile |
| | A07 | Department demand ranking (visits vs unique patients) |
| | A08 | Monthly and quarterly demand trend |
| | A09 | City-by-age profile (small groups suppressed) |
| | A10 | Registration cohorts and time to first visit |
| B. Appointment operations | B06 | Completion rate by appointment type |
| | B07 | Consultation duration by appointment type |
| | B08 | Hour-of-day load vs waiting time |
| D. Financial analytics | D01 | Monthly billing trend |
| | D02 | Bill and treatment cost by department |
| | D03 | Insurance coverage ratio |
| F. Advanced analytics | F09 | Reusable monthly KPI table (exported) |
| G. Executive reporting | G01 | Executive scorecard (8 KPIs) |
| | G02 | Ranked issue brief |
| | G03 | Staffing review proposal |
| | G04 | Appointment-journey recommendations |
| | G05 | Billing, coverage and out-of-pocket summary |
| | G06 | Management dashboard |
| | G07 | Department improvement proposal (General Medicine) |
| | G08 | Privacy, synthetic data and limitations |

## Key findings

All figures are from the synthetic 2025 dataset.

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
- The no-show rate rose from 3.5% in Q1 to about 10% in Q2 to Q4 (a difference unlikely to be chance).

**Finance (billed amounts, not cash collected)**
- Total billed: INR 1,391,550 across 360 completed visits (average INR 3,865).
- Insurance covers 44.7% of billed amounts; patients are responsible for 55.3%.
- Private, Employer and Government coverage ratios are almost identical (about 59 to 60%). Self-Pay patients are 24% of visits but 45% of out-of-pocket spend.
- Monthly billing tracks completed-visit volume closely; the average bill stays within a narrow range.
- Department bill differences come mainly from consultation fees, not treatment cost.

**Recommendations (to investigate or pilot)**
1. Pilot appointment reminders (starting in Orthopedics and General Medicine) to address rising no-shows.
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

Checks run and issues found while validating the data:

- All primary keys are unique; no orphan `Patient_ID` or `Doctor_ID`; medical records exist for exactly the completed appointments.
- **92 of 500 appointments (18.4%) are dated before the patient's registration date.** Registration date is therefore not used as a reliable "start" date, and registration-cohort figures only count appointments on or after registration.
- Doctor `Shift` labels do not line up with appointment times, so shift is not used as a roster.
- `Test_Ordered` contains the text value `None` (119 records). Pandas reads this as missing by default; read the sheet with `keep_default_na=False` or treat it explicitly.
- The `Patients` sheet contains an empty `Experience_Years` column that is not part of that sheet's data dictionary; it is ignored.
- Wait time, duration and rating are blank for non-completed appointments by design; they are kept as nulls and never filled with zero.

## Assumptions and limitations

- Synthetic data for a single year: patterns describe this sample only and cannot be generalised to a real population or confirmed as seasonal.
- Small groups: departments have 2 to 3 doctors, most cities have 2 to 6 patients, and some monthly or quarterly figures rest on small counts. Small groups are reported but not interpreted.
- No rosters, clinic hours, slot templates, capacity, costs, payments or claims data are available, so the analysis shows demand and workload, not capacity utilization, profitability or collections.
- Insurance type is recorded at patient level, not per claim.
- Findings are associations, not causes. Recommendations are hypotheses that need validation with real operational data.

## Privacy and ethics

- All patient and doctor records are synthetic; there is no attempt to identify real individuals and the workbook must not be combined with external personal data.
- Results are reported at group level (department, city, insurance type, age band); individual doctors are not ranked or judged.
- Diagnosis, recovery, readmission and similar fields are simulated categories, not clinical evidence. No treatment or clinical recommendations are made.

## How to reproduce

```bash
git clone <your-repo-url>
cd <your-repo-folder>
python -m venv .venv
source .venv/bin/activate        # on Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook Hospital_Management_Analysis.ipynb
```

Place `Healthcare_Data_Analytics_Dataset.xlsx` in the same folder as the notebook and run all cells from top to bottom.

**`requirements.txt`**
```
pandas
numpy
matplotlib
seaborn
openpyxl
scipy        # optional: used for significance checks inside try/except blocks
jupyter
```

## Author

**[Your Name]**: [GitHub profile](https://github.com/your-username) | [LinkedIn](https://www.linkedin.com/in/your-profile)

*Educational project using a synthetic dataset. No license is implied for the dataset; add a license for your own code if you wish to share it.*
