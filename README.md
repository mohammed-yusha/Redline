# REDLINE — Dubai Traffic Intelligence

Developed for the **DataVerse Competition**, representing **London South Bank University, Ajman**.

## Overview

REDLINE is a Java-based web application designed to analyse and visualise historical traffic incident data in Dubai.

It transforms raw traffic records into meaningful insights through interactive maps, analytical charts, severity-weighted risk scores and automated hotspot identification.

## Problem Statement

Large traffic datasets can be difficult to interpret manually, making it challenging to identify frequent incident locations, compare incident severity and understand traffic patterns.

REDLINE addresses these challenges by presenting traffic information through a centralised, interactive dashboard.

## Key Features

- Interactive traffic maps
- Severity-weighted risk scoring
- Automated hotspot identification
- Incident severity and category analysis
- Hourly and monthly traffic patterns
- CSV import, management and export
- Interactive dashboard and ranked risk tables

## How It Works

```mermaid
flowchart TD
    A[Data Collection] --> B[CSV Import]
    B --> C[Data Processing]
    C --> D[Data Normalisation]
    D --> E[Risk Calculation]
    E --> F[Hotspot Identification]
    F --> G[Data Visualisation]
```

## Risk Scoring Methodology

REDLINE calculates risk scores using a custom severity-weighted formula:

**R = 3C + 2M + L**

| Severity | Weight |
|---|---:|
| Critical | 3 |
| Medium | 2 |
| Low | 1 |
| Unclassified | 0 |

The application identifies potential hotspots by ranking eligible locations and highlighting the top 25% based on their calculated risk scores.

## Technologies Used

| Technology | Purpose |
|---|---|
| Java 17 | Backend development |
| Spring Boot | Application framework |
| Maven | Dependency management |
| HTML, CSS, JavaScript | Frontend development |
| Leaflet | Interactive mapping |
| OpenStreetMap | Geographical data |
| Esri World Imagery | Satellite mapping |
| Chart.js | Data visualisation |
| CSV | Data storage and exchange |
| GitHub | Version control |
| Docker | Application packaging |
| Render | Cloud deployment |

## Dataset

The project uses historical traffic incident data published by Dubai Police through the Data.Dubai portal.

**Data source:** [Data.Dubai](https://data.dubai/en/l/469979)

The standalone prototype contains a sample of 4,368 unique historical incident records.

REDLINE is designed for historical traffic analysis, not live traffic monitoring or accident prediction.

## Future Enhancements

- Integration of verified live traffic feeds
- Database integration
- Secure authentication and access control
- Expansion to other UAE emirates
- Traffic-volume-based risk analysis
- Advanced statistical and machine-learning methods

## Collaborators

- Mohammed Yusha
- Waleed
- Farhan
- Dakshin

## Conclusion

REDLINE demonstrates how software development, data analytics and geographical visualisation can support data-driven road-safety analysis and smarter urban planning.

---

**REDLINE — Dubai Traffic Intelligence**

DataVerse Competition | 2026
