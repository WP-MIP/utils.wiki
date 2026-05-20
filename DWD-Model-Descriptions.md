# DWD Model Descriptions

## Background

Forecasts from Deutscher Wetterdienst (DWD) are archived under the WMO identifier "edzw".

## Physical Model

DWD operates the ICOsahedral Nonhydrostatic (ICON) modeling framework
for global and regional numerical weather prediction, based on a
icosahedral-triangular grid (Zängl et al., 2015).  The submitted data
corresponds to the operational global horizontal resolution of
approximately 13 km (R03B07 grid) with 120 levels to 75km, using a
smooth level vertical coordinate (SLEVE) that transitions from
terrain-following near the surface to height-based coordinates aloft.

The physics suite includes a one-moment cloud microphysics scheme
(Seifert and Beheng, 2006) with prognostic treatment of four
hydrometeor classes (cloud droplets, ice crystals, rain, snow).
Radiation is computed using the ecRad radiation scheme developed by
Hogan and Bozzo (2018).  Subgrid-scale convection is parameterized
using the Tiedtke-Bechtold scheme (Tiedtke, 1989; Bechtold et al.,
2008).  Turbulent mixing is handled by a 1D TKE-based scheme with TKE
source terms from convection and gravity-wave drag (Raschendorfer,
2001 and Goeke and Machulskaya, 2021).  Land-surface processes are
represented by the TERRA-ML multi-layer soil model (Schulz et al.,
2016).  Subgrid-scale orographic effects are treated through separate
drag parameterizations for blocked flow and gravity wave breaking
(Lott, Miller, 1997) and non-orographic effects are described by Orr
et al (2010).

| Configuration | Value |
|---|---|
| Grid Spacing | ~13 km (R03B07) |
| Time Step | 120 s |
| Number of Levels | 120 |
| Model Top | 75 km |

## AI Model
AICON is a data-driven weather forecasting model developed by DWD
using the Anemoi framework, an open-source machine learning toolkit
collaboratively developed by ECMWF and European national
meteorological services (Anemoi; https://github.com/ecmwf/anemoi). The
model was trained on the ICON-DREAM reanalysis dataset, a
dual-resolution reanalysis produced based on operational March 2024 ICON
version spanning 15 years (2010-2024). Training data spanned 2010-2023, 
with 2024 reserved for validation and hyperparameter selection. ICON-DREAM provides
3-hourly global atmospheric states at ~13 km horizontal resolution on
the native icosahedral grid. AICON leverages graph neural networks and the attention
mechanism to learn atmospheric dynamics directly from this
high-resolution training data, enabling fast and efficient weather
predictions while preserving the native grid structure of the ICON
model. The training 
uses single 3-hourly prediction steps from ICON-DREAM reanalysis 
without multi-step autoregressive roll-out.

AICON uses 13 model levels, a subset of the ICON-DREAM levels, on a terrain-following hybrid height coordinate (SLEVE2). Interpolation to WP-MIP pressure levels spans several kilometres vertically, which can introduce artificial errors of up to 0.5K in temperature. **Version 00** data uses linear interpolation in pressure. Since the atmospheric lapse rate is approximately constant in the troposphere, interpolation linear in ln(pressure) is more accurate, and is provided as **version 01** data, which we recommend for analysis.

Note, that AICON is research project of DWD and not yet operational.


| Configuration | Value |
|---|---|
| Grid Spacing | ~13 km (R03B07) |
| Time Step | 3h |
| Number of Levels | 13 |
| Model Top | 21 km |

## References

Bechtold, P., Köhler, M., Jung, T., Doblas-Reyes, F., Leutbecher, M.,
Rodwell, M. J., Vitart, F., and Balsamo, G.: Advances in simulating
atmospheric variability with the ECMWF model: From synoptic to decadal
time-scales, Q. J. Roy. Meteor. Soc., 134,
1337-1351, 2008. https://doi.org/10.1002/qj.289

Goecke, T., and Machulskaya, E.: Aviation Turbulence Forecasting at
DWD with ICON: Methodology, Case Studies, and Verification,
Mon. Weather Rev., 149,
2115-2132, 2021. https://doi.org/10.1175/MWR-D-19-0383.1

Hogan, R. J., and Bozzo, A.: A flexible and efficient radiation scheme
for the ECMWF model, J. Adv. Model. Earth Syst., 10,
1990-2008, 2018. https://doi.org/10.1029/2018MS001364

Lott, F. and Miller, M.J. (1997) A new subgrid-scale orographic drag
parametrization: its formulation and testing. Quarterly Journal of the
Royal Meteorological Society, 123(537),
101-127. https://doi.org/10.1002/qj.49712353704

Orr, A., Bechtold, P., Scinocca, J., Ern, M., and Janisková, M. (2010)
Improved middle atmosphere climate and forecasts in the ECMWF model
through a nonorographic gravity wave drag parameterization. Journal of
Climate, 23(22), 5905-5926. https://doi.org/10.1175/2010JCLI3490.1

Raschendorfer, M.: The new turbulence parameterization of LM. COSMO
Newsletter No. 1, 89-97, 2001.

Schulz, J.-P., Vogel, G., Becker, C., Kothe, S., Rummel, U., and
Ahrens, B.: Evaluation of the ground heat flux simulated by a
multi-layer land surface scheme using high-quality observations at
grass land and bare soil, Meteorol. Z., 25,
607-620, 2016. https://doi.org/10.1127/metz/2016/0537

Seifert, A. and Beheng, K. D.: A two-moment cloud microphysics
parameterization for mixed-phase clouds. Part 1: Model description,
Meteorol. Atmos. Phys., 92,
45-66, 2006. https://doi.org/10.1007/s00703-005-0112-4

Tiedtke, M.: A comprehensive mass flux scheme for cumulus
parameterization in large-scale models, Mon. Weather Rev., 117,
1779-1800, 1989. [DOI](https://doi.org/10.1175/1520-0493(1989)117<1779:ACMFSF>2.0.CO;2)

Zängl, G., Reinert, D., Rípodas, P., and Baldauf, M.: The ICON
(ICOsahedral Non-hydrostatic) modelling framework of DWD and MPI-M:
Description of the non-hydrostatic dynamical core,
Q. J. Roy. Meteor. Soc., 141,
563-579, 2015. https://doi.org/10.1002/qj.2378
