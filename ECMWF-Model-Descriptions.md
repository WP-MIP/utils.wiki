# Background
Forecasts from ECMWF appear only in the Own Initial Conditions (OIC) stream of WP-MIP.  However, because operational ECMWF analyses are used for the SIC stream, these forecasts apply to both streams.  The ECMWF contributions are archived under the WMO identifier "ecmf".

# Physical Model

The physical model contribution is based on ECMWF’s operational Integrated Forecasting System (IFS). Forecasts prior to 12 November 2024 use cycle 48r1, and those afterwards use cycle 49r1. The IFS employs a semi-implicit, semi-Lagrangian dynamical core with a spherical-harmonic spectral representation in the horizontal and a cubic-octahedral reduced Gaussian grid (Malardel et al. 2016). The horizontal resolution is TCo1279, corresponding to a spectral truncation at total wavenumber 1279 and an average grid spacing of ~9 km. Vertically, the model uses a pressure-based hybrid η-coordinate with 137 levels extending from the surface to ~0.01 hPa, discretised using a third-order finite-element method. A full description of the physical parametrizations is provided in ECMWF R-D (2023) for cycle 48r1 and ECMWF R-D (2025) for cycle 49r1. The IFS is coupled to the ¼<sup>o</sup> NEMO ocean model.

| Configuration | Value |
| --- | --- |
| Grid Spacing | 0.08<sup>o</sup> |
| Time Step | 450 s |
| Number of Levels | 137 |
| Model Top | 0.01 hPa |

# AI Model

The Deterministic Artificial Intelligence Forecasting System (AIFS-Single) version 1.1 is a global data-driven forecasting system developed and used operationally at ECMWF. It uses a Graph Neural Network–based encoder–decoder architecture together with a sliding-window transformer processor to produce 6-hourly forecasts. The model predicts temperature, geopotential height, specific humidity, and horizontal and vertical winds on 13 pressure levels, together with a suite of surface and land-surface variables including sea-level pressure, 2 m temperature, 10 m and 100 m winds, total precipitation, snowfall, short-wave and long-wave downwelling radiation, total/low/medium/high cloud cover, soil moisture and soil temperature in the 0-7 cm and 7-28 cm layers, and runoff.

AIFS-Single v1.1 is trained and run at N320 horizontal resolution. It is pre-trained on ERA5 (1979-2022) for ~260 000 steps using a cosine learning-rate schedule that increases from 0 to 10<sup>-4</sup> during the first 1 000 steps before decaying to 3x10<sup>-7</sup>. A subsequent rollout fine-tuning phase is performed using operational IFS analyses (2016-2022), with a local learning rate decreasing from 8x10<sup>-7</sup> to 3x10<sup>-7</sup> while progressively increasing the autoregressive forecast horizon. Training uses the AdamW optimiser and an area-weighted mean-squared-error loss with variable-specific scaling and vertically decreasing weights, which reduces the influence of upper-level and vertical-velocity errors. Further details are provided by Lang et al. (2024). Model weights are publicly available under a CC-BY-4.0 license here: https://huggingface.co/ecmwf/aifs-single-1.0

| Configuration | Value |
| --- | --- |
| Grid Spacing | 0.25<sup>o</sup> |
| Time Step | 6 h |
| Number of Levels | 13 |
| Model Top | 50 hPa |

# Hybrid Model

| Configuration | Value |
| --- | --- |
| Grid Spacing | XX<sup>o</sup> |
| Time Step | XX s |
| Number of Levels | XX |
| Model Top | XX hPa |
