# Student Performance EDA and Duka Electronics Board Report

## Project Overview

This project applies exploratory data analysis (EDA), data visualisation, and business reporting to two datasets. It demonstrates how data can be transformed into meaningful insights to support evidence-informed decision-making.

The project consists of two engagements:

1. **Engagement 1 – Student Performance Analysis:** Explores student academic performance to identify learners potentially at risk and examine factors associated with academic outcomes.
2. **Engagement 2 – Duka Electronics Board Report:** Analyses sales performance from January to June 2026 and presents business insights and recommendations to guide decisions for July to December 2026.

## Repository Structure

```text
├── README.md
├── .gitignore
├── requirements.txt
├── generate_data.py
├── student_eda.ipynb
├── board_report.ipynb
├── dashboard.md
├── figures/
└── reports/
```

## Engagement 1: Student Performance Analysis

### Objective

To examine student performance across six counties, identify learners at risk of poor academic performance, and investigate associations between academic outcomes, attendance, study hours, gender, and school type.

### Dataset

The synthetic dataset contains 1,200 student records generated using NumPy's random number generator with seed 55.

Key variables include:
- County
- School type
- Gender
- Attendance rate
- Study hours
- Mathematics, English, and Science scores

### Key Findings

1. **Academic performance distribution:** 56% of students were in the Meeting category, 35.75% were Exceeding expectations, and 8.25% (99 students) were classified as At Risk.
2. **County-level variation:** Nairobi recorded the highest proportion of At Risk students (9.24%), while Nakuru recorded the lowest (6.44%).
3. **Study hours and performance:** Study hours had the strongest positive correlation with average academic scores (r = 0.704).
4. **School-type differences:** Private-school students recorded a higher mean average score (76.01) than public-school students (70.46), a difference of approximately 5.55 points.
5. **Attendance and performance:** Attendance rate had a positive correlation with average academic scores (r = 0.359).

### Recommendations

- Strengthen early identification and targeted academic support for learners at risk, with particular attention to counties recording higher proportions of at-risk students.
- Investigate subject-specific learning needs, particularly in Science, and promote interventions that support consistent attendance and effective study habits.

### Limitations

The analysis uses synthetic data and therefore does not represent actual student records or establish real-world county performance. The available variables are limited, and the observed relationships do not establish causation. Potential outliers in study hours were retained for analysis.

### Notebook and Visualisations

See `student_eda.ipynb` for the full analysis and the `figures/` directory for the associated visualisations.

## Engagement 2: Duka Electronics Board Report

*To be completed following the sales analysis and development of the board report.*

This section will present:
- Sales performance from January to June 2026.
- Revenue trends and business performance across branches, products, and sales channels.
- Key findings and recommendations for July to December 2026.
- A one-page visual board report.

## Tools and Technologies

- Python
- Google Colab
- Pandas
-
