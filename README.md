# Google Play Store Power BI Dashboard

## 1. Project Overview

This project is an interactive **Power BI dashboard** built to analyse Google Play Store application data.

The dashboard helps users understand key app-market metrics, category performance, installs, reviews, pricing, ratings, content ratings, and trends over time.

The report is designed to support analysis of:

* App portfolio size
* Category-level performance
* Free versus paid apps
* Installs and reviews
* Ratings
* Content-rating distribution
* App growth over time
* Relationships between app metrics

---

## 2. Project Objective

The objective of the dashboard is to:

* Present important Play Store metrics in one interactive report.
* Analyse app categories and top-performing apps.
* Compare app installs, reviews, and ratings.
* Understand free versus paid app distribution.
* Study app growth and engagement over time.
* Explore content-rating distribution.
* Identify relationships between reviews, ratings, and app size.
* Support data-driven app strategy, pricing, promotion, and engagement decisions.

---

## 3. Dashboard Workflow

```text
Google Play Store App Dataset
        │
        ▼
Data cleaning in Power Query
        │
        ├── Remove blank rows
        ├── Remove duplicate records
        ├── Remove unwanted columns
        ├── Handle errors and inconsistencies
        └── Correct data types
        │
        ▼
Data transformation
        │
        ├── Create calculated columns
        ├── Create DAX measures
        └── Create required groupings
        │
        ▼
Dashboard design
        │
        ├── KPI cards
        ├── Gauge chart
        ├── Category charts
        ├── Trend charts
        ├── Pie chart
        ├── Scatter plots
        └── Slicers and tooltips
        │
        ▼
Interactive Power BI dashboard
```

---

## 4. Dataset Overview

The dashboard uses Google Play Store application data.

### Key Attributes

| Field            | Description                                |
| ---------------- | ------------------------------------------ |
| `App`            | Application name                           |
| `Category`       | Category to which the app belongs          |
| `Rating`         | User rating on a scale of 1 to 5           |
| `Reviews`        | Total number of user reviews               |
| `Size`           | Application size                           |
| `Installs`       | Total number of app installs               |
| `Type`           | Free or paid app                           |
| `Price`          | App price; zero for free apps              |
| `Content Rating` | Content suitability or age-rating category |
| `Genres`         | Application genre                          |
| `Last Updated`   | Most recent update date                    |
| `Current Ver`    | Current app version                        |
| `Android Ver`    | Required Android version                   |

---

## 5. Data Cleaning

Data preparation is performed in **Power Query Editor**.

### Cleaning Tasks

1. Remove blank rows.
2. Remove duplicate records.
3. Remove unwanted columns.
4. Handle errors and inconsistent values.
5. Standardise categorical values.
6. Check data types for date, numeric, and text fields.
7. Create groupings where required for analysis.

### Power BI Navigation

```text
Home Tab
    │
    ▼
Transform Data
    │
    ▼
Power Query Editor
```

---

## 6. Data Transformation

After cleaning, the report creates calculated columns, measures, and tables where necessary.

The dashboard uses DAX measures for key business metrics.

### Key Measures

| Measure          | Purpose                                 |
| ---------------- | --------------------------------------- |
| Total Apps       | Number of applications in the dataset   |
| Total Categories | Number of unique app categories         |
| Total Installs   | Total install volume                    |
| Total Reviews    | Total user-review volume                |
| Total Free Apps  | Number of free apps                     |
| Total Paid Apps  | Number of paid apps                     |
| Average Rating   | Average user rating across applications |

---

## 7. Dashboard Contents

The dashboard contains:

* Six KPI cards
* One gauge chart
* Category comparison charts
* Top-N app analysis
* Content-rating distribution chart
* App-growth and install-growth trend charts
* Review and rating scatter plots
* App-size and rating scatter plots
* Page-level slicers
* Interactive tooltips

---

## 8. Dashboard Visuals

### 8.1 KPI Cards and Gauge Chart

The dashboard displays seven important measures:

1. Total Apps
2. Total Categories
3. Total Installs
4. Total Reviews
5. Total Free Apps
6. Total Paid Apps
7. Average Rating

These metrics provide a quick overview of the Play Store ecosystem.

---

### 8.2 Category and Top-N Analysis

Bar and column charts are used to compare:

* Categories by total apps
* Categories by total installs
* Categories by total reviews
* Top applications based on key performance metrics

### Purpose

This analysis helps identify:

* High-volume app categories
* High-engagement categories
* Highly installed apps
* Apps with large review volume

---

### 8.3 Content-Rating Analysis

A pie chart is used to show the distribution of applications by content-rating category.

### Purpose

This visual helps users understand the intended audience distribution of apps, such as:

* Everyone
* Teen
* Mature 17+
* Other content-rating groups

---

### 8.4 Trends Over Time

Line charts are used to analyse Play Store growth over time.

The dashboard studies:

* App-count evolution over time
* Install evolution over time

### Purpose

Trend analysis helps identify platform growth, increased app availability, and engagement changes over time.

---

### 8.5 Relationship Analysis

Scatter plots are used to study relationships between:

| Relationship           | Analysis purpose                                                     |
| ---------------------- | -------------------------------------------------------------------- |
| Reviews versus Rating  | Understand whether more-reviewed apps show different rating patterns |
| App Size versus Rating | Study whether application size is related to user ratings            |

---

## 9. Dashboard Interactivity

The report includes page-level slicers and tooltips.

### Available Slicers

| Slicer         | Purpose                                  |
| -------------- | ---------------------------------------- |
| Category       | Filter visuals by app category           |
| Content Rating | Filter visuals by target-audience rating |
| Year           | Filter visualisations by time period     |

These filters allow users to explore the dashboard from different perspectives.

---

## 10. Business Insights

The dashboard identifies the following strategic areas.

### 10.1 Encourage Early Reviews

Early reviews can help improve:

* App ratings
* Search ranking
* Discoverability
* User trust

### 10.2 Use Sentiment-Driven Differentiation

User sentiment can help identify:

* Bugs and technical problems
* Long or detailed feedback
* App-promotion opportunities
* Customer-experience gaps

### 10.3 Prioritise Content and Influencer Marketing

The report suggests using content and influencer marketing as an alternative to relying only on paid advertisements.

### 10.4 Use Hybrid Monetisation

A hybrid strategy can combine:

```text
Free application access
        +
In-app purchases
        +
Subscriptions
        +
Promotions
```

This approach can balance reach and revenue generation.

### 10.5 Use Category-Based Pricing

Pricing strategy can consider:

* App category
* App ranking
* User engagement
* User sentiment
* Install volume

---

## 11. Business Conclusion

The Play Store ecosystem shows:

* Strong app-market growth
* Higher user engagement
* High ratings
* Large review volume
* Expansion after 2015
* Strong potential for free and hybrid monetisation models

However, the ecosystem also faces challenges:

* Market saturation in popular categories
* Noisy and low-quality user feedback
* Monetisation pressure for free apps
* High competition for app visibility

The dashboard supports a shift from a purely volume-driven marketplace toward a more user-satisfaction-driven approach.

---

## 12. Repository Structure

```text
playstore-app-power-bi-dashboard/
│
├── Playstore.pbix
├── playstore.pdf
└── README.md
```

### File Description

| File             | Purpose                                     |
| ---------------- | ------------------------------------------- |
| `Playstore.pbix` | Editable Power BI dashboard file            |
| `playstore.pdf`  | Exported dashboard documentation and report |
| `README.md`      | Project documentation                       |

---

## 13. Tools and Technologies

| Category              | Tool                          |
| --------------------- | ----------------------------- |
| Business intelligence | Microsoft Power BI Desktop    |
| Data cleaning         | Power Query Editor            |
| Calculations          | DAX                           |
| Dashboard design      | Power BI visualisations       |
| Source data           | Google Play Store App dataset |
| Documentation         | Exported PDF report           |

---

## 14. How to Open the Dashboard

### 14.1 Prerequisites

Install **Microsoft Power BI Desktop**.

### 14.2 Open the Report

1. Clone or download this repository.
2. Open `Playstore.pbix` using Power BI Desktop.
3. If Power BI requests a data-source connection, provide the required source dataset.
4. Use Category, Content Rating, and Year slicers to explore the dashboard.
5. Interact with charts and KPI cards to analyse app-market patterns.

---

## 15. Limitations

1. The raw source dataset is not included in this repository.
2. The report may require reconnecting the original data source before refresh.
3. Dashboard metrics depend on the static dataset used during report creation.
4. Current Google Play Store data may differ from the report data.
5. This dashboard provides descriptive analysis and does not predict app success, installs, or ratings.
6. Dashboard findings describe patterns in the selected dataset and should not be interpreted as causal relationships.

---

## 16. Future Improvements

1. Add the raw source dataset and data dictionary to the repository.
2. Document DAX formulas for all KPI measures.
3. Add review-sentiment analysis to the Power BI report.
4. Add app-category profitability and pricing analysis.
5. Add trend forecasting for installs and reviews.
6. Publish an interactive Power BI Service version.
7. Add a refreshable data pipeline using current Play Store data.
8. Add drill-through pages for category and app-level analysis.

