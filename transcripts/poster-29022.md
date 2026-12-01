# Poster 29022

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/29022

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hi everyone, I'm Kaizheng. Today I will be presenting our paper Cradle Wrapper of Model Averaging for Uncertainty Estimation in Classification. This work is funded by the European Horizon Project Epistemic AI and is a collaboration with Fabio K1, David and Hans.
In neural networks, there are two main types of uncertainty we need to consider. Electronic uncertainty refers to data uncertainty which arises from the inherent randomness of the data generation process. Epistemic uncertainty relates to model uncertainty which is caused by a lack of knowledge.
Effectively estimating uncertainty in your network predictions and properly distinguishing between their electronic and epistemic forms is crucial for achieving robust performance.
This can also benefit virus downstream tasks like out -of-distribution detection. Vision neural networks and deep ensembles are widely used to estimate these uncertainties. Typically there are multiple forward passes to generate softmax probabilities, which are then averaged for the final prediction in classification problems.
One practical challenge here is that due to the high computational cost, only a limited number of forward passes can be performed at the prediction time.
And in this paper, we propose a so-called cradle wrapper method to improve the uncertainty quantification and prediction performance of these approaches given this constraint number of predictive probabilities and in a post-processing manner. So how does our cradle wrapper work? Let's consider a three-class classification task as an example. In a 2D probability simplex, the predictive sample
Samples from a Bayesian neural network or deep ensembles appear as multiple points within this triangle. From these predictive samples, we extract upper and lower probability bounds for each class, the parallel dashed lines in the figure. These probability intervals can then define a critical side on convex set of probability distributions.
Such a cradle set can be visualized as a convex hull in this case, and as a result, instead of relying only on the given samples, our cradle wrapper quantifies uncertainty based on this entire cradle set. In addition, instead of simply averaging these probabilities for the final prediction, we apply an intersection probability transform.
To obtain what we call the intersection probability, this represents a normalized probability vector within the probability interval system while equally considering the weight of the probability bounds for each class.
So to summarize, our Cradle Wrapper method allows us to compute the upper and lower entropy of the Cradle set for uncertainty estimation in the existing mathematical framework, and also use the intersection probability for making final predictions. So what are the benefits of our proposed Cradle Wrapper?
We conducted extensive experiments on several OD detection benchmarks testing across different dataset pairs and network architectures. Compared to baseline methods, our cradle wrapper provides better uncertainty quantification and improves OD detection quality.
Additionally, using the intersection probability helps achieve a lower expected calibration error on corrupted data. Thank you all for your attention. If you are interested in our work, please check out our full paper. I look forward to engaging discussions with you.
