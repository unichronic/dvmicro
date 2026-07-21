# COVID-19 Analysis Dashboard

An interactive Power BI dashboard for exploring COVID-19 cases, deaths, recoveries, testing, and mortality across countries and continents.

## Project contents

- [`MicroProject DV.pbix`](MicroProject%20DV.pbix) — Power BI report and data model.
- [`data/worldometer_data.csv`](data/worldometer_data.csv) — country-level dataset used by the report.
- [`screenshots/dashboard.png`](screenshots/dashboard.png) — preview of the dashboard layout.

## Dashboard

The report includes:

- headline cards for total cases, total deaths, death percentage, and tests performed;
- case totals by continent and country;
- death totals by continent and country;
- continent and country slicers for interactive filtering.

## Dataset

The CSV contains 209 country-level records with fields including population, total/new cases, total/new deaths, recoveries, active cases, testing totals, and WHO region. The data is a historical snapshot, so it should not be interpreted as a live COVID-19 tracker.

At the country level, the largest total-death counts in this snapshot are reported for the United States, Brazil, Mexico, the United Kingdom, and India. Aggregating the available country rows gives approximately 713,007 deaths; totals shown in the Power BI report may differ if its model uses a broader or differently refreshed snapshot.

## Opening the report

Open `MicroProject DV.pbix` in Power BI Desktop. If prompted, update the file path for `data/worldometer_data.csv`, refresh the model, and use the slicers to explore individual continents or countries.

## Data notes

This repository is for dashboard/portfolio demonstration and analysis. Confirm definitions, dates, and provenance before using the figures for research or public-health decisions.
