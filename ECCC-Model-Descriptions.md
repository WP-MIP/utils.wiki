# Background
Forecasts from ECCC are generated using the operational versions of the modelling systems described here.  Within WP-MIP, they are archived under the WMO identifier "cwao".

# Physical Model
Physical model contributions from ECCC are identified as [ECCC-GDPS-v1](https://confluence.ecmwf.int/display/WPMIP/Encoding+details#Encodingdetails-Centrecodesandmodelversions).  These are based on the Global Environmental Multiscale (GEM) model developed by ECCC, run using the configuration of the operational Global Deterministic Prediction Systems (GDPS).  The model employs an iteratively implicit semi-Lagrangian formulation with a terrain-following hybrid pressure-based coordinate ([Girard et al. 2014](https://journals.ametsoc.org/view/journals/mwre/142/3/mwr-d-13-00255.1.xml)).  The global configuration adopts a Yin-Yang horizontal grid, in which two limited-area domains cover the full globe ([Qaddouri et al. 2011](https://rmets.onlinelibrary.wiley.com/doi/10.1002/qj.873)).  A full suite of physical parameterizations is described by ([McTaggart-Cowan et al. 2019](https://agupubs.onlinelibrary.wiley.com/doi/full/10.1029/2019MS001781)).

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
The ECCC hybrid model consists of the [GDPS physical model](#physical-model) described above, with the large-scale state spectrally nudged to the [GEML AI model](#ai-model) solution.  A cutoff wavelength of ~2500 km is used to avoid nudging scales where GEML has deficient variability, with nudging applied only in the free-troposphere and only to the temperature and horizontal winds.  Time-varying nudging applies larger corrections near the 6-hourly forecast increments of GEML to avoid nudging towards a time-interpolated solution.  The equivalent temporally uniform nudging coefficients would have a relaxation time scale of 12 h.  A more complete description of the ECCC hybrid model is provided by [Husain et al. 2025](https://journals.ametsoc.org/view/journals/wefo/40/9/WAF-D-24-0139.1.xml).

| Configuration | Value |
| --- | --- |
| Grid Spacing | 0.135<sup>o</sup> |
| Time Step | 450 s |
| Number of Levels | 84 |
| Model Top | 0.1 hPa |