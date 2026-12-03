# SpaceX Falcon 9 — First Stage Landing Analysis

Data collection, cleaning and exploratory analysis of SpaceX Falcon 9 launches, with the goal of understanding what drives a successful first-stage landing. SpaceX advertises Falcon 9 launches at about 62 million dollars, against 165 million or more for other providers, mostly because the first stage can be reused. Predicting the landing helps estimate the cost of a launch.

This repository holds the first part of the IBM Data Science Professional Certificate capstone (Coursera).

## Pipeline
Run the notebooks in order. Each step produces data used by the next one.

| # | Notebook | What it does |
|---|---|---|
| 01 | `01_web_scraping_wikipedia.ipynb` | Scrapes the Falcon 9 / Falcon Heavy launch tables from a fixed Wikipedia revision with BeautifulSoup. Builds a DataFrame with 121 launch records and saves `spacex_web_scraped.csv`. |
| 02 | `02_data_wrangling.ipynb` | Counts launches per site, orbit and landing outcome. Turns outcomes into a binary `Class` label (1 = landed, 0 = did not). Overall success rate is about **67%**. Saves `dataset_part_2.csv`. |
| 03 | `03_eda_with_sql.ipynb` | Loads the data into SQLite and answers 10 questions with SQL: launch sites, NASA (CRS) payload total (45,596 kg), average payload of F9 v1.1 (2,928 kg), first ground-pad landing (2015-12-22), heaviest payloads, mission outcomes, landing outcome ranking. |
| 04 | `04_eda_and_feature_engineering.ipynb` | Visualizes success vs. flight number, payload, launch site, orbit and year. Builds the feature set with one-hot encoding and saves `dataset_part_3.csv`. |
| 05 | `05_launch_sites_folium_map.ipynb` | Interactive Folium map: launch sites, success/failure markers per site and distances from a launch site to the coastline and other nearby points. |

## Main findings
- The yearly landing success rate kept rising from 2013 to 2020.
- In LEO orbits success is related to the number of flights, while in GTO it is not.
- Launch sites are close to the coastline (about 0.51 km in the measured example), railways and highways, but far from densely populated areas.

## Data
The notebooks download their inputs from the IBM course storage (`dataset_part_1.csv`, `dataset_part_2.csv`, `Spacex.csv`, `spacex_launch_geo.csv`) and from [Wikipedia](https://en.wikipedia.org/wiki/List_of_Falcon_9_and_Falcon_Heavy_launches). No data files are stored in this repository.

## How to run
```bash
git clone https://github.com/FelixDominguezz/spacex-falcon9-landing-analysis.git
cd spacex-falcon9-landing-analysis
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook notebooks/
```
Notebooks 04 and 05 were written for JupyterLite and begin with `piplite` / `js` cells. Remove those lines to run locally. The SQL notebook creates a local `my_data1.db`, which is ignored by Git.

## Stack
Python · pandas · NumPy · Matplotlib · seaborn · BeautifulSoup · SQLite · Folium
