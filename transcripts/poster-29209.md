# Poster 29209

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/29209

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Welcome everyone. My name is Prakash Chippa and today I am going to present our recent research work, Astra, Adversarial Self-Supervised Training with Adaptive Attack. So the deep neural networks
are highly effective, but they are vulnerable to the adversarial examples. A small, carefully crafted perturbations can cause significant model failures. And traditional attack strategies, including in the self-supervised adversarial training, uses a heuristic fixed attack strategy approach, which fail to understand the model's learning dynamics.
and also does not establish any correspondence between the training examples and the attack strategy parameters which makes these attack strategies suboptimal
If we design a learnable attack strategies using a separate strategy network, these networks operate on the same input and it aims to learn three different distributions for each attack parameters, iterations, perturbations and the step size. And interestingly, this, the learning of
of this particular network is operates on the loss objectives of the standard target network so so in order to compute the in order to compute the rewards we use we update the gradient of this strategy network using reinforce method
So this is the complete proposed framework ASTRA where besides the standard self-supervised AT settings we have we deployed this strategy networks which provides adaptable perturbations to each examples and from the other from the loss objectives we have also introduced a novel loss object.
Objective is called miscontrast which we can discuss in the next slide and another important observation is the SSL reward for the strategy networks which is based on the loss objectives of the target network itself. So the gradient computation is carried out using the reinforcement and one important observation about the how the how the network changes its
convergence of the adaptive strategy of the networks so you can see this is for the specific one of the attack parameter so the initial phase
Network tends to explore the different values of the different values of the parameters attack parameters and eventually it converts to some of the specific values based on the models learning dynamics and based on the data set images it has.
So coming to the mixed contrastive loss, it aligns the representation of clean view to its corresponding perturbation view, which is based on the adaptive perturbation attack parameters. This provides a added robustness to the training in a way that it consistently able to align the attack.
But at a cell view too, it's a clean view. Coming to the results part, our proposed method Astra outperformed on several benchmarks in self-supervised AT methods across different data set benchmarks here. And also the detailed results are in the paper where we have done comparison across different evolution protocols also.
And coming to the detailed analysis on the Astra about the label efficiencies. So when it compared to the ACL baseline method, Astra consistently outperform with improved robustness across the different range of label efficiencies. Similarly for the robustness overfitting when training extended to 2000 epochs.
Astra's robust now shows better I mean it avoids the overfitting for the robustness and consistently performs better than the baseline ACL.
And in the modularity part, Astra is really works well with as in a plug and play module so that we have shown with another two self-80 methods R-O-C-L and Dyna -C-L. When it is included with the Astra, it improved their performance. I thank you everyone and all the people who are visiting ICLR 2025.
Life, we welcome you to our poster session also. Thank you so much.
