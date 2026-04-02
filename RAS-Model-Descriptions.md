# Background
Forecasts from RAS are generated using the modified operational version of the modelling system described here. Within WP-MIP, they are archived under the WMO identifier "rums".

# Physical Model
Physical model contributions from RAS are identified as RAS-GM-v1. These are based on the SL-AV model developed jointly by INM RAS and Hydrometcentre of Russia. The model employs the semi-implicit semi-Lagrangian formulation at the regular lat-lon grid with variable resolution in latitude and  terrain-following hybrid pressure-based coordinate (Tolstykh et al 2017).  A full suite of physical parameterizations is described in (Tolstykh et al 2024).

| Configuration | Value |
| --- | --- |
| Grid Spacing | 0.1<sup>o</sup> lon; 0.08<sup>o</sup>-0.13<sup>o</sup> lat |
| Time Step | 270 s |
| Number of Levels | 104 |
| Model Top | 0.05 hPa |

# References
(Tolstykh et al 2017) Tolstykh M., Shashkin V., Fadeev R., Goyman G. Vorticity-divergence semi-Lagrangian global atmospheric model SL-AV20: dynamical core.  Geosci. Model Dev., 2017, vol. 10, pp. 1961-1983. DOI: 10.5194/gmd-10-1961-2017.

(Tolstykh et al 2024) Tolstykh  M. A., Fadeev R. Yu., Shashkin V. V., Zaripov R. B.,
Travova S. V., Goyman G. S., Alipova K. A., Mizyak V. G., Tischenko V. A., and Kruglova E. N. The SLAV072L96 Model for Long-range Meteorological Forecasts. Russian Meteorology and Hydrology, 2024, Vol. 49, No. 7, pp. 576–586  DOI: 10.3103/S1068373924070021
