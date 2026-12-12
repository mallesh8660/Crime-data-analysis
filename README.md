# Crime Data Analysis (2022) | Power BI

An interactive Power BI dashboard that analyses **about 90,000 reported crime cases** from January to June 2022.
It shows which crimes happen most, where and when they happen, how many lead to an arrest, and which
areas need more security.

![Main dashboard](images/main_dashboard.png)

## Key numbers

| Total cases | Crime types | Districts | Wards | Police beats | Location types |
|---|---|---|---|---|---|
| ~90K | 31 | 23 | 50 | 274 | 119 |

## Questions answered
- What are the most common crime types?
- How are crimes distributed across districts, wards and police beats?
- How do cases and arrests change month by month?
- What share of incidents end in an arrest?
- What share of crimes are domestic, and how many domestic cases are still pending?
- Which locations (streets, apartments and so on) see the most crime?
- Which wards need more security?

## Key findings
1. **Theft is the most common crime** (about 19.8K cases), followed by **battery** (about 17.2K).
2. **District 6** has the most crimes of any district, and **ward 42** has the most of any ward.
3. **Streets** are where most crimes happen, followed by apartments, residences and sidewalks.
4. **About 20% of crimes are domestic** (18,002 cases).
5. Monthly case numbers did **not go down** during the period.
6. The **average time to solve a case fell** from 10.72 days in January to 7.08 days in June.
7. **Wards 6, 7, 8, 42, 48 and 50** need extra security measures.

## Recommendations
- **Community policing:** neighbourhood watch programmes and closer work between residents and police.
- **Targeted enforcement:** more patrols in the high-crime districts, wards and beats listed above.
- **Street safety:** better lighting and surveillance, since most crimes happen on streets.

## Dashboard pages

| Locality | Domestic crime and arrests |
|---|---|
| ![Locality](images/locality_dashboard.png) | ![Domestic crime and arrests](images/domestic_and_arrests_dashboard.png) |

![Cases by crime type](images/cases_by_crime_type.png)

## How the data was prepared (Power Query)
- Removed the X and Y coordinate columns, which the analysis doesn't need.
- Filtered out rows with a missing ward or a blank location.
- Split the location column into separate latitude and longitude columns.
- Added calculated columns for **month** and **case duration in days** (`DATEDIFF` between the
  report date and the last update).

## Tools and skills
**Power BI Desktop** · **Power Query (M)** · **DAX** (`CALCULATE`, `DATEDIFF`, calculated
columns and measures) · data cleaning · data visualisation · storytelling with data

## Files in this repository
| File | What it is |
|---|---|
| [`crime_dashboard.pbix`](crime_dashboard.pbix) | The Power BI dashboard. Open it with [Power BI Desktop](https://www.microsoft.com/power-bi/desktop) (free) |
| [`crime_analysis_presentation.pptx`](crime_analysis_presentation.pptx) | Presentation of the findings and recommendations |
| [`analysis_questions_and_answers.docx`](analysis_questions_and_answers.docx) | Step-by-step answers to the project questions, including the DAX and Power Query used |
| [`images/`](images/) | Dashboard screenshots |

## Author
**H Mallesha**, Data Analyst · [Portfolio](https://mallesh8660.github.io) · [GitHub](https://github.com/mallesh8660)
