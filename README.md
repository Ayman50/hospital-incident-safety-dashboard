# Hospital Incident Safety Dashboard (Python)

A healthcare analytics project that simulates a hospital incident reporting dataset and builds a simple safety dashboard to help Quality & Patient Safety teams identify high-risk departments and monitor incident trends over time.

## Overview

Many hospitals collect incident reports, but the data often remains locked in spreadsheets with limited visibility for decision-makers. This project demonstrates how raw incident logs can be transformed into a clear dashboard that answers practical patient safety questions.

## Problem

Quality and Risk teams need fast answers to questions such as:

- Which departments generate the highest number of incidents?
- Where are High and Sentinel events concentrated?
- How does incident volume change month by month?
- Which areas may require deeper review or corrective action?

## Solution

This project builds a synthetic 2025 hospital incident dataset and analyzes it using Python.

The dashboard focuses on three core views:

1. **Incidents by Department and Severity**  
   A stacked bar chart shows how incidents are distributed across departments and severity levels.

2. **High-Severity Hotspots**  
   High and Sentinel incidents can be filtered to identify the departments with the greatest operational risk.

3. **Monthly Incident Trend**  
   A monthly line chart tracks incident volume across the year to highlight spikes and trend changes.

## Dataset

The dataset is fully synthetic and created for portfolio demonstration purposes only. It does not contain any real patient information.

Each row represents one incident record with fields such as:

- `incident_id`
- `incident_date`
- `department`
- `incident_type`
- `severity`
- `harm_level`
- `reported_by_role`
- `report_delay_hours`
- `status`

Included hospital departments:

- ER
- ICU
- OR
- Inpatient Ward
- Pharmacy
- Laboratory

Severity levels used:

- Low
- Moderate
- High
- Sentinel

## Analysis Performed

The project performs the following analyses:

- Groups incidents by `department` and `severity`
- Visualizes department-level incident burden using a stacked bar chart
- Tracks monthly incident volume across 2025
- Filters High and Sentinel incidents to highlight higher-risk departments
- Exports the final dataset for reuse in future dashboards or workflow automation projects

## Key Insights

Based on the generated dashboard outputs:

- A total of **200 synthetic incidents** were analyzed for 2025.
- Incident volume peaked in **April** and increased again in **October**, suggesting workload variation or seasonal reporting patterns.
- High and Sentinel incidents were concentrated in a smaller number of departments, helping highlight where Quality teams may want to focus deeper review.
- The project shows how incident data can be turned into a one-page operational view instead of remaining buried in spreadsheets.

## Visual Outputs

### 1. Incidents by Department and Severity
- File: `incidents_by_dept_severity.jpg`
- Purpose: Compare overall incident load and severity mix across departments

### 2. Monthly Incident Trend
- File: `incidents_trend_by_month.jpg`
- Purpose: Track incident volume over time and identify visible spikes

## Tech Stack

- **Python**
- **Pandas**
- **NumPy**
- **Matplotlib**
- **Jupyter Notebook**

## Project Files

- `incidents_dashboard.py` — main Python script
- `incident_safety_dashboard.ipynb` — notebook version of the analysis
- `requirements.txt` — project dependencies
- `incidents_by_dept_severity.jpg` — stacked bar chart output
- `incidents_trend_by_month.jpg` — monthly trend chart output

## How to Run

```bash
# Install dependencies
pip install -r requirements.txt

# Run the Python script
python incidents_dashboard.py
```

This will generate:

- A synthetic hospital incident dataset
- Department/severity visualization
- Monthly incident trend chart
- Exportable CSV output for further analysis

## Why This Project Matters

This project is not just a data visualization exercise. It reflects a real healthcare quality use case: turning incident reporting data into actionable insight for Patient Safety, Risk Management, and hospital leadership teams.

It also demonstrates a broader freelance positioning:
**Healthcare AI & Automation + Domain Understanding + Analytics Execution**

## Author

Built by **Ayman** — Healthcare Quality & Safety professional building healthcare AI, automation, and analytics solutions for hospitals and healthtech teams.