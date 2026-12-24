# UK Road Accident Analysis Dashboard

An interactive three-page dashboard built in Microsoft Power BI to analyse road accidents and casualties in England, Scotland and Wales from 2005 to 2015. It compares each year with the previous one, highlights high-risk conditions and vehicle types, projects the accident trend and reports on data quality.

---

## Table of Contents

1. [Project Information](#1-project-information)
2. [Objective](#2-objective)
3. [Tools & Technologies](#3-tools--technologies)
4. [Dataset Description](#4-dataset-description)
5. [Key Features](#5-key-features)
6. [Report Structure](#6-report-structure)
7. [Key Insights](#7-key-insights)
8. [Development Approach](#8-development-approach)
9. [Getting Started](#9-getting-started)
10. [Design Considerations](#10-design-considerations)
11. [Learning Outcomes](#11-learning-outcomes)
12. [Conclusion](#12-conclusion)
13. [Repository Structure](#13-repository-structure)
14. [Screenshots](#14-screenshots)

---

## 1. Project Information

| Field | Details |
|---|---|
| Project Title | UK Road Accident Analysis Dashboard |
| Category | Transport & Road Safety Analytics |
| Duration | 3 Days |
| Software | Microsoft Power BI Desktop |
| Student Name | Sounak Kundu |
| AF Code | AF05375520 |
| Trainer | Sayan Sau |
| Submission Date | 23-12-2026 |
| GitHub Username | https://github.com/Sounak-Kundu |

---

## 2. Objective

The goal of this project is to turn raw accident records into a decision-support tool for road safety analysis. It answers four questions:

- How are accidents and casualties changing year on year?
- Which roads, lighting conditions and vehicle types carry the greatest severity risk?
- What trend and seasonal pattern do monthly accidents follow?
- How complete and reliable is the underlying data?

---

## 3. Tools & Technologies

| Area | Details |
|---|---|
| Reporting | Microsoft Power BI Desktop |
| Data preparation | Power Query (M) |
| Data model | Star schema with one fact table and seven dimensions |
| Analysis | DAX measures, including `CALCULATE`, `SELECTEDVALUE`, `DIVIDE` and `LINESTX` |
| Visuals | KPI cards, area, bar and donut charts, tables and slicers |
| Design | Custom SVG page backgrounds and vehicle icons |

---

## 4. Dataset Description

The source file, `https://github.com/Sounak-Kundu/Road-Accident-Analysis-Dashboard/blob/main/Road%20Accident%20Analysis.pptx`, contains **10,000 accident records** from **January 2005 to December 2015**.

### Data Model

| Table | Contents |
|---|---|
| `Fact_Accidents` | One row per accident: casualties, vehicles, age bands, location coordinates and risk flags |
| `Dim_Date` | Calendar for 2005–2018, including the forecast period, with season attributes |
| `Dim_Time` | Hour, time band and commute flags |
| `Dim_Location` | Country, police force, district and urban or rural setting |
| `Dim_Road` | Road type, surface, speed limit and speed band |
| `Dim_Weather` | Weather and lighting conditions |
| `Dim_Vehicle` | Vehicle type, category and vulnerable-user flag |
| `Dim_Severity` | Fatal, Serious and Slight |

Each dimension has a one-to-many, single-direction relationship with the fact table.

> **KSI** means *Killed or Seriously Injured*. The **KSI Rate** is the share of accidents classed as Fatal or Serious.

---

## 5. Key Features

### KPI Cards

Total Casualties, Total Accidents, Fatal, Serious and Slight Casualties, each with its year-on-year change. The selected year defaults to 2015.

### Slicers

The Overview page can be filtered by **Year**, **Road Surface** and **Weather Condition**.

### Visuals

- Casualties by vehicle group (Agricultural, Bike, Bus, Car, Van, Other)
- Monthly casualties, current year vs previous year
- Casualties by road type
- Urban vs rural and daylight vs darkness splits
- District table with casualties and KSI rate
- Annual accident volume
- Fatality rate by lighting condition
- Severity profiles by vehicle type and speed band
- Monthly trend with seasonal forecast

---

## 6. Report Structure

| Page | Purpose |
|---|---|
| `Overview` | Headline KPIs and current vs previous year comparison |
| `Trends & Risk` | Eleven-year view of volume and severity risk |
| `Forecast & Data QA` | Trend, seasonal forecast to 2018 and data quality audit |

---

## 7. Key Insights

Figures cover all 10,000 records, 2005–2015.

| Measure | Value |
|---|---|
| Total accidents | 10,000 |
| Total casualties | 13,290 |
| Fatal / Serious / Slight casualties | 139 / 1,527 / 11,624 |
| KSI rate | 14.9% |

- Annual accidents fell from 1,116 in 2005 to 787 in 2015, a drop of about 29%.
- The fatality rate in darkness with no lighting (4.7%) is about 5.1 times the daylight rate (0.9%).
- Motorcycles over 500cc have a KSI rate of 37.3%, well above cars at 13.2%.
- Roads with a 60 mph limit recorded the most fatalities (56) and a KSI rate of 21.0%.

These are associations within this dataset. They are not adjusted for traffic volume or exposure and do not establish cause.

---

## 8. Development Approach

1. **Data preparation:** Cleaned the source data in a Power Query staging query.
2. **Data modelling:** Built the dimension tables, assigned keys and merged them into the fact table.
3. **Measures:** Created DAX measures for totals, rates, year-on-year comparisons and data quality counts.
4. **Forecasting:** Fitted a linear trend to monthly accidents with `LINESTX` and applied a seasonal index.
5. **Report design:** Laid out three pages with cards, charts, tables, slicers and custom backgrounds.

---

## 9. Getting Started

1. Download the repository (**Code** → **Download ZIP**) and extract it.
2. Open `UK_RoadAccidentAnalysis.pbix` in a recent version of **Power BI Desktop**.
3. Use the slicers on the **Overview** page to filter the data.
4. Move between pages using the tabs at the bottom.

To refresh the data, update the source file path under **Transform data** → **Data source settings**.

---

## 10. Design Considerations

| Topic | Approach |
|---|---|
| Missing driver age (10.45% of records) | Kept as null, not imputed |
| Missing casualty age (1.80% of records) | Kept as null, not imputed |
| Drivers under 16 | Of 77 records, 69 are valid pedal cyclists; only the 8 motor-vehicle records are flagged |
| Vehicle analysis | Based on the first vehicle recorded in each accident |
| Forecast | A simple trend and seasonal projection, intended as indicative only |

---

## 11. Learning Outcomes

- Designing a star schema in Power BI
- Cleaning and shaping data with Power Query
- Writing DAX for year-on-year analysis and rates
- Building a linear trend and seasonal forecast
- Auditing and documenting data quality
- Designing a clear multi-page report

---

## 12. Conclusion

This project shows how Power BI can turn accident records into focused road safety insight. It tracks the long-term fall in accident numbers, identifies conditions linked to more severe outcomes and states the limits of the data openly.

---

## 13. Repository Structure

```text
uk-road-accident-analysis/
├── README.md
├── UK_RoadAccidentAnalysis.pbix
├── road_accidents_10000.xlsx
└── screenshots/
    ├── overview.png
    ├── trends-and-risk.png
    └── forecast-and-data-qa.png
```

---

## 14. Screenshots

### Overview
![Overview](screenshots/overview.png)

### Trends & Risk
![Trends and Risk](screenshots/trends-and-risk.png)

### Forecast & Data QA
![Forecast and Data QA](screenshots/forecast-and-data-qa.png)

---

**Author:** SOUNAK KUNDU · https://github.com/Sounak-Kundu
