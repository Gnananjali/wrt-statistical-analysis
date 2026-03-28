# Weather Routing Tool – Statistical Analysis Extension

This project extends the Weather Routing Tool (WRT) by adding statistical analysis and visualization of weather data.

## 📌 Overview

The Weather Routing Tool is used to compute optimal ship routes based on weather conditions. While it uses weather data during routing, it does not provide built-in tools to analyze this data.

This project focuses on:
- Performing statistical analysis on weather data
- Visualizing weather patterns
- Understanding relationships between variables such as wind speed and wave height

---

## 📂 Files Included

- `analysis.py` – Main script for statistical analysis and visualization  
- `weather.nc` – Synthetic weather dataset used for analysis  
- `route.json` – Output route generated using WRT  
- `wave_timeseries.png` – Daily average wave height  
- `wind_timeseries.png` – Daily average wind speed  
- `wind_direction_timeseries.png` – Daily average wind direction  
- `wave_histogram.png` – Wave height distribution  
- `wind_histogram.png` – Wind speed distribution  

---

## ⚙️ Setup

Install required libraries:

```bash
pip install xarray netCDF4 matplotlib numpy
