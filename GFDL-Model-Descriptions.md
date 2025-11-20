# Background
GFDL Global SHiELD version 2024 ([Zhou et al. 2024](https://agupubs.onlinelibrary.wiley.com/doi/10.1029/2024MS004430)) contributes both OIC and SIC forecasts to WP-MIP. The OIC runs are initialized from [the operational NOAA model ](https://github.com/WP-MIP/utils/wiki/NOAA-Model-Descriptions) analyses (NCEP/GFS version 16), and the SIC runs are initialized from [the common ECMWF model](https://github.com/WP-MIP/utils/wiki/ECMWF-Model-Descriptions) analyses.  Within WP-MIP, they are archived under the project-defined identifier "gfdl".

# Physical Model
[SHiELD](https://www.gfdl.noaa.gov/shield/) is a unified prediction system for a variety of time and space scales designed for a wide array of applications. Our flagship global SHiELD configuration serves as the “core” for SHiELD development and the foundation for other configurations. It represents a major step forward in global extreme weather prediction with enhanced [Finite-Volume Cubed-Sphere Dynamical Core (FV3)](https://www.gfdl.noaa.gov/fv3/) algorithms, improved model initialization, and a holistically-developed, scale-aware suite of physical parameterizations optimized for the convective “gray zone” of resolutions below 10 km. It is designed to bridge the gap between traditional medium-range forecasting and global storm-resolving simulations while remaining computationally efficient for real-time forecasting.

| Configuration | Value |
| --- | --- |
| Grid Spacing | 6.5 km |
| Time Step (remapping) | 75 s |
| Time step (acoustic) | 9.375 s |
| Time step (physics) | 150 s |
| Number of Levels | 91 |
| Model Top | 40 hPa |

# AI Model
The AI-SHiELD is a machine learning emulator developed through a collaboration between the GFDL SHiELD team and the [Ai2](https://allenai.org/) [Climate Modeling](https://allenai.org/climate-modeling). Built upon the ACE2 ([Ai2 Climate Emulator version 2](https://allenai.org/blog/new-applications-of-ace2)) framework, its primary purpose is to serve as a high-speed surrogate or emulator for the computationally expensive full physical SHiELD model, thereby significantly accelerating weather forecasting. To achieve this, AI-SHiELD is trained on reanalysis and model output datasets, including ERA5 Reanalysis, UFS Replay, and SHiELD Replay data.
 
| Configuration | Value |
| --- | --- |
| Grid Spacing | 0.25<sup>o</sup> |
| Time Step | 6 h |
| Number of Levels | 16 |
| Model Top | 0-25.6 hPa |