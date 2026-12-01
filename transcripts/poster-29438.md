# Poster 29438

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/29438

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone, I'd like to introduce our paper towards a theoretical understanding of synthetic data in large language model post -training, a reverse bottleneck perspective. As we all know, the training of marginally models can be divided into the pre -training stage and the post-training stage.
Well in the post training stage we note that the training data is very limited in real world and thus the synthetic data can be very important supplement. However, synthetic data lacks theoretical understanding. Though it is widely utilized, here is a gap between the theoretical analysis and the empirical utilization.
In this paper, we will formalize synthetic generation and we will explain the effectiveness of synthetic data in the post-training stage. A common procedure of synthetic data generation is as follows. For example, in co-generation task, we first obtain some human written code and obtain similar code data by ACL with a large model.
So we can formulate the synthetic data generation as follows. First, we transfer an anchor data, just like the real-world data, into a generative model M, and thus we get the synthetic data as generated. The generation process can be regarded as a distribution shift.
Just as we show in the PowerPoint, we initially have a distribution d M, which is the distribution of generative model. And during the generation process, we comprise this distribution to the task d and get the final distribution d generation. Also we
Can from the perspective of information flow, we can conclude that synthetic data generation adds a reverse bottleneck.
For example, for a classic ML problem, we have an encoder and a decoder to encode the input X into a latent space and get Z, while a decoder decode the Z to the neighbor Y. And in the information flow perspective, this is famous.
Information bottleneck effect, while in the synthetic data generation task, it is more like a reverse bottleneck. This is due to the introduce of the generative model M, which will introduce some actual information into the generation task.
And we can divide the synthetic factor of M into a factor related to prompt P and a factor related to model M. And we can define the information gain in this prototype which introduced by the generated model M as follows.
Basically, we have two main results. The first one is about the generalization error. We derive a generalization error upper bound as follows, which can be divided into two parts, about the distribution divergence and the generalization error with relation to synthetic data. This upper bound is controlled by...
The information gain which when more information gain is introduced, our positive tree model pi will obtain better generalization capability. Another result of our paper is about the generalization gain. We define it as DGMI as follows.
And we also derive an upper bound of g_m_i, and we can see from theorem four point ten that the benefits of the synthetic data are presented in two aspects, the diversity and the faithfulness. And above are the main results in our paper. Thank you.
