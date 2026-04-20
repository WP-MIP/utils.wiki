# Background
The Unified Model (UM) has been run at the Met Office for our contribution to WP-MIP. The data have been generated with the newest version of the operational forecast model, which will become operational in January 2026. Within WP-MIP, the UM is under the WMO identifier “egrr”.

# Physical Model
The UM’s dynamical core is a semi-implicit semi-Lagrangian scheme solving the non-hydrostatic, fully compressible deep-atmosphere equations of motion (Wood et al., 2014). The primary atmospheric prognostics are the three-dimensional wind components, virtual dry potential temperature, Exner pressure, and dry density. Moist prognostics, for example the mass mixing ratio of water vapor, are advected as free tracers. The prognostic fields are horizontally discretized onto a staggered, regular longitude/latitude Arakawa C-grid (Arakawa and Lamb, 1977). By historical convention, global UM configurations are defined on 2 × N longitudes and 1.5 × N latitudes grid, with the version used here set to N1280 (approximately 10 km grid spacing in the mid-latitudes).
For the vertical co-ordinate system, a Charney-Phillips staggering (Charney and Phillips, 1953) method is used. There are 70 vertical levels, which are formulated with a terrain-following hybrid height co-ordinate approach. The model lid is set at 80 km. A more detailed description of the level sets can be found in the Walters et al. (2019) (see their supplementary material). Details of the closest configuration of the atmosphere and land to the model used for WP-MIP can be found in Willett et al. (2025).
The atmospheric model is also coupled with a fully dynamical ocean. Details of the ocean and sea ice setup are discussed in Guiavarc'h et al. (2025) and Blockley et al. (2024), respectively. For the WP-MIP simulations, the 1/4° resolution setup was used.

| Configuration | Value |
| --- | --- |
| Grid Spacing | 0.140625<sup>o</sup> x 0.09375<sup>o</sup>|
| Time Step | 240 s |
| Number of Levels | 70 |
| Model Top | 80 km |

# AI Model
The FastNet model is a graph neural network using an encode-process-decode structure on a reduced Gaussian grid developed jointly between the Alan Turing Institute and the Met Office (Daube et al. 2025a; Dunstan et al. 2025). FastNet uses an encode-process-decode structure to produce deterministic global weather predictions out to 10 days. The architecture is independent of spatial resolution and we have trained models at 1    and 0.25    resolution, with a six hour time step. FastNet uses a multi-level mesh in the processor, which is able to capture both short-range and long-range patterns in the spatial structure of the atmosphere. The model is pre-trained on ECMWF's ERA5 reanalysis data and then fine-tuned on additional autoregressive rollout steps, which improves accuracy over longer time horizons.

| Configuration | Value |
| --- | --- |
| Grid Spacing | O96 (~1<sup>o</sup>)|
| Time Step | 6 h |
| Number of Levels | 13 |
| Model Top | 50 hPa |

# References
Arakawa, A. and Lamb, V. R.: Computational design of the basic dynamic processes of the UCLA general circulation model, Methods Comput. Phys., 17, 173–265, 1977.

Blockley, E., Fiedler, E., Ridley, J., Roberts, L., West, A., Copsey, D., Feltham, D., Graham, T., Livings, D., Rousset, C., Schroeder, D., and Vancoppenolle, M.: The sea ice component of GC5: coupling SI3 to HadGEM3 using conductive fluxes, Geosci. Model Dev., 17, 6799–6817, https://doi.org/10.5194/gmd-17-6799-2024.

Charney, J. G. and Phillips, N. A.: Numerical integration of the quasi-geostrophic equations for barotropic and simple baroclinic flows, J. Meteor., 10, 71–99, https://doi.org/10.1175/1520-0469(1953)0102.0.CO;2, 1953.

Daube, E. G. and Coauthors, 2025: Technical overview and architecture of the FastNet Machine Learning weather prediction model, version 1.0, arXiv, 23 pp, https://doi.org/10.48550/arXiv.2509.17658.

Dunstan, T. and Coauthors, 2025: FastNet: Improving the physical consistency of machine-learning weather prediction models through loss function design, arXiv, 19 pp, https://doi.org/10.48550/arXiv.2509.17601.

Guiavarc'h, C., Storkey, D., Blaker, A. T., Blockley, E., Megann, A., Hewitt, H., Bell, M. J., Calvert, D., Copsey, D., Sinha, B., Moreton, S., Mathiot, P., and An, B.: GOSI9: UK Global Ocean and Sea Ice configurations, Geosci. Model Dev., 18, 377–403, https://doi.org/10.5194/gmd-18-377-2025, 2025.

Walters, D., Baran, A., Boutle, I., Brooks, M., Earnshaw, P., Edwards, J., Furtado, K., Hill, P., Lock, A., Manners, J., Morcrette, C. Mulcahy, J., Sanchez, C., Smith, C., Stratton, R., Tennant, W., Tomassini, L., Van Weverberg, K., Vosper, S., Willett, M., Browse, J., Bushell, A., Dalvi, M., Essery, R., Gedney, N., Hardiman, S., Johnson, B., Johnson, C., Jones, A., Mann, G., Milton, S., Rumbold, H., Sellar, A., Ujiie, M., Whitall, M., Williams, K., and Zerroukat, M.: The Met Office Unified Model Global Atmosphere 7.0/7.1 and JULES Global Land 7.0 1320 configurations, Geosci. Model Dev., 12, 1909–1963, https://doi.org/doi.org/10.5194/gmd-12-1909-2019, 2019.

Willett, M. R., Brooks, M., Bushell, A., Earnshaw, P., Smith, S., Tomassini, L., Best, M., Boutle, I., Brooke, J., Edwards, J. M., Furtado, K., Hardacre, C., Hartley, A. J., Hewitt, A., Johnson, B., Lock, A., Malcolm, A., Mulcahy, J., Müller, E., Rumbold, H., Rooney, G. G., Sellar, A., Ujiie, M., van Niekerk, A., Wiltshire, A., and Whitall, M.: The Met Office Unified Model Global Atmosphere 8.0 and JULES Global Land 9.0 configurations, EGUsphere [preprint], https://doi.org/10.5194/egusphere-2025-1829, 2025.

Wood, N., Staniforth, A., White, A., Allen, T., Diamantakis, M., Gross, M., Melvin, T., Smith, C., Vosper, S., Zerroukat, M., and Thuburn, J.: An inherently mass-conserving semi-implicit semi-Lagrangian discretization of the deep-atmosphere global non-hydrostatic equations, Q. J. R. Meteorol. Soc., 140, 1505–1520, https://doi.org/10.1002/qj.2235, 2014.