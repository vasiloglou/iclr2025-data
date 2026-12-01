# Poster 29228

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/29228

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone, I am Jingyang Zhang from Duke University. I'm very happy to present our work Minkai++: Improved Baseline for Detecting Pretraining Data from Large Language Models. Pretraining data detection has been receiving growing attention recently. Given a data instance and a pretraining LM model, the goal here is to predict whether the data instance has appeared in the training set of the model with a certain scoring mechanism.
This task is essentially an instance of membership inference attack, but it poses unique challenges because it explicitly focuses on the LM pre-training setup. Also, this problem has implications for critical issues such as copyright violation, test data contamination, and privacy auditing.
Most methods are developed based on pure heuristics lacking solid reasoning. The goal here is to develop a method that has theoretical foundation.
Specifically, we revisit the maximum likelihood training of LMs through the lens of implicit score matching objective. Interestingly, we observe that the minimization of the ISM objective actually has a very favorable indication for pre-training data detection, which is that we find training samples tend to form local maximum along each input dimension in the likelihoods.
We can also empirically verify this insight by examining a pre-trained diffusion model where we already do notice that each training input forms a local maximum. So essentially with this insight we can effectively transform the training data detection problem into the identification of local maximum.
Our previous discussion is in the context of continuous distributions. However, LMs actually model a discrete distribution over the discrete tokens. So to translate our insight to a practical method that can be applied for LMs, analogous to detecting local maximum, we propose to identify whether each token of input sequence is a local maximum.
sequence has larger probability than other candidates across the vocabulary for LMs and if this is indeed the case then it is very likely that the current input is actually a training input so this whole detection process is well capsulated in the formulation of MiK plus plus as shown here and more importantly this formulation introduces no
No computational overhead and requires no extra model for detection.
So we evaluate our Minkowski plus plus method on two established benchmarks, WikiMIA and MIMIR. In both cases, it consistently exhibits improved detection rates over existing reference free methods. And also compared with reference based methods, Minkowski plus plus is comparable and even superior in some cases.
So to conclude, in this work we provide a theoretical insight that translates the training data detection problem into the identification of local maximum.
We propose MinkA++ in our end-to-end well-performing method for LAM pre-training data detection. We demonstrate improved detection rates on to establish benchmarks setting a new baseline for the field. For more details and a code, don't hesitate to check out our paper and project web page with this link or the QR code. Thank you very much for listening.
