# BingePlay-Streaming-Analytics
Advanced SQL &amp; Python analytics on BingePlay OTT streaming data (MySQL, SQLAlchemy, Pandas) covering MRR, cohort upgrades, binge detection, ISO-week streaks, and churn signals.


# BingePlay – Streaming Analytics Project

## 📌 Project Overview

BingePlay is a Data Analytics minor project focused on analyzing user behavior, subscription revenue, content performance, and retention metrics for an Indian OTT streaming platform using SQL and Python.

The project analyzes a relational MySQL database (`bingeplay`) containing 3,000 users, 4,497 subscription records, 100 shows, 100,351 watch sessions, and 5,000 ratings[cite: 3, 4, 5, 6, 7]. All 12 business questions across Foundations (Tier 1), Joins & Subqueries (Tier 2), and Advanced Window Functions (Tier 3) are executed in a Jupyter Notebook connected to MySQL via SQLAlchemy and PyMySQL[cite: 3, 8, 16].

## 🎯 Objectives

- Compute Monthly Recurring Revenue (MRR) and active subscription counts while handling open-ended `NULL` end dates[cite: 8, 9]
- Track monthly user signup momentum, device-level engagement, and completion rates[cite: 9]
- Evaluate user rating distributions and compare BingePlay Originals against acquired shows[cite: 9, 10]
- Detect binge-watching behavior, inactive Q1 cohorts (`NULL`-safe anti-joins), and over-paying Premium/Family subscribers[cite: 11, 12]
- Measure Basic-to-Premium/Family upgrade velocity and post-incomplete cliffhanger comeback rates[cite: 12]
- Identify multi-week consecutive engagement streaks (gaps-and-islands) and early churn signals[cite: 14]

## 🔍 Key Analytical Areas & SQL Patterns

- **Tier 1 – Foundations (Q1–Q5):** Active MRR with `end_date IS NULL` handling, Jan–Jun 2024 signup momentum, device watch-minute & completion rate analytics, star-rating share distribution, and Originals vs. Acquired IMDb comparison[cite: 8, 9, 10]
- **Tier 2 – Joins & Subqueries (Q6–Q10):** Q2 binge-day detection (`(user, show, date)` grouping), `NULL`-safe Q1 non-watcher detection (`LEFT JOIN ... IS NULL`), `NOT EXISTS` anti-join for over-paying Premium/Family users, `ROW_NUMBER()` upgrade cohort tracking, and self-join cliffhanger comeback events[cite: 8, 11, 12, 13]
- **Tier 3 – Advanced Analytics (Q11–Q12):** ISO-week consecutive engagement streaks using gaps-and-islands (`YEARWEEK` + `ROW_NUMBER()`) and May-to-June watch-minute churn signal detection using CTE-wrapped `LAG()` window functions[cite: 8, 14, 15]

## 🛠️ Technologies Used

- Python (Pandas, SQLAlchemy, PyMySQL)
- Jupyter Notebook / JupyterLab
- MySQL & MySQL Workbench[cite: 7]
- SQL (CTEs, Window Functions `ROW_NUMBER()` & `LAG()`, Gaps-and-Islands, `NOT EXISTS`, Self-Joins, Conditional Aggregation)[cite: 8, 13]

## ⚙️ How It Works

1. Load `bingeplay_setup.sql` into MySQL Workbench to create the `bingeplay` schema and populate all 5 relational tables (`users`, `subscriptions`, `shows`, `watch_sessions`, `ratings`)[cite: 4, 7].
2. Verify row counts and confirm the presence of 2 `NULL` `user_id` records in `watch_sessions`[cite: 7].
3. Connect the Jupyter Notebook (`bingeplay_arthi.ipynb`) to the `bingeplay` MySQL database using `SQLAlchemy` and `pymysql`[cite: 16].
4. Execute each SQL query via `pandas.read_sql()` and document the numeric outputs and business interpretations in dedicated Markdown cells[cite: 16].

## 📂 Project File

`bingeplay_arthi.ipynb`

This Jupyter Notebook contains the database connection setup, structured Markdown summaries with final numeric answers, and all 12 SQL queries executed via `pandas.read_sql()`[cite: 16].

## 📊 Expected Output

The notebook generates structured summary tables and metrics covering:

- Active subscription count and total MRR as of 30 June 2024[cite: 8, 9]
- Monthly signup counts (Months 1–6) and peak acquisition month(s)[cite: 9]
- Session volume, average watch duration, and completion percentages by device type[cite: 9]
- Star-rating breakdown (1–5 stars) and BingePlay Original vs. Acquired rating comparison[cite: 9, 10]
- Q2 binge-day totals, Q1 zero-watch signups, over-paying tier counts, upgrade timelines, and top cliffhanger comeback shows[cite: 11, 12]
- Consecutive ISO-week engagement streak counts and May-to-June churn-signal user tables[cite: 14]

## 🚀 How to Run

1. Download or clone this repository.
2. Ensure MySQL Server is running and execute `bingeplay_setup.sql` in MySQL Workbench to create the `bingeplay` database[cite: 7].
3. Install required Python libraries if not already installed:
   ```bash
   pip install pandas sqlalchemy pymysql  
