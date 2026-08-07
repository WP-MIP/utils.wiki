# Background
Forecasts from NOAA are archived under the WMO identifier "kwbc".

# Physical Model
The U.S. National Centers for Environmental Prediction (NCEP) implemented version 16 of the operational Global Forecast System (GFS) on March 22, 2021, introducing major enhancements to both model dynamics and physical parameterizations (Yang et al., 2020). This version employs the Finite-Volume Cubed-Sphere (FV3) dynamical core (Lin, 2004; Putman and Lin, 2007; Harris and Lin, 2013), offering improved scalability and conservation compared to the previous global spectral model. The model runs at a horizontal resolution of approximately 13 km with 127 vertical levels extending up to 80 km, using a hybrid sigma-pressure vertical coordinate. In terms of physics, radiation is represented by the Rapid Radiative Transfer Model for GCMs (RRTMG; Mlawer et al., 1997), while cloud microphysics are handled by the GFDL single-moment six-class scheme (Zhou et al., 2019), which simulates key hydrometeor species such as rain, snow, ice, and graupel. Turbulent mixing and convection are treated using a TKE-based eddy-diffusivity mass-flux (EDMF) boundary layer scheme (Han and Bretherton, 2019) and a scale-aware Simplified Arakawa-Schubert (SAS) convection scheme (Han et al., 2017). Land-surface processes are modeled using the Noah land surface model in conjunction with the GFS surface layer scheme. Additional upgrades include improved treatment of orographic and non-stationary gravity wave drag.

| Configuration | Value |
| --- | --- |
| Grid Spacing | 0.12<sup>o</sup> |
| Time Step | 150 s |
| Number of Levels | 127 |
| Model Top | 80 km |

# AI Model
The NCEP Environmental Modeling Center (EMC) is advancing data-driven machine learning (ML) systems for global deterministic and ensemble weather forecasting. Both systems are based on Google DeepMind’s GraphCast architecture (Lam et al., 2023), and have been fine-tuned and trained by EMC using NOAA datasets. The models operate on a 0.25° latitude-longitude grid (~28 km resolution) with 13 pressure levels and generate forecasts four times daily (00Z, 06Z, 12Z, and 18Z) extending up to 16 days. Near real-time hurricane track forecasts are expected to be available soon. These two systems constitute the first version of NOAA’s EAGLE (Environmentally-Aware Global Learning Environment) framework: Global-EAGLE-Solo and Global-EAGLE-Ensemble. Global-EAGLE-Solo is fine-tuned from GraphCast using NOAA’s Global Data Assimilation System (GDAS) data as both inputs and training targets (Tabas et al., 2025). It serves as a complementary ML-based forecast to the operational physics-based GFS.
Global-EAGLE-Ensemble is trained using a blend of NCEP operational GDAS analyses, ECMWF’s fifth-generation reanalysis (ERA5), and ECMWF high-resolution forecasts (HRES). It is initialized using initial conditions from the operational GEFSv12, with multiple model checkpoints used to generate a 31-member global ensemble (Wang et al., 2025).

| Configuration | Value |
| --- | --- |
| Grid Spacing | 0.25<sup>o</sup> |
| Time Step | 6 h |
| Number of Levels | 13 |
| Model Top | 50 hPa |

## AI Model Versions

| Version Number | Description |
| --- | --- |
| 00 | Initial forecast contribution as described above. |
| 01 | Update to correct a format conversion error for 00h forecasts of single-level fields (https://github.com/WP-MIP/.github/issues/56); all pressure-level fields and single-level fields beyond the 00h initialization are identical to v00. |

# References
Han, J., & Bretherton, C. (2019). Tke-based moist eddy-diffusivity mass-flux (EDMF) parameterization for vertical turbulent mixing. Weather and Forecasting, 34, 869–886. https://doi.org/10.1175/Waf-D-18-0146.1

Han, J., Wang, W., Kwon, Y., Hong, S., Tallapragada, V., & Yang, F. (2017). Updates in the NCEP GFS cumulus convection schemes with scale and aerosol awareness. Weather and Forecasting, 32, 2005–2017. https://doi.org/10.1175/Waf-D-17-0046.1

Harris, L., & Lin, S. (2013). A two-way nested global-regional dynamical core on the cubed-sphere grid. Monthly Weather Review, 141, 283–306. https://doi.org/10.1175/Mwr-D-11-00201.1

Lam, R., A. Sanchez-Gonzalez, M. Willson, P. Wirnsberger, M. Fortunato, F. Alet, S. Ravuri, T. Ewalds, Z. Eaton-Rosen, W. Hu, A. Merose, S. Hoyer, G. Holland, O. Vinyals, J. Stott, A. Pritzel, S. Mohamed, and P. Battaglia, 2023: Learning skillful medium-range global weather forecasting. Science, 382, 1416-1421, https://doi.org/doi:10.1126/science.adi2336.

Lin, S.-J., 2004: A “vertically Lagrangian” finite-volume dynamical core for global models. Mon. Wea. Rev., 132, 2293–2307.
Mlawer, E. J., et al. (1997). Radiative transfer for inhomogeneous atmospheres: RRTM, a validated correlated-k model for the longwave. Journal of Geophysical Research, 102(D14), 16663–16682.  https://doi.org/10.1029/97JD00237

Putman, W. M., and S.-J. Lin, 2007: Finite-volume transport on various cubed-sphere grids. J. Comput. Phys., 227, 55–78.

Tabas, S. S., J. Wang, W. Lei, M. Row, Z. Zhang, L. Zhu, J. Peng, and J. R. Carley, 2025: GFS-Powered Machine Learning Weather Prediction: A Comparative Study on Training GraphCast with NOAA’s GDAS Data for Global Weather Forecasts. NCEP Office Note 521, 33. https://doi.org/10.25923/xd3y-wy31.
Wang J., Tabas, S. S., Fu B., Cui L., Zhang Z., Zhu L., Peng J., Carley J., 2025: Develop a Hybrid ML and Physical Model Global Ensemble System, NCEP Office Note, under review

Yang, F et al, 2020: Development and Evaluation of NCEP's Global Forecast System Version 16.  UFS [Webnair ](https://ufs.epic-dev.noaa.gov/wp-content/uploads/2020/10/UFS_Webnair_GFSv16_20201022_FanglinYang.pdf)

Zhou, L., et al. (2019). The development of the FV3-based GFS physics suite in the Unified Forecast System. Bulletin of the American Meteorological Society. https://doi.org/10.1175/BAMS-D-19-0276.1
