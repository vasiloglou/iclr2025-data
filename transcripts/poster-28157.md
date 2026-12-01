# Poster 28157

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/28157

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hi, my name is Haixin Zhong and I'm excited to present our work on Mergen's Orientation Maps, Mechanisms, Coding Efficiency and Robustness in collaboration with my colleagues. In the primary visual cortex, two types of spatial arrangements have been observed, pinwheel structures and salt-and-pepper organizations.
While classical models explain orientation maps through local cooperation and a winner -take-all mechanism, more recent study pointed to biological factors as a critical influences.
However, many of these studies look at these factors in isolation. This leaves open the question, what are the coordinated neural dynamics that shape the orientation map, and how do these structures contribute to coding efficiency and robustness in visual processing?
To answer this, we begin with the cross-species anatomical analysis. We find that the receptive field density in V1 can serve as a linear classifier to distinguish between pinwheel and the salt and pepper structures. This key variable influencing this density is the degree of visual field overlap among neurons.
To explore this further, we developed a biologically grounded self-evolving spiking neural network, SC-SNN. Unlike traditional models, SC-SNN incorporates realistic and anatomical features such as retinal topology, neuromorphology, and synaptic connectivity.
We begin by selecting white and image patches as inputs and imposing controlled visual field overlap across neurons. Neural connectivity is determined by a distance-based Gaussian function and neurons follow a leaky integrate and fire model. Learning in SESN is driven by two roles. First, a Hebbian rule or JAR rule.
Applied to feed-forward and lateral excitatory connections enables neurons to learn receptor fields and refine orientation tuning while avoiding over-excitation. Second.
The coloration measuring role governs inhibitory circuits and cross-type connections. It promotes orientation diversity by removing redundant activity through anti-correlation in E2 -I2E loops. Together, these roles drive the emergence of a well-organized orientation maps from natural image inputs.
We find that as the degree of a visual field overlap directly determines the result orientation map, our model closely matches anatomical data confirming this relationship. As shown here, decreasing a visual field overlap leads to a transition from structured pinwheel maps to disorganized salt and pepper maps.
This is because lower overlap weakens the lateral connections which disrupts map continuity. This results in line well with recent findings. We also find that pinwheel centers have heterogeneous connectivity. This allows them to respond to complex multi-orientation stimuli.
Our model also simulates developmental dynamics, reproducing pinwheel formation patterns observed experimentally in ferrets. Pinwheel maps are not just structurally distinct, they also bring computational advantages such as higher efficiency and greater robustness to noise.
We tested the networks under noisy conditions. Even with the added Gaussian noise, pinwheel-based maps maintain high response reliability compared to salt and pepper maps. They also show better efficiency, lower wiring cost, and higher information cost efficiency, and improved sparseness with increasing hypercolumn size.
In summary, how a spiking neural network captures the formation of both neural structures and a sudden paper organization, Mexican has connectivity, visual field overlap, and synaptic plasticity together determine the final topology. Neural structures in particular offer clear computational benefits, higher efficiency, and more robustness.
Thank you.
