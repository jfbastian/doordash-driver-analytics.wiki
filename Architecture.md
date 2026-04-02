# Project Architecture

## Data flow

DoorDash app / drive.doordash.com
             ↓
data/raw/ (CSV files — not uploaded to GitHub for privacy)
             ↓ Python cleaning (01_cleaning.ipynb)
data/cleaned/master_deliveries.csv
             ↓
MySQL (local analysis + SQL queries)
             ↓
Google Cloud Storage → BigQuery (cloud layer)
             ↓
Tableau Public (static dashboards)
R Shiny / shinyapps.io (live interactive app)

## Privacy note
Raw and cleaned CSV files are in .gitignore and never uploaded to GitHub.
Only code is public. Data stays on my computer.

## Folder structure

doordash-driver-analytics/
├── data/
│   ├── raw/          ← gitignored
│   └── cleaned/      ← gitignored
├── notebooks/
│   ├── 01_cleaning.ipynb
│   ├── 02_EDA.ipynb
│   ├── 03_SQL_analysis.ipynb
│   ├── 04_ML.ipynb
│   └── 05_cloud_pipeline.ipynb
├── sql/
├── shiny_app/
├── tableau/
├── docs/
└── requirements.txt