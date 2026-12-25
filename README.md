# Spotify Music Trends and Listening Behaviour Analysis

An end-to-end Microsoft Excel data analytics portfolio project exploring simulated music streaming activity, track and composer preferences, playback patterns and listener engagement.

> **Data disclaimer:** This is an independent educational project using simulated listening events. It is not affiliated with Spotify, and the results do not represent official Spotify statistics. The final month is partial (through 7 November 2025).

## Project overview

| Metric | Value |
|---|---:|
| Raw listening records | 15,030 |
| Cleaned listening records | 15,000 |
| Duplicate records removed | 30 |
| Raw / cleaned table fields | 26 / 10 |
| Unique listeners | 400 |
| Listening hours | 752.39 |
| Average completion | 74.9% |
| Dashboards / charts / PivotTables | 4 / 16 / 8 |

## Business objectives

- Monitor total plays, listener reach, hours listened and completion.
- Identify popular languages, composers, artists and tracks.
- Understand peak listening times, moods and playback outcomes.
- Compare Free and Premium subscription activity.
- Explore audience demographics, sessions, repeat listening and discovery.

## Tools and techniques

Microsoft Excel, data cleaning and transformation, Power Query (project workflow), PivotTables, Excel formulas, KPI reporting, charts, dropdown filters and conditional formatting.

The workbook includes Raw Data, Cleaned Data, PivotTables, Chart Data and four dashboard worksheets. Each dashboard has a subscription dropdown for All, Free and Premium.

## Data preparation

The supplied source table contains play, listener and session IDs, age group, city, subscription, platform, track metadata, language, composer, dates, listening duration and playback outcome. The project presentation documents duplicate removal, standardization and validation. The cleaned analysis table contains 15,000 events and 10 selected analytical fields. The CSV exports reproduce the two workbook sheets without modifying the source workbook.

## Dashboard 1 — Executive Overview

Tracks total plays, unique listeners, listening hours and completion, with monthly trends, language mix, subscription mix and platform usage.

![Executive Overview](01_Executive_Overview.png)

## Dashboard 2 — Music & Composers

Compares unique tracks, identified composers, leading artists and tracks, and music release eras.

![Music and Composers](02_Music_and_Composers.png)

## Dashboard 3 — Listening Behaviour

Explores hourly listening activity, leading moods, playback outcomes and weekday/weekend patterns.

![Listening Behaviour](03_Listening_Behaviour.png)

## Dashboard 4 — Listener Engagement

Highlights sessions, repeat listening, plays per listener, premium share, age groups, cities, discovery and shuffle behaviour.

![Listener Engagement](04_Listener_Engagement.png)

*Images are static previews recreated from the workbook's saved chart data; open the Excel file to explore the original interactive dashboards.*

## Key findings

- Tamil leads language plays with 3,051 events (20.3%).
- Pritam Chakraborty leads identified composers with 1,991 plays.
- The peak listening hour is 21:00, with 1,462 plays.
- Free users contribute 58.4% of plays; Premium users contribute 41.6%.
- 64.9% of plays are completed; 23.3% are skipped.
- Listeners aged 18–34 contribute 77.3% of listening events.
- 55.2% of plays are from tracks released before 2020.

## Recommendations and limitations

Test regional-language playlist ideas, investigate skipped tracks and moods, and explore evening discovery experiences. Validate any recommendations using authorized real listening history before applying them to a business. These descriptive findings are limited to the simulated sample; they do not establish causation.

## Project files

| File | Purpose |
|---|---|
| [Spotify_Music_Analytics.xlsx](Spotify_Music_Analytics.xlsx) | Complete interactive Excel project, datasets, PivotTables and chart data |
| [Raw_Data.csv](Raw_Data.csv) | Original raw dataset export |
| [Cleaned_Data.csv](Cleaned_Data.csv) | Cleaned analysis table export |
| [Spotify_Presentation.pptx](Spotify_Presentation.pptx) | 16-slide project presentation |
| Four PNG previews | Dashboard summaries for GitHub browsing |

## How to use

1. Download the Excel workbook.
2. Open in desktop Microsoft Excel.
3. Explore the four dashboard sheets, starting with 01 Overview.
4. Select All, Free or Premium in each dashboard's dropdown.
5. Inspect the Raw Data, Cleaned Data, PivotTables and Chart Data sheets for the underlying analysis.

## Author

GitHub: [Gopika09009](https://github.com/Gopika09009)
