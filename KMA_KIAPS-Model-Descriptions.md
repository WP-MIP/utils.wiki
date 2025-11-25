# Background
Forecasts from KMA/KIAPS are generated using the operational versions of the modelling systems described here. Within WP-MIP, they are archived under the WMO identifier "rksl".

# Physical Model
Physical model contributions from KMA/KIAPS are identified as KIM-v1, KIM-v2. These are based on the Korean  Integrated Model (KIM) developed by the Korea Institute of Atmospheric Prediction Systems (KIAPS). The model employs a spectral element method on a cubed-sphere grid, along with scale-aware physics, to facilitate predictions across various scale (Hong et al., 2018). Recently, the model updated its the horizontal resolution from 12 km to 8 km along and revised the scale-awareness in the convective scheme. 

Two versions of the physical model have been run for the Same Initial Conditions (SIC) stream of WP-MIP. The first is the previous operational model (KIM3.9) with a 12 km horizontal resolution, while the second is the latest operational version, featuring an 8 km resolution. OIC is provided only by KIM-v1 (12 km).

## Version 1

| Configuration | Value |
| --- | --- |
| Grid Spacing | 0.125<sup>o</sup> |
| Time Step | 25 s |
| Number of Levels | 91 |
| Model Top | 0.01 hPa |

## Version 2

| Configuration | Value |
| --- | --- |
| Grid Spacing | 0.08<sup>o</sup> |
| Time Step | 15 s |
| Number of Levels | 91 |
| Model Top | 0.01 hPa |