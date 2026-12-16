# covid-19

Quick exploratory analysis of the early COVID-19 pandemic, written in March 2020 (the
RStudio project is named `corona_virusl`).

## What it covers

- `analysis/basic_stats.Rmd`: cumulative cases and deaths by country, aligned on days
  since each country's first case; case rates per head of population; new cases per week
  and per day; Australia against Italy, Iran, the US, China, South Korea, Taiwan and Japan;
  and a rough estimate of true infections back-calculated from deaths (assumed fatality
  rate 0.87%, 17.3 days to death, 6.18-day doubling time).
- `analysis/hospital_beds.Rmd`: a back-of-envelope count of ventilator-days for Australian
  cases (5% of cases needing a ventilator for 28 days).

The rendered pages are at https://dewoller.github.io/covid-19/

## Data

- Case counts come from the `coronavirus` R package (https://github.com/RamiKrispin/coronavirus),
  which the Rmd installs from GitHub when it runs; results will differ from the March 2020
  pages because the package now holds later data.
- Population comes from the `wpp2017` package (UN World Population Prospects 2017).
- `data/aihw-hse-233-data-tables.xlsx` is an AIHW hospital resources table, committed but
  not read by either report.

## Stack and how to rebuild

R with workflowr only (no drake or targets). `scripts/publish.sh` was the author's publish
helper and has a hard-coded path.

    Rscript -e 'workflowr::wflow_build()'

## Status

Unmaintained, archived 2026-12.
