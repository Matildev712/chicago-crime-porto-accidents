# Urban Data Analysis: Road Accidents in Porto and Crime in Chicago

Two-part data science project following CRISP-DM: (1) how road accidents in the district of Porto changed between 2019 and 2023, and (2) whether street light outages and weather are linked to crime in Chicago, and whether arrests can be predicted.

> Data Science Project · BSc in Data Science, ISCTE · 2026/27 · Group project (Beatriz Teixeira, Inês Reis, Leonor Neves and Matilde Valadas)
>
> **My contribution:** wrote the code and ran the analyses together with Inês Reis (data cleaning, exploratory analysis, statistical models and arrest prediction), while the other two members led the report.

## Part 1: Road accidents in Porto (2019 vs. 2023)
- **Data:** Portuguese road safety authority (ANSR) accident records.
- **What we did:** cleaned and harmonised the two years, built monthly indicators (victims, severity, time of day, road surface, road layout, number of drivers) and compared them.
- **Findings:** slightly fewer accidents and fewer deaths in 2023, but more serious injuries; a higher share of accidents involving more than one driver, especially on bends (+7 p.p.); a peak at 6 pm in both years.

## Part 2: Crime in Chicago (2011–2018)
- **Data:** more than 2.3 million crime records, about 147,000 street light repair requests and eight years of daily weather data (Chicago Data Portal and Open-Meteo).
- **Questions and methods:**
  1. *Street light outages and night-time crime:* comparison before, during and after outages and regression models with fixed effects.
  2. *Weather and crime:* temperature, rain and snow vs. crime by type and location.
  3. *Predicting arrests:* logistic regression, decision tree, random forest and LightGBM, with learning curves, ROC-AUC, PR-AUC, F1, bootstrap confidence intervals and SHAP.
- **Findings:**
  - No statistically significant evidence of a consistent link between street light outages and night-time crime.
  - Temperature is associated with more assaults and threats; heavy rain and snow with fewer crimes in some categories, mostly outdoors at night.
  - **LightGBM** was the best arrest model (validation ROC-AUC 0.841; test ROC-AUC 0.829). Crime type and location type mattered most, and weather or lighting variables did not improve predictions.

![ROC curves for the arrest prediction models](figures/fig_detencoes_roc.png)

## Repository structure
```
part1_porto/porto_acidentes_2019_vs_2023.ipynb   Part 1 analysis
part2_chicago/chicago_1_limpeza.ipynb ...        Part 2 pipeline, notebooks 1 to 8:
                                                 cleaning, exploration, lighting, weather,
                                                 models and arrest prediction
figures/                                         figures used in the report
data/                                            small inputs (weather, community area map)
report/relatorio_parte1.pdf, relatorio_parte2.pdf  reports (Portuguese)
```
The raw crime, accident and street light datasets (several GB) are not included. They are public and available from the City of Chicago Data Portal and ANSR.

## Tech stack
Python · pandas · GeoPandas · scikit-learn · LightGBM · SHAP · statsmodels · pyfixest · matplotlib
