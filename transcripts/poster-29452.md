# Poster 29452

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/29452

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

I am Ryuchikan from National Institute of Informatics in Japan. I would like to present our paper, Linear Mode Connectivity in Differentiable Tree Ensembles. Linear Mode Connectivity refers to a phenomenon in which model performance does not degrade even when using the updated parameters of multiple models.
Although this property does not generally hold due to random initialization of model parameters, previous studies have demonstrated that by accounting for symmetries such as neuron permutation, the linear mode connectivity can be achieved in deep learning. Verifying whether linear mode connectivity is achievable or not is important for machine learning community.
First, if linear model connectivity can be achieved by considering symmetry, it provides an explanation for why model training from different initializations succeeds every time. The machine learning community has observed that model training through non-convex optimization consistently succeeds, yet the underlying mechanism remains unclear. One possible explanation is the presence of equivalent local minima, and achieving linear model connectivity supports this hypothesis.
Furthermore, renewable connectivity is a required condition for parameter space averaging, which enables the merging of multiple models without additional inference costs. In this study, we focused on differentiable tree ensembles. Differentiable trees are a type of decision trees that have neural network-like features. Unlike traditional decision trees that rely on greedy search, differentiable trees use gradient descent to update their parameters.
Important point in our research is that tree ensembles exhibit unique symmetries, also known as invariances. These include tree permutation invariance, subtree flipping invariance, and splitting order invariance. By considering these tree specific invariances, we have successfully achieved linear model connectivity. Consequently, we gained valuable insights into both the training dynamics and the model matching.
This is a brief overview of our research. If you are interested in a detailed linear model connectivity perspective or true ensembles, please check our paper. Thank you for watching.
