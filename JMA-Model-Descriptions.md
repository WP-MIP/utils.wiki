# Background
Forecasts from JMA are generated using the operational global model (physical model)and  AI model as research products described here. In WP-MIP, the datasets are provided for the Own Initial Conditions (OIC) and Sub Project 1 (SP1) . The JMA contributions are archived under the WMO identifier "rjtd".

# Physical Model
The physical model contribution is based on JMA’s operational Global Spectral Model (GSM). The dataset is processed from the operational GSM products as of 2024 (JMA-GSM2303). 

GSM employs primitive equations to express resolvable motions and states of the atmosphere. The equations are numerically solved by a Semi-Implicit Semi-Lagrangian (SISL) method. In the horizontal direction, prognostic variables are spectrally discretized using triangular truncation at wavenumber 959 with a quadratic reduced Gaussian grid system (TQ959), corresponding to 0.125 degree (approximately ~13km) grid. In the vertical direction, the model has 128 layers up to 0.01 hPa. Physics parameterizations of convection, cloud, radiation, boundary layer, sea and land surface, sub-grid orographic processes, and non-orographic gravity wave are included in GSM. More details of GSM are described in [JMA (2025)](https://www.jma.go.jp/jma/jma-eng/jma-center/nwp/outline-latest-nwp/index.htm).

| Configuration | Value |
| --- | --- |
| Grid Spacing | 0.125<sup>o</sup> (~13 km) |
| Time Step | 300 s |
| Number of Levels | 128 |
| Model Top | 0.01 hPa |

# AI Model
For WP-MIP, the AI model contribution from JMA is based on the GraphCast ([Lam et al. 2023](https://www.science.org/doi/10.1126/science.adi2336)) architecture. The assets for the model are fine-tuned using the JMA’s global analysis from the GraphCast_operational (trained on ERA5 and IFS HRES).  All of the AI model products are created as research outputs, not for operation. 

Procedures of the fine-tuning are based on [Subich (2024)](https://arxiv.org/abs/2501.19374) with a few modifications, and are divided into 5 stages. In the first stage, 1 step (6 hours) time integration is trained with the learning rate of 7.5e-7. As the stages progress, length of the steps increases. The steps in second, third, fourth and fifth stages are set to 2 (12 hours), 4 (24 hours), 8 (48 hours), and 12 (72 hours) with the learning rate of 2.5e-6, 2.5e-6, 2.5e-7 and 7.5e-7 respectively. 

The training period is from 00UTC 1 January 2020 to 18UTC 28 December 2023.
 
| Configuration | Value |
| --- | --- |
| Grid Spacing | 0.25<sup>o</sup> |
| Time Step | 6 h |
| Number of Levels | 13 pressure levels + surface |
| Model Top | 50 hPa |