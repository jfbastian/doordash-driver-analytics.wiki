# Project Phases

## Phase 1 — Setup and data collection (Week 1)
- Create GitHub repo, README, Wiki
- Set up GitHub Projects board with all tasks
- Collect all 15 weekly earnings emails into spreadsheet
- Add zone column to delivery CSV manually
- Install Python, set up virtual environment
- Create folder structure

## Phase 2 — Data cleaning and SQL analysis (Weeks 2–4)
- Write 01_cleaning.ipynb — clean delivery CSV, add feature columns
- Write weekly_earnings.csv from emails
- Load both into MySQL
- Write 02_EDA.ipynb — charts for all 5 questions
- Write 03_SQL_analysis.ipynb — SQL queries for all 5 questions
- Save .sql files in sql/ folder

## Phase 3 — Tableau dashboards (Weeks 5–6)
- Connect Tableau to cleaned CSV
- Build 3 dashboards: earnings overview, store analysis, zone heatmap
- Publish to Tableau Public
- Add links to README

## Phase 4 — R Shiny app (Weeks 7–8)
- Build interactive app with 4 tabs
- Deploy to shinyapps.io
- Add live URL to README

## Phase 5 — BigQuery + ML model (Weeks 9–10)
- Upload data to Google Cloud Storage
- Load into BigQuery, run queries there
- Write 04_ML.ipynb — tip prediction model
- Polish README with all findings and screenshots
- Share on LinkedIn