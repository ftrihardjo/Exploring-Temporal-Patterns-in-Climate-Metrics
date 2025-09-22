# Exploring-Temporal-Patterns-in-Climate-Metrics

## Project

Researchers at a university need to analyze historical climate data to predict future weather patterns affecting local agriculture. The aim of this project is to create a comprehensive Jupyter Notebook that processes and visualizes climate data, as well as generating insights that can be utilized by climate scientists and researchers.

## Dataset Overview

This dataset provides daily weather observations from Heathrow, United Kingdom (STAID: 1860), spanning the period from 1979 to 2023. The data is sourced from https://www.kaggle.com/datasets/zongaobian/london-weather-data-from-1979-to-2023

## Data Content

DATE: Date in YYYYMMDD format.
TX: Daily maximum temperature in 0.1°C.
TN: Daily minimum temperature in 0.1°C.
TG: Daily mean temperature in 0.1°C.
SS: Daily sunshine duration in 0.1 hours.
SD: Daily snow depth in 1 cm.
RR: Daily precipitation amount in 0.1 mm.
QQ: Daily global radiation in W/m².
PP: Daily sea level pressure in 0.1 hPa.
HU: Daily relative humidity in %.
CC: Daily cloud cover in oktas.

## Results

Both humidity, percipitation, and average temperature form a sinusoidal seasonal pattern with period of one year. Average temperature has an increasing trend, while the humidity and percipitation both display similar trend across the timeframe. A lot of anomalies in percipitation where there are less anomalies in average temperature and humidity. Root mean squared error of average temperature, percipitation, and humidity are 0.3, 1.66, and 0.42 respectively. 