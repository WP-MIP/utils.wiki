# The Weather Prediction Model Intercomparison Project Forecast Documentation

The Weather Prediction Model Intercomparison Project (WP-MIP) aims to identify the strengths and weaknesses of the current generation of physical, hybrid and artificial intelligence (AI)-based models.  These assessments will help to inform the development and deployment of these systems at operational centres.  The [WP-MIP project website](https://www.wcrp-esmo.org/activities/wp-mip) and the [project white paper](https://docs.google.com/document/d/1d6hh2C2YXvGsqgB6mnjhCEsjjHTHLz_HHqwcyqIX-ug/edit?tab=t.0) provide additional background and resources.  The project is led by the [WMO Working Group on Numerical Experimentation (WGNE)](https://www.wcrp-esmo.org/working-groups/wgne/) and is a [WMO Integrated Processing and Prediction Systems (WIPPS)](https://wmo.int/activities/wmo-integrated-processing-and-prediction-system-wipps) AI Pilot Project.

The key component of WP-MIP is the archive of forecasts for 2024 created by project contributors.  This archive is hosted by Environment and Climate Change Canada, and is accessible through the [Project Data Portal](https://hpfx.collab.science.gc.ca/~swpm001).  The forecast archive serves as the basis the for diagnostic and evaluation work that will become the primary scientific output of WP-MIP.

# Model Descriptions

A diverse set of global NWP models have been used to generate WP-MIP forecasts.  A basic description of each model is provided here to help data users to understand the source of each forecast contribution.  Further information can be obtained via the citations to the peer-reviewed literature included here.  The naming conventions follow those specified in the [project encoding details](https://confluence.ecmwf.int/display/WPMIP/Encoding+details#Encodingdetails-Centrecodesandmodelversions).

## Environment and Climate Change Canada (ECCC)
Forecasts from ECCC are archived under the identifier "cwao".

### Physical Model
Physical model contributions from ECCC are identified as [ECCC-GDPS-v1](https://confluence.ecmwf.int/display/WPMIP/Encoding+details#Encodingdetails-Centrecodesandmodelversions).  These are based on the Global Environmental Multiscale (GEM) model developed by ECCC.  The model employs an iteratively implicit semi-Lagrangian formulation with a terrain-following hybrid pressure-based coordinate ([Girard et al. 2014](https://journals.ametsoc.org/view/journals/mwre/142/3/mwr-d-13-00255.1.xml)).  The global configuration adopts a Yin-Yang horizontal grid, in which two limited-area domains cover the full globe ([Qaddouri et al. 2011](https://rmets.onlinelibrary.wiley.com/doi/10.1002/qj.873)).  A full suite of physical parameterizations is described by ([McTaggart-Cowan et al. 2019](https://agupubs.onlinelibrary.wiley.com/doi/full/10.1029/2019MS001781)).

| Configuration | Value |
| --- | --- |
| Grid Spacing | 0.135<sup>o</sup> |
| Time Step | 450 s |
| Number of Levels | 84 |
| Model Top | 0.1 hPa |

### AI Model

### Hybrid Model


## European Centre for Medium-Range Weather Forecasts (ECMWF)
Forecasts from ECMWF are archived under the identifier "ecmf".

### Physical Model

### AI Model

### Hybrid Model