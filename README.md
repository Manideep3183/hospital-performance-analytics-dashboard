# Hospital Performance Dashboard
## Tableau Visualization Dashboard : https://public.tableau.com/app/profile/manideep.reddy.patlolla/viz/HospitalPerformanceAnalyticsDashboard_17816331979230/HospitalPerformanceAnalyticsDashboard?publish=yes

An exploratory data analysis project for hospital performance reporting and dashboard preparation. The workspace centers on a single notebook, [notebooks/EDA.ipynb](notebooks/EDA.ipynb), which loads a patient-level hospital dataset, performs basic data quality checks, engineers a small set of derived categories, and generates publication-ready visualizations in the [images](images) folder.

## Project Goals

The analysis is designed to answer a practical set of questions:

- What does the patient population look like by age and gender?
- Which conditions appear most frequently in the dataset?
- How do treatment cost, length of stay, readmission, outcome, and satisfaction behave overall?
- Which conditions and patient groups appear to carry higher operational burden?

This makes the repository useful as a foundation for a hospital KPI dashboard or an executive summary of patient activity.

## Repository Structure

```text
Hospital_performance_dashboard/
├── data/
│   ├── hospital data analysis.csv
│   └── healthcare_cleaned.csv
├── images/
│   ├── age_group_distribution.png
│   ├── cost_by_age_group.png
│   ├── cost_by_condition.png
│   ├── cost_category_distribution.png
│   ├── cost_vs_length_of_stay.png
│   ├── gender_distribution.png
│   ├── length_of_stay_distribution.png
│   ├── outcome_by_condition.png
│   ├── patient_outcomes.png
│   ├── patient_satisfaction.png
│   ├── patients_by_condition.png
│   ├── readmission_analysis.png
│   ├── readmission_by_condition.png
│   ├── satisfaction_by_condition.png
│   └── satisfaction_by_outcome.png
├── notebooks/
│   ├── EDA.ipynb
│   └── healthcare_cleaned.csv
├── tableau/
├── README.md
└── requirements.txt
```

## Dataset Overview

The primary dataset is [data/hospital data analysis.csv](data/hospital%20data%20analysis.csv). The notebook reads it into a pandas DataFrame and works with 984 patient records and 10 original fields:

- `Patient_ID`
- `Age`
- `Gender`
- `Condition`
- `Procedure`
- `Cost`
- `Length_of_Stay`
- `Readmission`
- `Outcome`
- `Satisfaction`

The notebook reports no missing values in the source data and drops duplicates before creating derived fields.

## Notebook Workflow

The notebook follows a straightforward EDA sequence:

1. Import pandas, numpy, matplotlib, and seaborn.
2. Load the hospital dataset from disk.
3. Inspect the first rows, schema, dimensions, summary statistics, and null counts.
4. Remove duplicates.
5. Create `Age_Group` using age bins.
6. Create `Cost_Category` using cost bins.
7. Produce univariate charts for demographic, operational, and outcome variables.
8. Save a cleaned copy of the dataset.
9. Save all figures into the `images` directory.

The notebook also includes a few relationship views near the end, such as cost versus length of stay, satisfaction by outcome, readmission by condition, and outcome distribution by condition.

## Key Findings From the EDA

### Dataset quality

- The dataset is compact and clean at the surface level, with 984 rows and no missing values.
- Duplicate removal is included, which is a sensible first preprocessing step.

### Patient profile

- Gender is fairly balanced, with a slight female majority.
- Age is concentrated in middle-aged and older adults.
- The age summary suggests the dataset is centered around adult inpatient activity rather than pediatric care.

### Cost and utilization

- Treatment cost is right-skewed, with a mean higher than the median.
- Length of stay is relatively high and spans a wide range, which signals substantial variation in utilization.
- The condition cost ranking is strongly ordered, with higher-acuity conditions such as cancer and cardiovascular events at the top.

### Clinical and experience metrics

- Readmission is meaningful, at roughly one quarter of all cases.
- Outcomes are mostly `Recovered` or `Stable`, indicating the dataset is oriented around non-fatal discharge states.
- Satisfaction scores cluster around the upper-middle range, with a mean near 3.6 out of 5.

### Condition distribution

- Conditions are distributed almost evenly, which suggests the dataset may be synthetic or intentionally balanced.
- That balance is useful for comparison charts, but it is less representative of a real hospital case mix.

## Generated Visualizations

The notebook exports the following charts into [images](images):

- [age_group_distribution.png](images/age_group_distribution.png)
- [cost_by_age_group.png](images/cost_by_age_group.png)
- [cost_by_condition.png](images/cost_by_condition.png)
- [cost_category_distribution.png](images/cost_category_distribution.png)
- [cost_vs_length_of_stay.png](images/cost_vs_length_of_stay.png)
- [gender_distribution.png](images/gender_distribution.png)
- [length_of_stay_distribution.png](images/length_of_stay_distribution.png)
- [outcome_by_condition.png](images/outcome_by_condition.png)
- [patient_outcomes.png](images/patient_outcomes.png)
- [patient_satisfaction.png](images/patient_satisfaction.png)
- [patients_by_condition.png](images/patients_by_condition.png)
- [readmission_analysis.png](images/readmission_analysis.png)
- [readmission_by_condition.png](images/readmission_by_condition.png)
- [satisfaction_by_condition.png](images/satisfaction_by_condition.png)
- [satisfaction_by_outcome.png](images/satisfaction_by_outcome.png)

These figures provide a compact visual story for a dashboard or slide deck:

- Distribution plots show the shape of age, cost, stay length, and satisfaction.
- Count plots compare gender, readmission, outcomes, and condition frequency.
- Bar and box charts show how cost, satisfaction, and readmission vary across clinical categories.

## Cleaned Data Outputs

The notebook writes cleaned data to two locations:

- [data/healthcare_cleaned.csv](data/healthcare_cleaned.csv)
- [notebooks/healthcare_cleaned.csv](notebooks/healthcare_cleaned.csv)

If you want a single canonical output, keep the `data/` copy and remove the notebook-local export.

## Environment Setup

This project targets Python 3.10+.

Install the dependencies with:

```bash
pip install -r requirements.txt
```

## How To Run The Notebook

1. Open the workspace in VS Code.
2. Open [notebooks/EDA.ipynb](notebooks/EDA.ipynb).
3. Select a Python kernel with the packages listed in `requirements.txt`.
4. Run the cells from top to bottom.

## Important Implementation Notes

- The notebook currently uses absolute file paths tied to the author’s local machine. If you move the project, update those paths to relative paths or workspace-root-based paths.
- The `Age_Group` binning is useful for summarization, but the final bucket label should be checked if you want a strict `65+` interpretation.
- The dataset appears highly regular in several places, so conclusions should be treated as descriptive rather than inferential.

## Suggested Next Step

The natural next improvement is a multivariate analysis layer, especially:

- cost versus length of stay by condition,
- readmission rate by condition or age group,
- satisfaction versus outcome,
- and a correlation or grouped summary table for operational metrics.

That would make the notebook more suitable for a decision-ready hospital performance dashboard.
