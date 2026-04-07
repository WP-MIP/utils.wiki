# Background
Forecasts from CMA are archived under the WMO identifier "babj".

# AI Model
CMA-AIM-GFS-Fengqing (FengQ for short), a collaborative achievement of the China Meteorological Administration and Tsinghua University, is a deep neural weather forecasting system that generates 6-hourly global predictions of atmospheric states. It adopts an Encode–Process–Decode architecture, where the encoder and decoder follow a hierarchical multi-scale design, employing learnable latent queries to aggregate and compress information across spatial patches of different scales.

Within the process module, FengQ transforms complex spatiotemporal interactions into latent physical state transitions, representing atmospheric evolution through the adaptive combination of spectral basis functions. 

## Inputs and Outputs
It produces forecasts for temperature, geopotential height, specific humidity, and horizontal and vertical wind components across 13 pressure levels, as well as key surface variables including sea-level pressure, 2 m temperature, and 10 m wind. In total, it outputs 69 standard variables and 1 operational variable (total precipitation).

## Training Strategies
The model was trained in two major stages using the ERA5 reanalysis dataset ([Hersbach et al. 2020](https://rmets.onlinelibrary.wiley.com/doi/10.1002/qj.3803)), sampled at 6-hourly intervals between 1979 and 2017. Training employed the AdamW optimizer with parameters β1=0.9,β2=0.95. Mixed-precision training and gradient checkpointing was used throughout to improve memory efficiency and training throughput.

The first stage focused on short-range, 6-hour residual prediction using ERA5 data, where the model generated the next frame conditioned on two preceding inputs. This phase consisted of 64,000 optimization steps with a batch size of 32, using a cosine-annealed learning rate schedule warmed up to 3×10-4 before decay. In the second stage, FengQ was fine-tuned for long-range autoregressive forecasting over 40 steps (240 h). The rollout horizon was gradually extended during training, with newly generated predictions reused as inputs while being detached to prevent gradient back-propagation through time. Residual targets were used for supervision, and per-step losses were exponentially down-weighted to emphasize early timesteps. Gradients were accumulated over rollout segments to maintain training stability and efficiency.
 
| Configuration | Value |
| --- | --- |
| Grid Spacing | 0.25<sup>o</sup> |
| Time Step | 6 h |
| Number of Levels | 13 |
| Model Top | ? hPa |
