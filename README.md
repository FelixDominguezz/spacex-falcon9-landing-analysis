# SpaceX Falcon 9 — First Stage Landing Analysis

Data collection, cleaning, exploratory analysis and an interactive dashboard for SpaceX Falcon 9 launches, with the goal of understanding what drives a successful first-stage landing. SpaceX advertises Falcon 9 launches at about 62 million dollars, against 165 million or more for other providers, mostly because the first stage can be reused. Predicting the landing helps estimate the cost of a launch.

This repository holds the first parts of the IBM Data Science Professional Certificate capstone (Coursera).

## Pipeline
Run the notebooks in order. Each step produces data used by the next one. The dashboard (step 06) is a standalone Dash app.

| # | File | What it does |
|---|---|---|
| 01 | `01_web_scraping_wikipedia.ipynb` | Scrapes the Falcon 9 / Falcon Heavy launch tables from a fixed Wikipedia revision with BeautifulSoup. Builds a DataFrame with 121 launch records and saves `spacex_web_scraped.csv`. |
| 02 | `02_data_wrangling.ipynb` | Counts launches per site, orbit and landing outcome. Turns outcomes into a binary `Class` label (1 = landed, 0 = did not). Overall success rate is about **67%**. Saves `dataset_part_2.csv`. |
| 03 | `03_eda_with_sql.ipynb` | Loads the data into SQLite and answers 10 questions with SQL: launch sites, NASA (CRS) payload total (45,596 kg), average payload of F9 v1.1 (2,928 kg), first ground-pad landing (2015-12-22), heaviest payloads, mission outcomes, landing outcome ranking. |
| 04 | `04_eda_and_feature_engineering.ipynb` | Visualizes success vs. flight number, payload, launch site, orbit and year. Builds the feature set with one-hot encoding and saves `dataset_part_3.csv`. |
| 05 | `05_launch_sites_folium_map.ipynb` | Interactive Folium map: launch sites, success/failure markers per site and distances from a launch site to the coastline and other nearby points. |
| 06 | `06_spacex-dash-app.py` | Interactive Plotly Dash dashboard built on `spacex_launch_dash.csv`. A launch site dropdown drives a pie chart of successful launches (all sites, or success vs. failure for one site). A payload range slider drives a scatter plot of payload mass vs. launch outcome, colored by booster version. |

## Dashboard (Plotly Dash)
The dashboard lets you explore the launch records interactively:

- **Launch site dropdown:** choose all sites or a single one. With all sites selected, the pie chart shows each site's share of successful landings. With one site selected, it shows that site's success vs. failure counts.
- **Payload range slider:** restricts the scatter plot to a payload mass range, so you can compare light and heavy payloads.
- **Scatter plot:** payload mass against landing outcome, colored by booster version.

## Main findings
- The yearly landing success rate kept rising from 2013 to 2020.
- In LEO orbits success is related to the number of flights, while in GTO it is not.
- Launch sites are near the coastline (about 0.86 km away), railways (about 0.99 km from the Closest Railway), and highways (about 0.59 km from Samuel C. Phillips Parkway), but far from densely populated areas: the closest city, Titusville, is more than 23.40 km away. These distances were measured from CCAFS SLC-40.


## Data Cleaning Note: KSC LC-39A Coordinates

The raw dataset records KSC LC-39A at (28.573255, -80.646895), which is 5.69 km from Launch Complex 39A and points to the general Kennedy Space Center area instead. Before generating the Folium maps and calculating proximity distances, the coordinates are updated to the pad's actual location:
```python
spacex_df.loc[spacex_df['Launch Site'] == 'KSC LC-39A', ['Lat', 'Long']] = [28.608227, -80.604282]
```

## Data
The notebooks download their inputs from the IBM course storage (`dataset_part_1.csv`, `dataset_part_2.csv`, `Spacex.csv`, `spacex_launch_geo.csv`, `spacex_launch_dash.csv`) and from [Wikipedia](https://en.wikipedia.org/wiki/List_of_Falcon_9_and_Falcon_Heavy_launches).

## How to run
```bash
git clone https://github.com/FelixDominguezz/spacex-falcon9-landing-analysis.git
cd spacex-falcon9-landing-analysis
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook notebooks/
```
Notebooks 04 and 05 were written for JupyterLite and begin with `piplite` / `js` cells. Remove those lines to run locally. The SQL notebook creates a local `my_data1.db`, which is ignored by Git. The dashboard needs `dash` and `plotly`, which are listed in `requirements.txt`.

## Stack
Python · pandas · NumPy · Matplotlib · seaborn · BeautifulSoup · SQLite · Folium · Plotly Dash
