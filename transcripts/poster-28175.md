# Poster 28175

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/28175

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Welcome to our recent work on continual learning over multiple dynamical systems with distribution shift. A dynamical system is basically a set of multiple interacting objects, and the dynamics of the system is determined by both the internal interactions within the system and the external environmental factors, given the observation of the history trajectories of such a system.
Our machine learning model is expected to predict the future trajectories based on the previous observation. Actually, the prediction over dynamical systems has been extensively studied. However, one problem that has been overlooked is that the dynamics of the system is subject to change over time. For example, given a system of water molecules,
When the temperature is low and the system is in the solid state, each molecule can only vibrate around a fixed position. When the temperature increases and the system enters the liquid state, the molecules can move around more freely, which means the dynamics has changed significantly.
When the temperature further increases and the system enters the gas state, the molecules have little interactions among each other. When the model is incrementally trained over such a system, at different stages, the model will exhibit catastrophic forgetting problem, which means that the model only remembers the most recently learned dynamics while forgetting the previously learned dynamics.
To this end, we propose the Mode-Switching Graph-ODE model, which is MSG-ODE. This model can learn across different systems with diverse dynamics without forgetting. The whole framework of MSG-ODE is built upon a Graph-ODE -based encoder-decoder structure.
The given observation is firstly encoded by spatial-temporal graph encoder into the latent space. Next, a graph ODE solver will generate the prediction of future trajectories in the latent space. After that, the predicted latent trajectories are then transformed back into the data space with a decoder to overcome the forgetting issue.
We adopt a subnetwork optimization strategy when learning a certain type of dynamics. Instead of updating the model parameters, we fix the parameter value with random initialization and optimize the topology of the network to encode the dynamics patterns. In this way, each type of dynamics can be encoded in the subnetworks, which is then saved as a binary mask.
During evaluation, MSGODE will automatically select the most proper mask by attempting to reconstruct part of the given observation. To summarize, MSGODE can learn over a sequence of systems with diverse dynamics. During evaluation, the model will automatically switch its mode according to the observed dynamics to predict the future trajectories.
MS-GODE is evaluated on physical and biological systems. The systems are configured differently and exhibit different dynamics.
