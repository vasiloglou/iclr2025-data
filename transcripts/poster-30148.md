# Poster 30148

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/30148

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone, today I'll be presenting our work, Turtole Conditional Testing based on Localized Conformal p-Values, which was accepted at ACLIR 2025. In this talk, I will explain the motivation behind our approach, outline our methodology for constructing localized conformal p-Values, and discuss several applications.
demonstrating the practical benefit of our method.
Confirmable inference has become a popular tool in machine learning because it allows us to construct prediction intervals with finite sample guarantees under minimal assumptions, namely that the data are exchangeable. Traditional confirmable methods yield prediction intervals that ensure marginal coverage, that is, they guarantee that the response
falls within the interval on average over the data distribution. However, this marginal guaranteed can be insufficient in practice. For example, if the conditional distribution varies
Over different regions of the covariate space, a prediction interval that is marginally valid may not provide accurate local coverage. The gap motivates
The need for conditional testing framework, one that is sensitive to the local structure of the data. Recent advance have introduced the localized conformal prediction methods that use kernel function to waste the calibration data according to their similarity to a test point. Building on this idea, our paper proposed to invert.
Invert this localized prediction intervals to define what we called localized conformal p-values. These p-values are designed to capture the local behavior of the conditional distribution, making them a powerful tool for conditional testing. And we considered several applications of the...
LCP encompasses various conditional testing problems with different error criteria, and our main idea is to construct a p-value that focused on the conditional distribution of the test point rather than just the joint distribution. To achieve this, we employ a kernel function h.
That measures the similarity between the test point and each calibration point. The localized conformal p-value is calculated by comparing the non-conformity score of the test point with the scores of the calibration set weighted by the kernel similarities. A randomization step is introduced to ensure exact finding the sample validity. In simple terms, the LCP
For a given test point, it is defined as this, where tilde x2j is a randomly sampled point from a distribution defined by the kernel around x2j and xij.
This construction ensures that under the null hypothesis the p-value is uniformly distributed, thus controlling type I errors in a finite sample and we establish several key theoretical properties for the LCPs, for example finding the simple validity and robustness to covariance shift and the asymptotic behavior like this.
Let's now discuss how localized confirmatory values can be applied in practice.
First, the first one is conditional outlier detection. Traditional marginal p-values may miss outliers that are only locally anomalous. With LCPs, we detect conditional outliers observations whose condition distribution differs significantly from the calibration data.
By applying a modified BH procedure, our approach maintains finding sample control over the false discovery rate. The key idea is to apply the conditional calibration technique to achieve finding sample FDR control. We can achieve finding sample FDR control by our approach.
And the second application is conditional label screening in scenarios involving multi -variate response such as evaluating the faculty of clients produced by large language models is crucial to screen out unreliable outputs. Our framework allows for conducting a screening procedure that controls the FWER.
To summarize, our paper presents a new method for conditional testing using localized conformal p-values by incorporating local information that our kernel weighting and randomization step will obtain p-values that are valid in finite samples.
