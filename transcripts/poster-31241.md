# Poster 31241

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/31241

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hi everyone, I'm going to present our work on universal generalization guarantees for Wasserstein distributional robust models. So the standard framework in machine learning to learn a model is as follows. You have a family of loss function f and samples from a population distribution p and then you learn with empirical risk minimization.
This is a very standard classification approach, but it is very sensible to many things in practice such as overfitting data correlations or biases. So we may view this as a sensitivity to distribution shift between the training data and new test data.
Our focus in this work is on the search time distribution near wrist optimization which proposes a solution for this issue. Distribution shifts in this framework are modeled as transport of distributions. So between the training data and some new test data which we modeled with a distribution queue, you can define transport plans.
And then you can define the optimal transport cost, which is this quantity, and which acts as a distance between distributions. So it allows to define an ambiguity set around a P-hat, which is a neighborhood with respect to this distance. So this is defined with respect to some radius row. Instead of...
Minimizing the NBLK risk, we can then learn with the certainty distribution near optimal optimization, where we minimize the worst case risk among all risks taken with respect to Q, where Q lies in the ambiguity set. So this defines this max function, which is our robust objective.
An important part of this approach is that we can have an exact generalization bound, so if you take the radius high enough, the empirical set will contain the true distribution P, leading to an exact bound where the objective, the robust objective bound with no approximate term the true risk.
So we're interested in theoretical guarantees on the radius in order to ensure this nice property. A natural choice for the radius is to look at an estimate of the Wasserstein distance between theta and pi. Unfortunately, this distance differs a lot from the data dimension, so we have this statistical bound in the literature where we have an exponential
Dependence with respect to the data dimension. So this suggests a very conservative value of rho, which is consistent with respect to the number of samples, n. In the specific context of research and robust optimization, yet, by working directly on the robust objective, generalization guarantees with dimensional-free rates have been proposed.
However, all these results are either approximate or derived in specific settings. In our work, however,
We propose generalization guarantees for the research generalist models with a reducing as whenever scrutiny of n with the exact bound and where we only assume the cost and loss function f to be continuous. So we easily capture unknown smooth processes that we can find in deep learning.
In order to have such a result, we worked on the duality formula, where we have this representation of the robust objective and we studied the dual function with non-smooth analysis tools.
So in this work we proposed exact generalization bounds for research and robust optimization. We were able to deal with a weight setting thanks to a non-smooth analysis tools and we could also extend to regularized rejections that are employed in practice. Thank you for your attention.
