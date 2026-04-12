# 🚲 Cyclistic Bike-Share Analysis
### Google Data Analytics Certificate — Capstone Project

**Analyst:** Luiz Eduardo Ozório · **Date:** April 2026 · **Tool:** SQL (DBeaver)

> *How do annual members and casual riders use Cyclistic bikes differently?*

---

## 📋 Business Task

Analyze 5.6 million historical ride records to identify behavioral differences between **casual riders** and **annual members**, generating data-driven recommendations to convert casual riders into annual members.

---

## 📊 Key Findings

| Metric | Members | Casual Riders |
|---|---|---|
| Total rides | 3,588,150 (64.1%) | 2,013,512 (35.9%) |
| Avg. ride duration | 12:02 | 19:14 (+60%) |
| Peak day | Tuesday–Thursday | Saturday–Sunday |
| Long trips (>30 min) | 5.4% | 15.1% |

**The double commuter peak tells the story:**

Members spike at **08:00** and **17:00** — classic rush-hour commuting.  
Casual riders build gradually to a single peak at **17:00** — leisure use.

---

## 📈 Visualizations

### Chart 1 — Total Rides by User Type
![Total Rides](chart1_total_rides.png)

### Chart 2 — Average Ride Duration
![Avg Duration](chart2_avg_duration.png)

### Chart 3 — Rides by Day of Week
![Day of Week](chart3_rides_by_day.png)

### Chart 4 — Trip Type Distribution
![Trip Type](chart4_trip_type.png)

### Chart 5 — Rides by Season
![Season](chart5_rides_by_season.png)

### Chart 6 — Rides by Hour of Day
![Hour of Day](chart6_rides_by_hour.png)

---

## 🧹 Data Cleaning (SQL)

- Removed rides with duration ≤ 0 (docking errors / test rides)
- Removed rows with null station names or coordinates
- Excluded trips > 1,439 min (lost/unreturned bikes)
- Verified two clean user categories: `member` and `casual`
- Engineered: `ride_duration_min`, `day_of_week`, `hour_of_day`, `season`, `trip_type`

**Raw records:** ~5.7M → **Final:** 5,601,662 (~1.7% removed)

---

## ✅ Top 3 Recommendations

**1. Weekend-to-membership campaigns**  
Target casual riders with 4+ weekend rides/month via in-app prompts at 15:00–18:00 Sat/Sun.  
*Success metric: 15% conversion rate within 90 days.*

**2. Seasonal trial memberships**  
Discounted 30-day trials in spring, when casual ridership peaks.  
*Success metric: 20% trial-to-annual conversion rate.*

**3. Showcase long-ride value**  
Casual riders average 19:14/ride — membership pays off per minute faster for them.  
*Success metric: 10% uplift in membership page CTR.*

---

## 📁 Project Files

| File | Description |
|---|---|
| [`cyclistic_case_study.docx`](cyclistic_case_study.docx) | Full written analysis (Ask → Prepare → Process → Analyze → Share → Act) |
| [`cyclistic_analysis.pptx`](cyclistic_analysis.pptx) | 13-slide executive presentation |
| `chart1–6 .png` | Individual chart exports |

---

## 🛠️ Tools & Skills

`SQL` `DBeaver` `Python` `Matplotlib` `PowerPoint` `Data Cleaning` `Data Visualization` `Exploratory Analysis`

---

## 📌 Data Source

Cyclistic historical trip data provided by [Motivate International Inc.](https://divvy-tripdata.s3.amazonaws.com/index.html) under the [Divvy Data License Agreement](https://www.divvybikes.com/data-license-agreement). Public dataset — no PII included.

---

*Google Data Analytics Professional Certificate · Capstone Project · April 2026*
