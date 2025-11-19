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

| Configuration | Value |
| --- | --- |
| Grid Spacing | XX<sup>o</sup> |
| Time Step | XX s |
| Number of Levels | XX |
| Model Top | XX hPa |

# Hybrid Model

| Configuration | Value |
| --- | --- |
| Grid Spacing | XX<sup>o</sup> |
| Time Step | XX s |
| Number of Levels | XX |
| Model Top | XX hPa |
