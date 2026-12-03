# Annual Precipitation Change Detection over Nepal Using Differencing Technique

## 1. Project Overview

This project analyzes annual precipitation variability and spatial changes over Nepal using satellite-based precipitation data.

The analysis uses NASA Global Precipitation Measurement (GPM) IMERG Monthly data, Google Earth Engine, Python, and Xarray.

The differencing technique identifies year-to-year changes in annual precipitation and helps examine the spatial distribution of precipitation increases and decreases across Nepal.

## 2. Objectives

- Extract monthly precipitation data over Nepal.
- Estimate annual precipitation totals.
- Calculate year-to-year precipitation differences.
- Map annual precipitation change across Nepal.
- Estimate the mean annual precipitation change over the study period.

## 3. Data Source

**Dataset:** NASA GPM IMERG Monthly V07

**Platform:** Google Earth Engine

**Study Area:** Nepal

**Temporal Coverage:** 2015–2024

## 4. Tools and Libraries

- Python
- Google Earth Engine
- Geemap
- Xee
- Xarray
- NumPy
- Matplotlib

## 5. Methodology

The workflow consists of:

1. Authentication and initialization of Google Earth Engine.
2. Extraction of Nepal's administrative boundary.
3. Accessing NASA GPM IMERG Monthly precipitation data.
4. Clipping precipitation data to Nepal.
5. Converting monthly precipitation into annual totals.
6. Calculating annual precipitation differences using the Xarray differencing function.
7. Generating spatial maps of annual precipitation changes.
8. Calculating and mapping mean annual precipitation change.

The annual difference is calculated as:

\[
\Delta P_t=P_t-P_{t-1}
\]

Where:

- \(P_t\) represents annual precipitation in the current year.
- \(P_{t-1}\) represents annual precipitation in the previous year.
- \(\Delta P_t\) represents the annual precipitation difference.

## 6. Repository Structure

```text
Nepal-Annual-Precipitation-Change-Detection/
│
├── Precipitation_Annual_Change_Detection_using_Differencing_Technique.ipynb
├── README.md
├── requirements.txt
├── .gitignore
│
├── figures/
└── outputs/
```

## 7. How to Run

1. Open the notebook in Google Colab.
2. Install the required Python libraries.
3. Authenticate your Google Earth Engine account.
4. Initialize Earth Engine with an accessible Google Cloud project.
5. Execute the notebook cells sequentially.
6. Generate annual precipitation and precipitation change maps.

## 8. Expected Outputs

- Annual precipitation distribution maps.
- Year-to-year precipitation change maps.
- Mean annual precipitation change map.

## 9. Applications

This workflow supports precipitation variability analysis, hydroclimatic research, spatial assessment of rainfall changes, and climate-related studies in Nepal.

## 10. Author

Developed for geospatial and hydroclimatic analysis of Nepal using open-source Python tools and satellite-derived precipitation data.
