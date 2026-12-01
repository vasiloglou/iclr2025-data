# Poster 27752

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/27752

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello, I'm Namgyu Kang. I'll be presenting the paper titled Pig, Physics-Informed Gaussians as Adaptive Parametric Mesh Representations. Physics-Informed Gaussians is a model that combines parametric learnable Gaussians with a neural network. These figures show how the Gaussians dynamically change their positions, shapes, scales, and values at each iteration in the Allen-Khan experiment.
The colors represent the magnitudes of the Gaussian values. The proposed physics-informed Gaussians combine feature embedding using Gaussian functions with lightweight MLP. Our approach uses trainable parameters for each Gaussian's coefficient value, mean, and standard deviation, allowing dynamic adjustments of their positions and shapes during training.
The physics -informed neural network, widely known as a PDE solver, takes physical variables such as coordinates as input and learns to output the solution of a PDE. It constructs the PDE residual loss using automatic differentiation and trains by incorporating initial and boundary conditions into the mean-square error loss.
However, due to the inherent spectrum bias in the neural networks, learning high-frequency components takes a long time. Recently, to address the spectrum bias problem in MLP, several models have been proposed.
that combine classical numerical meshes with neural networks. These models disentangle the trainable parameters from the input coordinates, minimizing the conventional spectral bias in MLPs. However, due to their fixed depth mesh structures, they face structure limitations in PDE learning performance.
To overcome this, we propose a novel model, physics-informed Gaussian, which combines parametric learnable Gaussian with a neural network. It serves as an adaptive mesh representation where Gaussian parameters are trained to dynamically adjust.
adjust their positions and shapes. This adaptability allows our model to optimally approximate PDE solutions unlike models with fixed parameter positions. Our model can also be interpreted
as a neural network, specifically as a combination of an radio basis function network with one hidden layer and a lightweight MLP. The solution is approximated by the following equation where the coefficient mean and standard deviation of each Gaussian are set as trainable parameters. Now for the experiments,
This is a training video for the Allen-Kahn equation where our best L2 relative error performance was 5 .933 times 10 to the minus 5. For the Helimer's equation, we achieved a performance of 2.12 times 10 to the minus 5.
For the Klein -Gordon equation the model achieved 2.36 times 10 to the minus 3. For the flow mixing problem the performance was 2.67 times 10 to the minus 4. In the high-frequency Helmholtz case our model shows
Better performance than the baseline pixel model with a result of 7.09 times 10 to the minus 3. For the lead-driven cavity problem, our model achieved better performance than the baseline PG-CAN model with an error of 4.04 times 10 to the minus 4.
Finally, in the inverse problem setting, our model demonstrated very fast predicting speeds on the Allen -Kahn equation. In the 100-dimensional Allen -Kahn forward problem, we achieved 8.88 times 10 to the minus 3 performance. For the 100-dimensional Poisson forward problem, the performance was 8.42 times 10 to the minus 3.
Thank you very much.
