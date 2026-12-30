# Predicting district landslide risk in Nepal

Coursework for CU6051NP Artificial Intelligence, Informatics College Pokhara (London Metropolitan University).
Author: Karina Thapa

## About the project
This project aims to predict whether a landslide will be recorded in a district of Nepal during the coming seven days of the monsoon. Five classifiers will be compared:

1. Logistic Regression
2. Decision Tree
3. Random Forest
4. Support Vector Machine (RBF kernel)
5. XGBoost

They will also be compared with a rainfall-only baseline.

## Current status
- [x] Landslide data downloaded
- [x] District-week dataset built
- [x] Solution designed (pseudocode and flowcharts in the coursework report)
- [ ] Models trained
- [ ] Models evaluated and compared

## Data sources
| Data | Source |
|---|---|
| Landslide records | [BIPAD portal](https://bipadportal.gov.np/), NDRRMA, Government of Nepal |
| District boundaries | [Nepal administrative boundaries](https://data.humdata.org/dataset/cod-ab-npl), Survey Department of Nepal and UN, via OCHA HDX (CC BY-IGO) |
| Daily rainfall | [NASA POWER](https://power.larc.nasa.gov/) |

## Dataset
`district_week_table.csv` has 13,090 rows and 10 columns: 77 districts, 17 weeks (1 June to 27 September), 2016-2025. 2,050 rows (15.7%) have a recorded landslide.

| Column | Meaning |
|---|---|
| district | District name |
| week_start | First day of the seven-day period |
| month | Month in which the week starts |
| rain_1d, rain_3d, rain_7d, rain_14d, rain_30d | Rainfall (mm) over the previous 1, 3, 7, 14 and 30 days |
| past_incidents | Landslides recorded in the district before that week |
| landslide | Target: 1 if a landslide is recorded in the week, otherwise 0 |

## Planned evaluation
- Training: 2016-2022
- Tuning: 2023
- Testing: 2024-2025
- Main measure: PR-AUC, with precision, recall, F1-score and confusion matrices

## Files
| File | Purpose |
|---|---|
| download_bipad_landslides.py | Downloads landslide records from BIPAD |
| bipad_landslides_official_2026-12-28.csv | Records downloaded on 28 December 2026 |
| merge_data.py | Joins the three sources into the final dataset |
| district_week_table.csv | Final dataset |
| requirements.txt | Python packages needed |

## How to rebuild the dataset
1. Install the packages: `pip install -r requirements.txt`
2. Download the district boundaries (GeoJSON zip) from the HDX link above into the same folder.
3. Run `python merge_data.py` (needs an internet connection for NASA POWER).

Running `download_bipad_landslides.py` again is optional. It gets newer records, so the counts may differ.

## Limitations
- Some landslide records are unverified, and some landslides may not be recorded.
- Rainfall is taken at one central point in each district.
