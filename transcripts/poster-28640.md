# Poster 28640

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/28640

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello, I'm Hiroshi Takahashi from NTT. Today, I'll present our work on preventing sensitive data generation using positive unlabelled diffusion models. To put it simply, this work aims to prevent diffusion models from generating sensitive data using positive unlabelled learning. Suppose we want to generate an image of a generic middle-aged man, not Brad Pitt.
The training data consists of unlabeled data which may include bad bit and a small set of labeled sensitive data composed only of bad bit. Existing methods often generate bad bit whereas our approach effectively prevents its appearance. First, we review diffusion models which consist of two processes, diffusion and denoising.
Diffusion process gradually adds noise to data until it becomes Gaussian noise. Denoising process then removes the noise using the estimator thereby generating data from noise. The noise estimator is trained to minimize the square error between the predicted noise and the true noise.
However, if the training dataset contains sensitive data, diffusion models may reproduce them. For example, Lion 5B had over 1000 child abuse images. Since the dataset is large, removing all sensitive data is impractical. On the other hand, preparing a small set of such data is feasible.
Our goal is preventing sensitive data generation using unlabeled training data along with a small amount of labeled sensitive data. Next, we review existing methods which assumes access to labeled normal and sensitive data.
It tries to prevent sensitive data generation by training the estimator to accurately estimate noise for normal data while failing to estimate noise for sensitive data. In other words, it minimizes the loss for labeled normal data and maximizes the loss for labeled sensitive data.
However, since collecting only normal data is difficult, minimizing the loss for normal data is intractable. Unlabeled data is often treated as normal, although it may contain sensitive data.
To solve this, based on positive unlabelled learning, we approximate training on normal data by using unlabelled data and sensitive data. The normal data distribution can be represented using the unlabelled and sensitive data distributions. Therefore, the expected loss over the normal data distribution can be computed using unlabelled and sensitive data distributions.
We evaluated our approach using stable diffusion 1.4. The task is to generate a generic middle-aged man without reproducing blood bits. While existing unsupervised and supervised methods tend to generate blood bits, our method effectively prevents his appearance. Thank you for listening. If you are interested, please feel free to visit us at the poster session. Thank you!
