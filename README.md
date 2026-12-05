# Cali Air Quality Analysis

> 🚧 **Work in progress**: this repository is under active development.

Air quality analysis for Cali, Colombia, focused on three pollutants: **NO₂, PM2.5 and O₃**.

This project is part of my master's thesis (Master's in Information Technology for Data Analytics, Universidad de San Buenaventura Cali), developed during my Queen Elizabeth Scholars research internship at Concordia University (Canada). It uses Montréal as a point of comparison.

## Related project

The Montréal side of the comparison lives in its own repository:
[montreal-air-quality-analysis](https://github.com/naksu707/montreal-air-quality-analysis)

---

## Master's thesis (initial draft)

> The full document (in Spanish, LaTeX) is in the [`thesis/`](thesis/) folder. This is a first draft and does not include references yet.

### Research question

*How exposed is the population of Cali to air pollution levels that pose a risk to respiratory health, and which atmospheric variables explain those episodes, based on methods validated with Montréal data?*

### Problem statement

Air pollution is one of the main environmental health risks, especially for children, older adults and people with respiratory conditions. In Cali, the city's environmental authority (DAGMA) monitors air quality and publishes the data on the city's open data portal. The problem is not a lack of data, but that it is still unknown how exposed the population is to levels above the WHO air quality guidelines.

Pollutant concentrations also depend on atmospheric conditions, and because Cali lies between mountain ranges, relationships observed in other cities cannot be assumed to hold in the same way. Montréal, with more complete data (9 RSQA stations, 2013–2025, already consolidated), serves as a reference to develop and validate the methods, which are then retrained with Cali data.

**Scope:** Cali; PM2.5, NO₂ and O₃; health risk defined as exceeding the WHO air quality guidelines; exposure estimated at monitoring stations. Clinical data, economic costs and future projections are out of scope.

### Justification

As long as it is unknown how often the WHO guidelines are exceeded and which atmospheric conditions drive those episodes, neither the community nor environmental and health authorities have evidence to act on. The project is feasible because the data already exist and are open, and using Montréal as a reference makes it possible to test the methods on more complete data before applying them to Cali.

### Objectives

**General:** Assess the exposure of Cali's population to air pollution levels that pose a risk to respiratory health and identify the atmospheric variables that explain those episodes, based on methods validated with Montréal data.

**Specific:**

1. Characterize the air quality and atmospheric data sources for Cali and Montréal, assessing their coverage, completeness and reliability.
2. Design a methodology to estimate pollutant exposure against the WHO guidelines and model its relationship with atmospheric variables, validating it with Montréal data.
3. Develop models with Cali data that estimate population exposure and determine the atmospheric variables that explain pollution episodes.
4. Validate the models using performance metrics and compare the exposure results against the WHO guidelines.

---

## Data sources

| Source | Data | License |
|---|---|---|
| [DAGMA – Cali open data portal](https://datos.cali.gov.co/) | Hourly air quality and weather data by station | CC BY-SA |
| [RSQA – Ville de Montréal](https://donnees.montreal.ca/) | Air quality data used for the comparison | Open data |

## Planned structure

```
cali-air-quality-analysis/
├── data/          # Data sources and download instructions
├── notebooks/     # 01_build_daily_dataset, 02_data_review_cleaning, ...
├── reports/       # Figures and results
├── thesis/        # Master's thesis document (LaTeX, USB Cali template)
└── README.md
```

## Tech stack

Python · pandas · Jupyter Notebook · LaTeX

<div align="center">

Made by 💜 **[Maria Jose Ospina](https://github.com/naksu707)** 💜

</div>
