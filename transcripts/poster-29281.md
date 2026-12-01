# Poster 29281

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/29281

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone, my name is Vadim. I'm going to present you a paper called Improved Sampling Algorithms for Levy-Eto Fusion Models written by my colleagues Sergey Dasnima, Artem Mikhailov and me. So when the training data set is extremely imbalanced, common diffusion models based on Gaussian noise are known to show poor performance on under represented classes.
And it has recently been proposed to replace standard Wiener processes with alpha-stable Levy processes which allow for better diversity of the generated samples. You can see the qualitative difference between Wiener process and alpha-stable Levy processes for various values of alpha.
On the plot here, so the left plot is standard Wiener process and the center plot and the right plot are Levy processes with various alphas and on the right plot the value of alpha is smaller so which means that the probabilities of extremely large jumps are higher.
So in the original paper it was derived a reverse SDE which looks like this, so where S capital T alpha stands for the fractional score function which is approximated by a neural network and the last term is actually usually skipped at inference because it is a process of
Fine adoration in contrast with levy process which is a process of infant variation and moreover it cannot be approximated by a neural network in a straightforward way, it's intractable. As you can see its characteristic exponent depends on the marginal probability density of the whole process.
In our paper we propose to use the following family of diverse SDIs, so the parameter SD you can see actually here. First we prove that these SDIs have the same marginal densities as the solution of the forward SD, which means that sampling using these SDIs.
is valid from a theoretical point of view. Also, these SDs do not contain intractable terms, which means that if a neural network is trained to optimality, then we can actually sample from these SDs exactly. Also, we have a tunable parameter eta, which allows to control the amount of noise added as inference.
For example, when this parameter is identically zero, it means that the reverse process is
actually does not contain jumps and the reverse diffusion has continuous trajectories as you can see on the right plot here. The main drawback is that for optimal performance our parameter eta has to be tuned and it actually can take a lot of time and just like for arbitrary value of this parameter the performance may be quite bad.
We've found experiments on common CFR 10 dataset in unconditional image generation task. The results you can see here in this table for carefully tuned parameter ETA.
In many cases the performance in terms of shape and shape distance can be significantly better than when we use standard methods of sampling from levy total diffusion models. Also performed experiments in imbalance setting, image generation task and also in text to speech task. For more details you can...
This is our paper page on openreview, so thank you very much for watching this.
