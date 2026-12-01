# Poster 29244

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/29244

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hi everyone. Today I'm going to present our work, Surrogate Global Substitution to Seasonal Forecasting Extraglomeration Inspired Transformer. This research addresses a critical challenge in climate science, improving the accuracy of 2-6 weeks weather forecasting, which is at the time scale crucial for agriculture and resource management.
The rest trends for casting seeking the ability to access too long for initial atmospheric conditions to dominate yet too short for storing factors like ocean dynamics to influence the weather. The existing solutions rely on physics -based numerical weather prediction models, which are generally computationally expensive, or data-driven models like climax or 4Cs2S.
They treat Earth's spherical data as planar image and employ the transform model such as vision transformer. However, such planar projection will introduce critical distortions. The patches near the poles are stretched misrepresenting spatial relationships and incorrect shapes.
The left graph boundaries on the 2D grid are disconnected, ignoring the Earth's spherical continuity. As shown in our visualizations, the two patches also have the same chain, but they actually have different shape in the spherical view, this inconsistency will degrade the model performance, especially at high latitudes.
To address this, we propose Spheric T wishing over two geometry-inspired innovations. The first is the SacroPatch wishing to impose the spherical weather data into the latitude-aligned circular patching. Each patch represents a parallel between that equidistant spacing and uniform geometric.
The second is the Fourier enhanced self -attention with three circular patches of periodic signal with two pi special periodic. Then we apply discrete Fourier transform to convert the patches into frequency domain and perform self-attention in the frequency space to capture the global patterns, then revert back to the special domain.
Alright, it's a working model that accumulate errors. Sort it directly predicts with C2 for a 526 average, avoiding autoregressive drift. We better add a model on the RE5 with analysis datasets against leading data-driven models such as graph cost, time weather, and physical.
models such as ECD, NW and the CNI. The overall performance comparison shows that the CRT reduced the RSE in large margins over the best baselines. It outperforms the physics models like ECD and NW in geopotential and temperatures.
We also compare the proposed models with physics models, and we can find that the proposed models outperform these models in every pressure level.
The abrasion studies show that the grooming four-wheel transforms or circular patching degrades the accuracy by 8 to 50% within the 18-hour designs. Finally, we visualize our results on 6326 T20050 visualizations.
And we can find that higher I -axis values are primarily concentrated in polar errors and our models are performed best in the highlighted regions which refer to wind-flying our model designs. That's all.
