# Poster 29825

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/29825

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

I'm going to present our work, though, a novel diffusion-based framework for offline multi-agent reinforcement learning. In offline multi-agent setting, the goal is to learn decentralized policies for our fixed dataset to maximize long-term return. The HGM principle and CDT -E per diem are core in multi-agent reinforcement learning and the foundation of our method.
A diffusion model generates data by learning to diffuse a multi -step noise process. Diffusion models have recently been used in reinforced learning as powerful behavioral generators. There are two main types: trajectory-based models, policy-based models. Diffusion models in multi -agent settings face two key challenges.
Scalability and poor cooperation Who tackles these challenges? We aim to build a diffusion-based multi -agent reinforced learning framework that supports decentralized execution, encourages inter-agent cooperation, and is backed by a strong theory like IGM in failure-based methods. So, we propose DOF, a diffusion framework built on IGD principle.
The additive principle, in the state said, even if each agent runs its own diffusion model independently, the overall outcome should be identical to that of a centralized joint model. This theory grounding is what allows our model framework to scale effectively. If we replace X with argmaxQ function.
This became the standard IGM formulation for value-based multi -agent reinforced learning. So the IGT principle is the generalization of IGM principle. So is a two-state diffusion framework for offline multi-agent reinforced learning. Each agent runs its own diffusion model with two key components.
Noise fertilization and data fertilization. Both suppose both trajectory level and policy level generation. We first introduce concat. In concat, each agent generates noise and data independently, and the global variables are formed by stacking them together.
public concord improve over concord by adding learningable weights before filtering agent-wise features after each agent generates locally data factorization combines their outputs into a consistent global trajectory our landmark common game shows why we need the dove
It enables agent to cooperate through structural generation and the activity principle. We filter fire data dough via magic game and active value game, doing its ability to model coordinate behavior through principal factorization. We evaluate dough on SMAC, SMACV2, and MPE benchmark.
We start first maps and varied data qualities. Across all settings, those consistent rank first or second during good performance. We update noise virtualization methods and first set W -concave performance best. During weight fusion boost performance color tests, we compare different data virtualization functions.
Attention performs best, but it adaptively builds agent outputs for better global recovery. To summarize, we proposed the IGD principle and built a DOE, a diffusion framework for offline multi-agent reinforced learning that achieves good performance. For more details, please refer to our paper and feel free to check out our GitHub for apps set or the code.
Thank you for your attention.
