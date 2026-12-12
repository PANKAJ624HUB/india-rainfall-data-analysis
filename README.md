# India Rainfall Data Analysis (1901–2015)

## Project Overview

This project explores historical rainfall patterns across India from 1901 to 2015 using Python.

The objective is to understand annual, monthly, and seasonal rainfall patterns, examine long-term trends, and perform statistical analysis on historical rainfall data.

## Dataset

- **Source:** Government of India Open Government Data
- **Coverage:** 1901–2015
- **Geographical scope:** All-India rainfall
- **Records:** 115 years
- **Format:** CSV
- **Unit:** Millimetres (mm)

The dataset contains monthly, seasonal, and annual rainfall measurements.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Jupyter Notebook

## Project Workflow

1. Data loading and inspection
2. Data quality assessment and validation
3. Data cleaning and preparation
4. Exploratory Data Analysis (EDA)
5. Monthly and seasonal rainfall analysis
6. Decade-wise rainfall comparison
7. Outlier identification
8. Long-term trend analysis
9. Statistical analysis
10. Exporting charts and reports

## Key Findings

- July has the highest average monthly rainfall.
- December has the lowest average monthly rainfall.
- The June–September season contributes approximately 75.3% of average annual rainfall.
- The highest annual rainfall was recorded in 1917 (1,480.3 mm).
- The lowest annual rainfall was recorded in 2002 (920.8 mm).
- Linear regression indicates a slight negative trend, but the trend is not statistically significant (p-value: 0.3423).

These findings describe the historical dataset and should not be interpreted as proof of future rainfall patterns.

## Statistical Analysis

Linear regression and Kendall's rank correlation were used to investigate long-term rainfall trends.

The analysis found a slight negative fitted slope, but there was insufficient statistical evidence of a significant long-term trend.

## Project Structure

```text
Rainfall_Analysis/
│
├── README.md
├── requirements.txt
├── rainfall_analysis.ipynb
├── dataset/
├── images/
└── reports/
```

## How to Run

1. Clone this repository.
2. Install the required Python libraries.
3. Open the project folder.
4. Launch Jupyter Notebook.
5. Open `rainfall_analysis.ipynb`.
6. Run all cells.

Install dependencies using:

```bash
pip install -r requirements.txt
```

## Limitations

- The dataset represents all-India rainfall, not individual states or meteorological subdivisions.
- The analysis is limited to the available historical data from 1901 to 2015.
- Statistical outliers do not automatically indicate droughts or floods.
- The analysis identifies historical patterns and does not forecast future rainfall.

## Data Source

Government of India Open Government Data Portal:

https://data.gov.in/catalog/rainfall-india

## Author

Pankaj Thakur

Data Analytics Portfolio Project
