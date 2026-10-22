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

## Physical Model Versions

| Version | Description |
| --- | --- |
| 00 | Initial forecast contribution as described above. |
| 01 | Copy of v00 but with the [gh](https://codes.ecmwf.int/grib/param-db/156) field converted to height. |
| 02 | Copy of v01 but with the [tp](https://github.com/WP-MIP/.github/issues/40) field converted from m to kg m<sup>-2</sup> (equivalent to mm). |

# AI Model

The Deterministic Artificial Intelligence Forecasting System (AIFS-Single) version 1.1 is a global data-driven forecasting system developed and used operationally at ECMWF. It uses a Graph Neural Network–based encoder–decoder architecture together with a sliding-window transformer processor to produce 6-hourly forecasts. The model predicts temperature, geopotential height, specific humidity, and horizontal and vertical winds on 13 pressure levels, together with a suite of surface and land-surface variables including sea-level pressure, 2 m temperature, 10 m and 100 m winds, total precipitation, snowfall, short-wave and long-wave downwelling radiation, total/low/medium/high cloud cover, soil moisture and soil temperature in the 0-7 cm and 7-28 cm layers, and runoff.

AIFS-Single v1.1 is trained and run at N320 horizontal resolution. It is pre-trained on ERA5 (1979-2022) for ~260 000 steps using a cosine learning-rate schedule that increases from 0 to 10<sup>-4</sup> during the first 1 000 steps before decaying to 3x10<sup>-7</sup>. A subsequent rollout fine-tuning phase is performed using operational IFS analyses (2016-2022), with a local learning rate decreasing from 8x10<sup>-7</sup> to 3x10<sup>-7</sup> while progressively increasing the autoregressive forecast horizon. Training uses the AdamW optimiser and an area-weighted mean-squared-error loss with variable-specific scaling and vertically decreasing weights, which reduces the influence of upper-level and vertical-velocity errors. Further details are provided by Lang et al. (2024). Model weights are publicly available under a CC-BY-4.0 license here: https://huggingface.co/ecmwf/aifs-single-1.0

| Configuration | Value |
| --- | --- |
| Grid Spacing | 0.25<sup>o</sup> |
| Time Step | 6 h |
| Number of Levels | 13 |
| Model Top | 50 hPa |

## AI Model Versions

| Version | Description |
| --- | --- |
| 00 | Initial forecast contribution as described above. |
| 01 | Copy of v00 but with the [gh](https://codes.ecmwf.int/grib/param-db/156) field converted to height. |

# Hybrid Model

The ECMWF hybrid model consists of the IFS (cycle 49r1) with its large-scale state spectrally nudged toward forecasts from a custom-trained model-level version of AIFS-Single (AIFS-Single-ML). A total wavenumber cutoff of 21 (≈2000 km) is used to restrict nudging to synoptic and planetary scales, where AIFS-Single-ML provides reliable variability. Nudging is applied only to virtual temperature and vorticity, from the surface to just below the tropopause, using relaxation coefficients corresponding to a 12-hour timescale. See Polichtchouk et al. (2026) for more details.

AIFS-Single-ML differs from the operational AIFS-Single in several important respects. Most notably, it is trained to predict the full set of 137 IFS model levels rather than 13 pressure levels, allowing seamless coupling to the IFS without vertical interpolation. The ten-fold increase in predicted fields requires greater model capacity, and thus the latent-space processor width is increased from 1024 to 1536 channels. To maintain computational tractability, AIFS-Single-ML is trained at O96 spectral resolution (~120 km), substantially cheaper than the N320 (~28 km) used operationally. The training follows the AIFS structure of pre-training and rollout phases, but with modifications to avoid excessive smoothing when applied to model-level fields. The model is pre-trained on ERA5 (1979–2020) for 6-hour forecasts, followed by two constant-learning-rate rollout stages: first on ERA5 (1979–2020) and then on operational IFS analyses (2016–2020). To preserve realistic large-scale variability, the autoregressive horizon is limited to 36 h rather than the 72 h used for AIFS-Single, resulting in sharper and more physically consistent large-scale fields for nudging.


| Configuration | Value |
| --- | --- |
| Grid Spacing | 0.08<sup>o</sup> |
| Time Step | 450 s |
| Number of Levels | 137 |
| Model Top | 0.01 hPa |

## Hybrid Model Versions

| Version | Description |
| --- | --- |
| 00 | Initial forecast contribution as described above. |
| 01 | The AIFS-Single_ML guide has been fine-tuned on operational IFS analyses from 2016–2023 (rather than from 2016–2020 in v00). |
| 02 | Copy of v01 but with the [tp](https://github.com/WP-MIP/.github/issues/40) field converted from m to kg m<sup>-2</sup> (equivalent to mm). |

# References:

Malardel, S., N. Wedi, W. Deconinck, M. Diamantakis, C. Kuehnlein, G. Mozdzynski, M. Hamrud, and P. Smolarkiewicz (2016). A new grid for the IFS. ECMWF Newsletter No. 146-Winter 2015-16, 30–36.

ECMWF, R.-D. (2023). IFS documentation cy48r1 - part iv: Physical processes. https://www.ecmwf.int/en/elibrary/81370-ifs-documentation-cy48r1-part-iv-physical-processes.

ECMWF, R.-D. (2025). IFS documentation cy49r1 - part iv: Physical processes. https://www.ecmwf.int/en/elibrary/81626-ifs-documentation-cy49r1-part-iv-physical-processes

Lang, S., M. Alexe, M. Chantry, J. Dramsch, F. Pinault, B. Raoult, M. C. Clare, C. Lessig, M. Maier-Gerber, L. Magnusson, et al. (2024). Aifs–ecmwf’s data-driven forecasting system. arXiv preprint arXiv:2406.01465.

Polichtchouk, I., Clare, M.C.A., Chantry, M., Gascón, E., Maier-Gerber, M., Vanniere, B. and Lang, S., 2026. Hybrid weather prediction using spectral nudging toward machine-learning forecasts. arXiv preprint arXiv:2604.22522.