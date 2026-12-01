# Heart Disease Mortality Disparities in the United States, 2020

An interactive Tableau dashboard that shows where heart disease deaths are highest in the U.S. and which population groups carry the greatest burden, built for public health leaders who need to decide where to target interventions.

**[Open the live interactive dashboard](https://kiran-portfolio.vercel.app/heart-disease.html)** (web version, no Tableau needed; source in [`web-dashboard/`](web-dashboard/index.html)) · [Portfolio case study](https://kiran-portfolio.vercel.app/#heart)

**Tools:** Tableau (parameters, filters, filled map, grouped bar chart, ranked dot plot), Python (pandas, matplotlib) for validation
**Data:** CDC Interactive Atlas of Heart Disease and Stroke, National Vital Statistics System (NVSS), 2020. Adults 35+, age-adjusted 3-year average deaths per 100,000. 78,792 rows covering the nation, 50 states, DC, 5 territories and 3,000+ counties, by sex and race/ethnicity.

## Key findings

![State heart disease mortality](images/heart_01_state_map.png)

- **The South carries the highest burden.** Oklahoma (478), Mississippi (468), Alabama (452), Arkansas (438) and Louisiana (428) have the highest age-adjusted rates. Minnesota (231) has the lowest, so the gap between the highest and lowest state is **2.1x**.

![Male vs female rates](images/heart_02_male_female.png)

- **Men die of heart disease at higher rates in all 50 states and DC**, on average 1.64 times the female rate.

![Rates by race and ethnicity](images/heart_03_race_ethnicity.png)

- **Black adults have the highest national rate (431 per 100,000)**, compared with 335 for White adults and 326 for the U.S. overall. Black adults had the highest rate of any group in 29 of the 49 states with reportable data, and a higher rate than White adults in 42 of 49.

## Data quality and methodology

- **Suppressed values:** the CDC suppresses rates based on too few deaths ("Insufficient Data"). 44,362 of 78,792 rows (56%) are suppressed. An earlier version of this workbook filled these with a single average value (351.6), which distorted results for smaller groups. The corrected workbook treats suppressed values as missing.
- **Aggregation:** rates per 100,000 cannot be added together. The map now uses the average age-adjusted rate, not a sum.
- **Scope of comparisons:** state rankings use the 50 states and DC. Territories (Guam, Puerto Rico, U.S. Virgin Islands, American Samoa, Northern Mariana Islands) are excluded from rankings because several have incomplete data.
- **Validation:** every figure in this README was recomputed in Python from the workbook's own data extract.

## Dashboard design

- **Sex parameter** (Overall, Male, Female) updates every chart at once.
- **Race/ethnicity filter** focuses the dashboard on one population group.
- **Filled map** uses a single-hue sequential scale (darker means higher mortality).
- **Grouped bar chart** compares male and female rates side by side.
- **Ranked dot plot** orders states from highest to lowest rate for quick prioritization.
- Layout follows Gestalt principles of proximity (controls next to the charts they change) and similarity (one color scale for one measure).

## Files

| File | Description |
|---|---|
| `Kuchekar_Heart_Disease_Dashboard_corrected.twbx` | Corrected Tableau packaged workbook (suppressed values treated as missing; map uses average rate) |
| `images/` | Static charts of the key findings, recomputed from the cleaned data |

**Note:** open the corrected workbook in Tableau and confirm the map's filter keeps `Geo_Level = State` before publishing to Tableau Public.

*Kiran Kuchekar, MS Health Data Analytics, University of North Texas*
