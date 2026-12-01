# Poster 29423

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/29423

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone, my name is He Kaihong from the Hong Kong Polytechnic University and I am glad here to share our work on ISAL 2025 and our topic is Accelerating 3D Molecule Generation via Jointly Geometric Optimal Transport.
And we have witnessed the power of generative AI in generating images, texts and videos, but can AI generate 3D molecules? The answer is yes. And in 3D molecule generation, we're aiming to generate atom coordinates and atom types.
But the existing molecule generation via machine learning face a key bottleneck, the speed. In particularly, diffusion model, it shows spherical molecule generation performance, but the problem is it is relatively slow. It requires 1000 sampling steps and for a larger scale inference the cost is more severe. Therefore recently
Researchers start to research on speed-up molecular generation via hybrid flow matching. It is a kind of simulation-free training paradigm, and it achieves faster molecular generation. As a problem, it is not optimal transport. Therefore, the accuracy and efficiency is still not satisfied.
Therefore our motivation is accelerating 3D molecule generation via jointly geometrical optimal transport. We want the transport from the noisy end to the molecules are straight and optimal, and from the noise distribution to the molecule distribution is also straight and optimal.
And the challenges in achieving this is the problem of multi-model atomic future space and the various sizes of molecules, therefore we propose optimal molecule transport and optimal distribution transport respectively.
Therefore, we present our framework Geometric Optimal Transport, or GOT. In first part, we propose optimal molecular transport. It maps the multi-modal features into a joint, equivalent and smooth representation space. And then we propose optimal distribution transport.
Optimal molecule transporter can ensure a straight transport from the noise to the molecule, but it cannot ensure the optimal transport, which means we want the transport along the red lines which is straight and optimal. Therefore we propose to estimate and purify the flow based on the estimated flow from the latent flow matching.
Therefore, we formulate our problem as minimizing the geometric transport cost, and the transport cost, it can be mathematically expressed in this equation. And for the experiment, we choose a wide of metrics including generation quality and generation efficiency.
They contain sustainability, validity, uniqueness, novelty, and significance. And for efficiency, we consider sampling steps as time and transport costs. We define as time as average running time to generate one significant molecule. And on QM9 dataset, which is a small dataset, Gordo achieves the fastest generation speed while shows promising generation.
performance. And for GOM drug, it is a large-scale dataset goes also achieves competitive performance on the GOM drug dataset and we also conduct an experiment on the transport cost and experiment whether the reduced transport cost by our method goes.
Also, we conducted experiments on controllable generation on QM9 assets. And we can see QM9
On QMNIDAS, as a G-O-A-T goes to obtain the optimal trade-off between generation quality, M-A-E and the speed sampling steps on conditional generation task. In conclusion, molecule generation via machine learning is probabilistic distribution transport. Therefore, accelerating this requires minimizing transport costs. Therefore, we develop a geometric optimal transport framework.
and we address its optimal molecular transport and optimal distribution transport. Thanks for your listening.
