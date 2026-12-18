# <p align="center">Healthcare Data Visualization</p> 

This repository turns the cleaned healthcare dataset from Task 1 into four labeled Matplotlib charts, each paired with a one-sentence insight, followed by the three most important patterns.

## Files in This Repository

- `healthcare_charts.ipynb`: Jupyter / Google Colab notebook that loads your cleaned Task 1 CSV, creates all 4 required charts sorted largest to smallest, prints exact summary counts to cross-check against Task 1, and generates a one-sentence insight under each chart.
- `README.md`: Project overview, usage instructions, chart checklist, and pattern template.

## Charts Included

1. **Disease distribution** — Horizontal/vertical bar chart sorted from largest to smallest.
2. **Patient age distribution** — Histogram of patient ages with clear bin labels.
3. **Gender ratio** — Bar chart of patient counts and percentages sorted from largest to smallest.
4. **Medication usage** — Bar chart of medication counts sorted from largest to smallest.

## How to Run

1. Install dependencies: `pip install pandas numpy matplotlib jupyter`
2. Place your cleaned Task 1 CSV file in the repository folder (or upload it to Google Colab). If your filename differs from `cleaned_healthcare_data.csv`, update `DATA_PATH` in cell 2.
3. Run all cells from top to bottom. Each chart is also saved as a PNG inside `charts/`.
4. Verify the printed counts match your Task 1 summary before submitting.

## Three Most Important Patterns

After running the notebook, copy the printed summary bullets into your submission:

1. **Most common condition:** Top disease category and its share of all records.
2. **Age concentration:** Peak age bracket and overall median/mean age.
3. **Gender and medication split:** Largest gender group share and most frequently prescribed medication.
