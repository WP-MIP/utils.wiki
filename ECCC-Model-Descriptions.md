# Background
Forecasts from ECCC are generated using the operational versions of the modelling systems described here.  Within WP-MIP, they are archived under the WMO identifier "cwao".  The original submissions (v00) of the ECCC have been supplemented by v01 results, with differences arising only from migration to a new supercomputer: the results are meteorologically equivalent.

# Physical Model
Physical model contributions from ECCC are identified as [ECCC-GDPS-v1](https://confluence.ecmwf.int/display/WPMIP/Encoding+details#Encodingdetails-Centrecodesandmodelversions).  These are based on the Global Environmental Multiscale (GEM) model developed by ECCC, run using the configuration of the operational Global Deterministic Prediction Systems (GDPS).  The model employs an iteratively implicit semi-Lagrangian formulation with a terrain-following hybrid pressure-based coordinate ([Girard et al. 2014](https://journals.ametsoc.org/view/journals/mwre/142/3/mwr-d-13-00255.1.xml)).  The global configuration adopts a Yin-Yang horizontal grid, in which two limited-area domains cover the full globe ([Qaddouri et al. 2011](https://rmets.onlinelibrary.wiley.com/doi/10.1002/qj.873)).  A full suite of physical parameterizations is described by ([McTaggart-Cowan et al. 2019](https://agupubs.onlinelibrary.wiley.com/doi/full/10.1029/2019MS001781)).

| Configuration | Value |
| --- | --- |
| Grid Spacing | 0.135<sup>o</sup> |
| Time Step | 450 s |
| Number of Levels | 84 |
| Model Top | 0.1 hPa |

## Physical Model Versions

| Version | Description |
| --- | --- |
| 00 | Initial forecast contribution as described above. |
| 01 | Reproduction of v00 following supercomputer migration. |

# AI Model
The GEML model is a graph neural network that provides 6-hourly forecasts of the atmospheric state, based on the Graphcast ([Lam et al. 2023](https://www.science.org/doi/10.1126/science.adi2336)) architecture, trained 'from scratch' with randomly-initialized weights.  It predicts temperature, geopotential, specific humidity, and wind components (horizontal and vertical) at 13 atmospheric levels, and it also gives predictions of sea surface pressure, 2m temperature, and 10m horizontal wind components.  Although the model also predicts precipitation, this field **should not be used for verification** because of [problems in the fine-tuning step](https://github.com/WP-MIP/.github/issues/46).
 
The model was trained in three stages, inspired by the Graphcast training curriculum, using the ERA5 reanalysis ([Hersbach et al. 2020](https://rmets.onlinelibrary.wiley.com/doi/10.1002/qj.3803)) at 0.25° at 6-hourly intervals (0000, 0600, 1200, 1800 UTC) from 1979–2015 inclusive and the HRES initial conditions dataset from 2016–2021 inclusive, both downloaded from the [WeatherBench2 repository](https://sites.research.google/gr/weatherbench/) ([Rasp et al. 2024](https://arxiv.org/abs/2308.15560)).  The AdamW optimizer of [Lischilov and Hutter (2019)](https://arxiv.org/abs/1711.05101) was used throughout, with momentum parameters β1=0.9 and β2=0.95 with weight decay of 0.1 applied only to the two-dimensional weight matrices inside the MLP layers.

The first training stage consisted exclusively of 6h predictions with the ERA5 dataset.   This stage lasted for 300,000 batches of 32 forecasts each.  The learning rate increased from 0 to 10<sup>-3</sup> over the first 1,000 batches, then decreased from 10<sup>-3</sup> to 3·10<sup>-7</sup> with a single-stage cosine annealing schedule ([Loshchilov and Hutter 2017](https://arxiv.org/abs/1608.03983)).  The second training stage extended the forecasts to 12 autoregressive steps (72h) with a fixed learning rate of 3·10<sup>-7</sup>, beginning with 2-step forecasts and increasing the forecast length by one step every 1,000 batches.  This forecast stage continued using the ERA5 dataset.  The third training stage was a 'fine-tuning' stage using the HRES dataset, consisting of 5,000 batches of 12-step forecasts with the same constant learning rate of 3·10<sup>-7</sup>.  
 
Model weights are [available](https://huggingface.co/ECCC-ASTD-MRD/geml) under the Canada Open Government license, and these weights are compatible with [Deepmind's graphcast distribution](https://github.com/google-deepmind/graphcast).
 
| Configuration | Value |
| --- | --- |
| Grid Spacing | 0.25<sup>o</sup> |
| Time Step | 6 h |
| Number of Levels | 17 |
| Model Top | 50 hPa |

## AI Model Versions

| Version | Description |
| --- | --- |
| 00 | Initial forecast contribution as described above. |
| 01 | Reproduction of v00 following supercomputer migration. |
| 02 | The GEML model is fine-tuned on ECCC analyses for the period July 2020 to Dec 2023.  This is the version of GEML used to guide the operational hybrid model. |

# Hybrid Model
The ECCC hybrid model consists of the [GDPS physical model](#physical-model) described above, with the large-scale state spectrally nudged to the [GEML AI model](#ai-model) solution.  A cutoff wavelength of ~2500 km is used to avoid nudging scales where GEML has deficient variability, with nudging applied only in the free-troposphere and only to the temperature and horizontal winds.  Time-varying nudging applies larger corrections near the 6-hourly forecast increments of GEML to avoid nudging towards a time-interpolated solution.  The equivalent temporally uniform nudging coefficients would have a relaxation time scale of 12 h.  A more complete description of the ECCC hybrid model is provided by [Husain et al. 2025](https://journals.ametsoc.org/view/journals/wefo/40/9/WAF-D-24-0139.1.xml).

| Configuration | Value |
| --- | --- |
| Grid Spacing | 0.135<sup>o</sup> |
| Time Step | 450 s |
| Number of Levels | 84 |
| Model Top | 0.1 hPa |

## Hybrid Model Versions

| Version | Description |
| --- | --- |
| 00 | Initial forecast contribution as described above. |
| 01 | Reproduction of v00 following supercomputer migration. |
| 02 | A fine-tuned version of GEML (v02 above; as used in the operational hybrid system) is used as the spectral nudging guide.|