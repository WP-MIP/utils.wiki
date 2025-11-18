# Background
Forecasts from ECCC are generated using the operational versions of the modelling systems described here.  Within WP-MIP, they are archived under the WMO identifier "cwao".

# Physical Model
Physical model contributions from ECCC are identified as [ECCC-GDPS-v1](https://confluence.ecmwf.int/display/WPMIP/Encoding+details#Encodingdetails-Centrecodesandmodelversions).  These are based on the Global Environmental Multiscale (GEM) model developed by ECCC.  The model employs an iteratively implicit semi-Lagrangian formulation with a terrain-following hybrid pressure-based coordinate ([Girard et al. 2014](https://journals.ametsoc.org/view/journals/mwre/142/3/mwr-d-13-00255.1.xml)).  The global configuration adopts a Yin-Yang horizontal grid, in which two limited-area domains cover the full globe ([Qaddouri et al. 2011](https://rmets.onlinelibrary.wiley.com/doi/10.1002/qj.873)).  A full suite of physical parameterizations is described by ([McTaggart-Cowan et al. 2019](https://agupubs.onlinelibrary.wiley.com/doi/full/10.1029/2019MS001781)).

| Configuration | Value |
| --- | --- |
| Grid Spacing | 0.135<sup>o</sup> |
| Time Step | 450 s |
| Number of Levels | 84 |
| Model Top | 0.1 hPa |

# AI Model

| Configuration | Value |
| --- | --- |
| Grid Spacing | 0.25<sup>o</sup> |
| Time Step | 6 h |
| Number of Levels | 17 |
| Model Top | 1 hPa |

# Hybrid Model

| Configuration | Value |
| --- | --- |
| Grid Spacing | 0.135<sup>o</sup> |
| Time Step | 450 s |
| Number of Levels | 84 |
| Model Top | 0.1 hPa |