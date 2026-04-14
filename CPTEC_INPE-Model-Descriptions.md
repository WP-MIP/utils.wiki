# Background
The own initial conditions (OIC) forecasts from CPTEC/INPE are initialized with atmospheric initial conditions obtained from the Global Data Assimilation System (GDAS) of the National Centers for Environmental Prediction (NCEP) weather forecast model in the USA. The same initial conditions (SIC) runs are initialized with atmospheric initial conditions provided by the European Centre for Medium Range Weather Forecasts (ECMWF). For both OIC and SIC runs, the total sea-surface temperature (SST, not the anomaly) from the National Oceanic and Atmospheric Administration (NOAA, Lazarus et al., 2007) of the day prior to the start (initialization) date of each start date was kept constant during the 15 days of integration (persisted SST). Forecasts from CPTEC/INPE are archived under the WMO identifier "sbsj".

# Physical Model
CPTEC/INPE model version used for WP-MIP is the current operational global spectral model developed for numerical subseasonal and seasonal predictions, known as the Brazilian Global Atmospheric Model (BAM) version 1.2 (BAM-1.2, Guimarães et al., 2019; Guimarães et al., 2021; Coelho et al. 2021; Coelho et al., 2022). This model has different options for dynamical and physics parametrizations. A semi-implicit semi-Lagrangian advection scheme is used for all prognostic variables. The physical processes are similar to the previous version (BAM-1.0) and are described in Figueroa et al. (2016) and Guimarães et al. (2019), including: microphysics from Morrison et al. (2009), the IBIS-CPTEC surface model (Kubota, 2012), the long-wave radiation scheme developed by Chou et al. (2001) (CLIRAD-LW), the short-wave radiation scheme developed by Chou and Suarez (1999) (CLIRAD-SW), the latter modified by Tarasova and Fomin (2000), the Bretherton–Park moist diffusion scheme (Bretherton and Park, 2009) for the planetary boundary layer (PBL), and the revised version of the simplified Arakawa–Schubert deep convection scheme (Han and Pan, 2011). The horizontal resolution used for WP-MIP is triangular truncation at 666 waves (TQ666, corresponding to a grid of 0.18◦ in latitude and longitude, approximately 20 km in latitude and longitude), and the vertical resolution is L64, representing 64 hybrid sigma-pressure vertical levels. 

| Configuration | Value |
| --- | --- |
| Grid Spacing | 0.18<sup>o</sup> |
| Time Step | 200 s |
| Number of Levels | 64 |
| Model Top | ~0.01 hPa |

# References
Bretherton, C.S. and Park, S. (2009) A new moist turbulence parameterization in the Community Atmosphere Model. Journal of Climate, 22, 3422–3448.
Chou, M.D. and Suarez, M.J. (1999) A solar radiation parameterization (CLIRAD-SW) for atmospheric studies. Suarez, M.J. (Ed.). Series on Global Modeling and Data Assimilation. Report number: NASA/TM-1999-104606/VOL15, pp 40. 

Chou, M.-D., Suarez, M.J., Liang, X.-Z., Yan, M.M.-H. and Cote, C. (2001) A thermal infrared radiation parameterization for atmospheric studies. Report number: NASA/TM-2001-104606/VOL19

Coelho, C. A. S., de Souza, D. C., Kubota, P. Y., Costa, S. M. S., Menezes, L., Guimarães, B. S., Figueroa, S. N., Bonatti, J. P., Cavalcanti, I. F. A., Sampaio, G, Klingaman, N. P., Baker, J. C. A. (2021) Evaluation of climate simulations produced with the Brazilian global atmospheric model version 1.2. Climate Dynamics. 56, 873- 898. https://doi.org/10.1007/s00382-020-05508-8 

Coelho, C. A. S., Baker, J. C. A., Spracklen, D. V., Kubota, P. Y. Souza, D. C., Guimarães, B. S., Figueroa, S. N., Bonatti, J. P., Sampaio, G., Klingaman, N. P., Chevuturi, A., Woolnough, S. J., Hart, N., Zilli, M., Jones, C. D. (2022) A perspective for advancing climate prediction services in Brazil. Climate Resilience and Sustainability. https://doi.org/10.1002/cli2.29 

Figueroa, S.N., Bonatti, J.P., Kubota, P.Y., Grell, G.A., Morrison, H., Barros, S.R., Fernandez, J.P., Ramirez, E., Siqueira, L., Luzia, G. and Silva, J. (2016) The Brazilian global atmospheric model (BAM): performance for tropical rainfall forecasting and sensitivity to convective scheme and horizontal resolution. Weather and Forecasting, 31, 1547–1572.

Guimaraes, B.S., Coelho, C.A.S., Woolnough, S.J., Kubota, P.Y., Bastarz, C.F., Figueroa, S.N., Bonatti, J.P., Souza, D.C. (2019) Configuration and hindcast quality assessment of a Brazilian global sub-seasonal prediction system. Quarterly Journal of the Royal Meteorological Society. Vol 146 (728). Pages 1067-1084. https://doi.org/10.1002/qj.3725 

Guimarães, B. S., Coelho, C. A. S., Woolnough, S. J., Kubota, P. Y., Bastarz, C. F., Figueroa, S. N., Bonatti, J. P., de Souza, D. C. (2021) An inter-comparison performance assessment of a Brazilian global sub-seasonal prediction model against four sub-seasonal to seasonal (S2S) prediction project models. Climate Dynamics. 56. Pages 2359-2375. https://doi.org/10.1007/s00382-020-05589-5

Han, J. and Pan, H.L. (2011) Revision of convection and vertical diffusion schemes in the NCEP global forecast system. Weather and Forecasting, 26, 520–533.

Kubota, P.Y. (2012) Variability of storage energy in the soil-canopy system and its impact on the definition of precipitation standard in South America (in Portuguese with abstract in English). PhD thesis, São José dos Campos, Brazil, Instituto Nacional de Pesquisas Espaciais (INPE).

Lazarus, S. M., Calvert, C. G., Splitt, M. E., Santos, P., Sharp, D. W., Blottman, P. F., and Spratt, S. M. (2007) Real-Time, High-Resolution, Space–Time Analysis of Sea Surface Temperatures from Multiple Platforms. Mon. Wea. Rev., 135, 3158–3173. https://doi.org/10.1175/MWR3465.1.

Morrison, H., Thompson, G. and Tatarskii, V. (2009) Impact of cloud microphysics on the development of trailing stratiform precipitation in a simulated squall line: comparison of one-and two-moment schemes. Monthly Weather Review, 137, 991–1007.

Tarasova, T.A. and Fomin, B.A. (2000) Solar radiation absorption due to water vapor: advanced broadband parameterizations. Journal of Applied Meteorology, 39, 1947–1951.


