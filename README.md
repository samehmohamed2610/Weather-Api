# 🌦️ Weather Analytics & Forecasting Dashboard

A weather analysis and forecasting project that pulls data from a Weather API and processes it entirely inside Power BI to deliver an interactive, professional dashboard.

**Developed by:** [Sameh Elaraby](https://github.com/samehmohamed2610)

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat&logo=powerbi&logoColor=black)
![Power Query](https://img.shields.io/badge/Power%20Query-217346?style=flat)
![REST API](https://img.shields.io/badge/REST%20API-FF6C37?style=flat)
![JSON](https://img.shields.io/badge/JSON-000000?style=flat&logo=json&logoColor=white)
![ETL](https://img.shields.io/badge/ETL-0078D4?style=flat)

---

## 📌 Overview

Most Power BI projects start from a clean tabular file. This one starts from a live REST API returning deeply nested JSON, which makes the transformation layer the real work rather than an afterthought.

The report retrieves current and forecast weather data through the API, then cleans, flattens, and restructures it to deliver analytical insight into temperature, humidity, wind speed, and UV index across several Egyptian cities — Alexandria, Cairo (Abbasia), and Aswan.

---

## ⚙️ ETL Pipeline

### A. Extraction

The Weather API is connected directly to Power BI as a data source and returns JSON. Extracted fields include current temperature and condition, hourly and daily forecasts, sunrise and sunset times, humidity, and wind speed.

### B. Transformation and Cleaning (Power Query)

| Step | What it does |
| --- | --- |
| Missing values | Verifies that core fields contain no blanks that would distort the visuals |
| Data types | Standardizes date and time formatting to align with the hourly and daily displays |
| Column filtering | Removes unused fields to reduce data volume and speed up refresh |

### C. Normalization

The raw API payload arrives as nested records and lists. These are flattened and normalized into organized relational tables, so relationships and measures can be built on a clean model rather than on nested columns.

---

## 📊 Dashboard Features

The report uses a dark theme designed for comfortable extended viewing.

### 🌡️ Current Weather Card

Shows the current temperature for the selected city — 29.8 °C and Sunny for Alexandria — along with the last update time, with quick switching between Alexandria, Abbasia, and Aswan.

### 🕐 Hourly Forecast

Line chart tracking temperature change across the day, from 12 AM through 9 PM.

### 📅 Daily Forecast

Detailed table showing each day's condition alongside minimum and maximum temperatures.

### 🌍 Environmental and Atmospheric Metrics

| Metric | Sample value |
| --- | --- |
| Humidity | 59% |
| Wind speed | 17.6 km/h |
| Pressure | 29.79 inHg (≈ 1009 hPa) |
| Visibility | 10 km |
| UV index | Live from API |
| Precipitation | Expected rainfall |

### 🌅 Astronomical Data

Sunrise and sunset times for the selected city — 6:26 AM and 7:29 PM in the sample view.

---

## 🖼️ Screenshots

| | |
| --- | --- |
| ![Dashboard overview](screenshots/0.png) | ![Forecast view](screenshots/1.png) |

---

## 🛠️ Tools and Technologies

| Tool | Purpose |
| --- | --- |
| Weather API | Live and forecast weather data source (JSON) |
| Power Query | JSON flattening, normalization, cleaning, and type handling |
| Power BI | Data modeling and dashboard design |
| Custom theme | Dark visual styling across all pages |

---

## 📁 Repository Structure

```
Weather-Api/
├── screenshots/            # Dashboard exports
├── Weather_Analysis.pbix   # Power BI report file
└── README.md
```

---

## ▶️ How to Use

1. Clone the repository:
   ```bash
   git clone https://github.com/samehmohamed2610/Weather-Api.git
   ```
2. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free).
3. Open the `.pbix` file.
4. Add your own API key under **Transform data → Data source settings**, then refresh. The report will not load data with an expired or missing key.

> **Note:** values shown in this README and in the screenshots are a snapshot from one refresh. Because the source is a live API, your figures will differ after refreshing.

---

## 👤 Author

**Sameh Elaraby**
GitHub: [@samehmohamed2610](https://github.com/samehmohamed2610)

If this project was useful to you, consider giving the repository a ⭐.
