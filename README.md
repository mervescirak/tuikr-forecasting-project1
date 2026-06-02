# TÜİK Time Series Forecasting Project: Number of International Visitors

This repository contains an end-to-end, reproducible R-based time series forecasting project analyzing monthly international tourist arrivals (Number of Visitors) to Turkey. The historical data represents a structured time series sourced programmatically from the official TÜİK Data Portal.

## 1.  Project Specifications

TÜİK Data Set Name: Visitor's tourism income, number of person and average expenditure

TÜİK Theme / Category: Tourism

TÜİK Table Name: istab table format

tuikr Dataflow ID: NA (Bypassed via direct programmatic httr::GET URL query due to SDMX 401 API authentication errors, approved by instructor)

Selected Target Variable: Number of visitors (arrivals)

Data Frequency: Monthly

Time Coverage: January 2012 to March 2026

Latest Available Observation: March 2026

Forecast Target Period: April 2026

Date of Data Access: 2026-06-02

Key Package Dependencies: forecast, TTR, httr, readxl, dplyr, tidyr, stringr, zoo

## 2.  Analytical Research Objective

To accurately forecast international tourist arrivals for April 2026 using seven distinct candidate time series models, evaluating their forecasting accuracy metrics to determine a superior, unbiased model. This forecast supports hospitality operators, regional airlines, and government planning agencies in optimizing resource allocation and predicting spring tourism demand.

## 3.  Exploratory Data Insights (Stylized Facts)

Intense Annual Seasonality: Highly regular, recurring annual wave cycles with clear peaks in July and August (high summer) and troughs in January and February (low winter).

Deterministic Upward Trend: Clear long-term structural baseline growth indicating Turkey's expanding market share in global tourism.

Unprecedented Macroeconomic Shock: A massive structural break and collapse is observed during the year 2020, representing global border closures and travel lockdowns due to the COVID-19 pandemic. This structural outlier inflates residual variance across simple model frameworks.

## 4. Forecasting Model Comparison Matrix

All performance parameters compiled across the candidate algorithms are summarized below:

| Method | Bias | MAD | MSE | MAPE | RSFE | Tracking Signal | Next-Period Forecast |
|---------|--------:|--------:|--------:|--------:|--------:|--------:|--------:|
| Naïve Forecasting | 10786.57 | 861586.20 | 1183027147731 | 29.03% | 1833717 | 2.13 | 3,039,228 |
| Moving Average (k=12) | 35319.67 | 1491725.80 | 3151073706997 | 76.37% | 5651147 | 3.79 | 5,401,584 |
| Weighted Moving Average | 7753.20 | 537592.80 | 460190038812 | 19.34% | 1310291 | 2.44 | 3,138,718 |
| Exponential Smoothing | 61847.31 | 1503109.00 | 3189567981274 | 68.67% | 10575890 | 7.04 | 4,398,395 |
| Trend-Adjusted Exp. Smoothing | -114696.64 | 869817.90 | 1232070653574 | 30.27% | -19613126 | -22.55 | 3,004,842 |
| Linear Trend Projection | 0.00 | 1635872.90 | 3707746726175 | 92.08% | 0 | 0.00 | 4,427,941 |
| Regression with Trend & Dummies | 0.00 | 766334.60 | 1149504270815 | 55.55% | 0 | 0.00 | 3,296,245 |

## 5.  Superior Model Selection and Justification

The Regression with Trend and Seasonal Dummy Variables model is selected as the superior method. While the short-term Weighted Moving Average yields a lower historical MAPE (19.34%), it is a lag-based tracking mechanism that cannot project long-term structural shifts or seasonal cycles into future horizons independently. Classical decomposition models were bypassed due to the extreme 2020 pandemic anomaly, which heavily distorts static moving-average indexes.

The regression model successfully balances baseline growth alongside month-specific binary dummy indicators to map out annual seasonality. Quantitatively, it achieves a perfect Bias of 0.00 and a Tracking Signal of 0.00, proving it is entirely free from systematic over- or under-forecasting tendencies.

## 6.  Next-Period Forecast & Interpretation

Selected Model: Regression with Trend and Seasonal Dummy Variables

Forecast Period: April 2026

Point Forecast: 3,296,245 visitors

Interpretation: The model projects 3.29 million arrivals for April 2026. This is consistent with historical patterns, capturing the typical spring acceleration phase as regional tourism transitions away from the low winter season toward summer vacation demands.

## 7. Project Directory Structure

``` text
tuikr-forecasting-project1/
├── forecasting_project.Rmd            # Master analysis R Markdown notebook
├── forecasting_project.html           # Compiled HTML analytical report
├── tuikr-forecasting-project1.Rproj   # RStudio workspace project configuration
├── README.md                          # Repository documentation
├── .gitignore                         # Git file commit exclusions
└── outputs/
    ├── tables/
    │   ├── accuracy_comparison.csv    # Comparison matrix data table
    │   └── final_forecast.csv         # April 2026 target forecast metrics
    └── figures/
        ├── actual_series_plot.png
        ├── naive_forecast_plot.png
        ├── moving_average_plot.png
        ├── weighted_moving_average_plot.png
        ├── exponential_smoothing_plot.png
        ├── trend_adjusted_smoothing_plot.png
        ├── trend_projection_plot.png
        └── superior_method_plot.png
```

## 8.  Author

Student Name: Merve Şevval Çırak

Course Name: Quantitative Analysis For Decision Making
