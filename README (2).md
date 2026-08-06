# Cyclistic Bike-Share Analysis
**Google Data Analytics Professional Certificate — Capstone Case Study**

## Repo description (for the GitHub "About" field)
> Case study analyzing how Cyclistic's annual members and casual riders use the bike-share service differently, to inform a membership-conversion marketing strategy. Google Data Analytics Capstone.

---

## Business Task
Cyclistic is a Chicago-based bike-share company offering both single-ride/day passes (casual riders) and annual memberships (members). The marketing team believes annual members are more profitable than casual riders and wants to convert more casual riders into members.

**This analysis asks:** How do casual riders and annual members use Cyclistic differently, and what does that suggest for a conversion campaign?

## Process (Ask → Prepare → Process → Analyze → Share → Act)

- **Ask:** Defined the business task above with the Director of Marketing as the primary stakeholder.
- **Prepare:** Sourced public Cyclistic trip data; selected four months spanning all four seasons (January, April, August, October) to capture seasonal variation.
- **Process:** Cleaned each month in Excel — removed rides under 60 seconds (false starts) and over 24 hours (outliers, ~3% of rows per month); added ride length and day-of-week calculated fields; verified row counts and data-quality checks at every step.
- **Analyze:** Built pivot tables comparing casual vs. member riders on ride length, weekday/weekend distribution, bike type, and station usage.
- **Share:** Visualized findings in Excel and Tableau Public; compiled results into a stakeholder-ready presentation deck.
- **Act:** Translated findings into three concrete, evidence-backed recommendations.

---

## Key Findings

### 1. Casual riders take longer trips than members, and the gap widens in summer

![Average ride length by season](./chart_ride_length.png)

Casual riders average longer rides than members every season. The gap is widest in August (21.7 min vs. 13.1 min) and narrows in January (13.1 min vs. 11.6 min).

### 2. Casual ridership skews toward weekends, especially in summer

![Weekend ridership share by season](./chart_weekend_pct.png)

Casual weekend ridership climbs from 25.5% in winter to 44.7% in summer. Member weekend share stays consistently lower and more stable (17.8%–28.5%) — the gap between the two groups is largest exactly when leisure riding peaks.

### 3. Navy Pier — a major tourist attraction — is a summer-only casual hotspot

![Navy Pier ridership by season](./chart_navy_pier.png)

In August, Navy Pier saw 10,979 casual rides vs. 2,672 member rides. By January, activity nearly disappears and evens out (174 casual vs. 187 member) — suggesting casual usage peaks are tourism/leisure-driven, not just general weekend riding.

**View the interactive version:** [Tableau Public — Navy Pier Seasonal Ridership](#) <!-- add link once published -->

### Additional observation
Casual riders show a mildly higher preference for electric bikes across all seasons, though the pattern is modest and not a primary driver of the member/casual gap.

---

## Recommendations

1. **Target summer weekends at leisure stations** — run conversion campaigns (on-site sign-ups, QR codes) at tourist hubs like Navy Pier during peak casual season.
2. **Promote membership savings to frequent summer casual riders** — highlight cost savings when they're riding longest and most often.
3. **Worth testing:** does a smaller behavioral gap in winter make casual riders more receptive to membership offers?

---

## Deliverables

| File | Description |
|---|---|
| [Cyclistic_Capstone_Deck.pdf](./Cyclistic_Capstone_Deck.pdf) | Full presentation deck — quick view, no download needed |
| [Cyclistic_Capstone_Deck.pptx](./Cyclistic_Capstone_Deck.pptx) | Editable version with native charts |
| [cyclistic_summary_metrics.csv](./cyclistic_summary_metrics.csv) | Summary metrics behind every chart above |
| [Tableau Public — Navy Pier chart](#) | Interactive version <!-- add link once published --> |

### Supporting evidence (process screenshots)
| File | Description |
|---|---|
| [cleaning_qc_summary.png](./process_screenshots/cleaning_qc_summary.png) | Data quality checks — missing values, outlier rides, per column |
| [cleaning_process_keep_delete.png](./process_screenshots/cleaning_process_keep_delete.png) | Cleaning in progress — KEEP/DELETE flagging for outlier rides |
| [pivot_ride_length_dayofweek.png](./process_screenshots/pivot_ride_length_dayofweek.png) | Pivot tables — avg ride length and ride count by day of week |
| [pivot_rideabletype_stations.png](./process_screenshots/pivot_rideabletype_stations.png) | Pivot tables — bike type and top stations by rider type |

*Full raw datasets (600K+ rows per month) are available on request, or directly from the public Divvy source linked below.*

## Data Source
Public Cyclistic/Divvy trip data (Chicago bike-share system), covering January, April, August, and October. Raw source files available at the [Divvy trip data repository](https://divvy-tripdata.s3.amazonaws.com/index.html).

---
*Part of the Google Data Analytics Professional Certificate capstone project.*
