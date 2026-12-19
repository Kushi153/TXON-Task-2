# TXON_02 — EDA & Feature Insights

**Intern:** Buddha Ravi Teja  
**Internship:** TXON Data Science Internship (1–30 December 2026)  
**Task 2:** Exploratory Data Analysis (EDA) & Feature Insights

## Objective

Explore the cleaned diabetes dataset from Task 1, find patterns between features and the target, and write the top 3 insights. This EDA decides which features matter most for the machine learning model in Task 3.

## Dataset

**Pima Indians Diabetes dataset (cleaned in Task 1)** — 768 patients, 9 columns. Outcome: 1 = diabetic (268 patients, 34.9%), 0 = not diabetic (500 patients, 65.1%).

## Files in this repository

| File | What it is |
|---|---|
| `diabetes-cleaned.csv` | Cleaned dataset from Task 1 |
| `TXON_02_eda_feature_insights.ipynb` | Jupyter notebook with the full EDA, step by step |
| `correlation_heatmap.png` | Visual 1 — Correlation heatmap |
| `glucose_bmi_scatter.png` | Visual 2 — Glucose vs BMI scatter plot |
| `box_plots_by_outcome.png` | Visual 3 — Box plots by Outcome |
| `README.md` | This file |

## EDA process

1. **Load** — Read `diabetes-cleaned.csv`. Shape: `(768, 9)`.
2. **Correlation heatmap** — Checked how every column moves with every other column.
3. **Scatter plot** — Glucose vs BMI, coloured by Outcome. One dot is one patient.
4. **Box plots** — Glucose, BMI and Age compared between diabetic and not diabetic groups.
5. **Group-by** — Average value of every feature for each Outcome group.
6. **Top 3 insights** — Written below.

## Results

Correlation with Outcome (strongest first):

| Feature | Correlation with Outcome |
|---|---:|
| Glucose | 0.49 |
| BMI | 0.31 |
| Age | 0.24 |
| Pregnancies | 0.22 |
| SkinThickness | 0.21 |
| Insulin | 0.20 |
| DiabetesPedigreeFunction | 0.17 |
| BloodPressure | 0.17 |

Group averages:

| Feature | Not diabetic (0) | Diabetic (1) |
|---|---:|---:|
| Glucose | 110.7 | 142.1 |
| BMI | 30.9 | 35.4 |
| Age | 31.2 | 37.1 |
| Pregnancies | 3.3 | 4.9 |
| Insulin | 127.8 | 164.7 |
| BloodPressure | 70.9 | 75.1 |

## Visuals

### 1. Correlation heatmap

![Correlation heatmap](correlation_heatmap.png)

### 2. Glucose vs BMI — scatter plot

![Glucose vs BMI scatter plot](glucose_bmi_scatter.png)

### 3. Box plots by Outcome

![Box plots by Outcome](box_plots_by_outcome.png)

## Top 3 insights

1. **Glucose is the strongest signal.** Correlation with Outcome is about 0.49, and mean Glucose is 142.1 for diabetic vs 110.7 for not diabetic patients.
2. **BMI and Age also matter.** BMI correlation is about 0.31 (35.4 vs 30.9) and diabetic patients are older on average (37.1 vs 31.2 years).
3. **Some features move together.** Pregnancies–Age (about 0.54) and SkinThickness–BMI (about 0.54) are strongly related, so they carry overlapping information for the model in Task 3.

## Tools used

- Python 3.14.10 (py314)
- Pandas
- NumPy
- Seaborn
- Matplotlib
- Jupyter Notebook

## How to run

1. Keep the notebook and `diabetes-cleaned.csv` in the same folder.
2. Run the notebook cells in order, from Step 0 to Step 5.
