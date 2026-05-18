# Cyclistic_Bike_Share
Capstone Project for Google Data Analyicts Certificate
# Cyclistic Bike-Share Analysis

## Overview
A full end-to-end data analysis case study examining how annual members 
and casual riders use Cyclistic bikes differently, using Q1 2019 and 
Q1 2020 trip data (791,264 clean rides).

Completed as part of the Google Data Analytics Certificate.

## Business Task
How do annual members and casual riders use Cyclistic bikes differently?
The goal is to identify behavioural differences that can help the marketing 
team design strategies to convert casual riders into annual members.

## Tools Used
- **Python** (pandas, matplotlib) — data cleaning and analysis
- **SQL** (BigQuery) — querying and aggregation
- **Google Sheets** — exploratory analysis and pivot tables
- **Tableau Public** — interactive data visualizations

## Key Findings
- Casual riders take trips **3.2× longer** than members on average
- **45%** of all casual rides happen on weekends (Sat + Sun)
- Members show a clear **commute pattern** peaking at 8am and 5pm
- Casual riders peak at **1–3pm** — a leisure pattern with no commute signal
- Top casual start stations are all **leisure and tourist locations**

## Top 3 Recommendations
1. **Weekend Conversion Campaigns** — Promote membership at top casual 
   stations on weekends with QR-code kiosks and a first-month-free offer
2. **Afternoon Digital Ads** — Run Instagram and TikTok ads 12pm–4pm on 
   weekends using leisure messaging, not commute messaging
3. **Personalised Cost Savings Messages** — Show frequent casual riders 
   exactly how much they would save with an annual membership

## Files in This Repository
| File | Description |
|---|---|
| `cyclistic_analysis.ipynb` | Full Jupyter notebook with all analysis |
| `cyclistic_analysis.py` | Clean Python script |
| `cyclistic_cleaned.csv` | Merged and cleaned dataset |
| `summary_stats.csv` | Descriptive statistics summary |
| `Cyclistic_Case_Study_Report.md` | Full written report |
| `Cyclistic_Presentation.pptx` | PowerPoint presentation |
| `chart1_rides_by_dow.png` | Rides by day of week |
| `chart2_avg_ride_length_dow.png` | Average ride length by day |
| `chart3_rides_by_hour.png` | Ride volume by hour of day |
| `chart4_ride_length_boxplot.png` | Ride length distribution |
| `chart5_rideshare_donut.png` | Member vs casual ride share |
| `chart6_monthly_rides.png` | Monthly ride volume comparison |
| `chart7_top_casual_stations.png` | Top 10 casual start stations |

## Live Dashboard
View the interactive Tableau dashboard here:
[Cyclistic Bike-Share Dashboard]([YOUR TABLEAU PUBLIC LINK HERE](https://public.tableau.com/app/profile/matthias.atitso/viz/Cyclistic__Analysis_Viz/Dashboard1))

## Data Source
Divvy trip data made available by Motivate International Inc.
Used for educational purposes under the provided license.
