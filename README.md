# Gamelytics Mobile Analytics — Player Behavior Analysis

> End-to-end game analytics project: From raw event data to dashboard, statistical testing, and actionable insights.

## 📌 Project Overview

The goal of this project is to solve real-world mobile game analytics problems using a large-scale dataset. The project focuses on three core pillars:
- **Retention Analysis:** Tracking and optimizing player retention over time.
- **A/B Testing Evaluation:** Testing the effectiveness of promotional campaigns to drive revenue.
- **Event Performance:** Designing metrics to evaluate in-game event lifecycles and player behavior.

## 📊 Dataset

The project uses the **Gamelytics Mobile Analytics Challenge** dataset from [Kaggle](https://www.kaggle.com/datasets/debs2x/gamelytics-mobile-analytics-challenge). It contains three clean files:

| File | Rows | Columns | Description |
|---|---|---|---|
| `reg_data.csv` | 1,000,000 | `uid`, `reg_ts` | User registration timestamps (Unix time). |
| `auth_data.csv` | 9,601,013 | `uid`, `auth_ts` | User login/authentication timestamps (Unix time). |
| `ab_test.csv` | 404,770 | `user_id`, `revenue`, `testgroup` | Revenue and group allocation (`Control` vs `Test`). |

## 🛠️ Tech Stack

| Tool / Technology | Purpose |
|---|---|
| **SQL Server (SSMS)** | Data ingestion, daily retention calculation, and cohort analysis. |
| **Python (Pandas, Scipy, Seaborn)** | A/B testing analysis (T-Test, Chi-Square), retention curves, and data visualization. |
| **Power BI Desktop** | Interactive dashboard for stakeholders. |
| **GitHub** | Version control and documentation. |

## 📂 Project Structure

## Key Findings

## Recommendations

## Dashboard Preview

