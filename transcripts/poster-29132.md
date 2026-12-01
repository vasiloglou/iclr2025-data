# Poster 29132

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/29132

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello, so good to see you. And I will use this chariot this very good opportunity to introduce my paper. So I will suppose that you know the basic of diffusion models, for example, what is score function. And as you may know that diffusion models is very successful generating model for image data. But you know like image data are always very
of high quality let's say but you know there are still a lot of application that are not image for example tabular data or time series and all those data for example need
heavy preprocessing steps for example imputation for tabular data and interpolations for irregular times and all these types of preprocessing steps will introduce noise and hopefully even though we will have best kind of noise there are always some very good uncertainty quantification method that can give some prior for example in time series interpolation
Even though you interpret some points, but those points are also paired with confidence interval so that you can judge, for example, how confident you are about this prediction or let's say interpolation. And so the starting of this work is to utilize this statistical information to robustly optimize the future models. For example,
I suppose that the noise distribution is Gaussian and you know the diagonal vector of the noise distribution. So how can you use this information to optimize your diffusion models? And one baseline, for example, the joint diffusion models, so you concatenate real examples and noise examples and risk vector.
And in the backwater process of this baseline, you apply a classifier-free guidance in imposing low-risk regularization. So you can...
Really, it generates low risk examples in this regard. But as the experiments showed here, you will find that if you do this, it's usually the case that you will have imbalanced generated distribution. So my paper gives a good example of why this happens. So...
So we would like to solve this problem with a more formal and mathematical technique which is called risk-sensitive SD. So the difference between risk-sensitive SD and normal SD in diffusion models is that it has some drift and volatility terms are parameterized by a risk vector.
And this risk-sensitive ASD will be used to optimize some kind of perturbation instability, measuring the negative impact of noise samples. For example, if this turn is zero, then that means this tool can fully reduce the...
as a negative impact of no examples and we started for example on two cases which is one is Gaussian and the other is non-Gaussian and we also apply our conclusions in both situations to the current man fashion architectures of diffusion model for example VPSD continuous version of DDPM and VSD another choice of
of diffusion models and we give very detailed and a satisfactory theoretical conclusions of for this for different noise distributions and we also applied our methods to both toy examples and real examples and we observe we find that our method really works in both cases so thank you and I hope to see you in conference soon
