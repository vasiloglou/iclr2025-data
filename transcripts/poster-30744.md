# Poster 30744

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/30744

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone, this is Rida Sokr and I will present our spotlight paper, Don't Flatten the Noise. Scaling deep RL network is challenging, as it often hurt performance when we increase the number of parameters in the network. However, recent work has shown that soft MOE can in fact enable scaling and leads to substantial performance improvements across different algorithms.
Despite being very impressive, the underlying reasons behind these gains remain unclear. In this paper, we aim to understand this and analyze the impact of each component that makes up soft AMOE.
Unlike regular MUEs where sparse tokens are routed to experts slots, in soft MUE a weighted combination of all tokens is processed by each slot. Another difference between soft MUE and the baseline network is that in the baseline's output of the encoder is processed by a single dense layer.
However, in soft M&A each expert has a certain number of stocks which is typically less than the total number of tokens and this may offer some sort of specialization to each expert and could be one of the reasons leading to these performance gains.
Then there are some architectural difference between the soft MOE and the baseline in terms of the network pattern depths.
We analyze each of these components, isolating the special ones for soft MOE and trying to match the within-depth of soft MOE and the baseline. And as you can see, none of these variants really train the performance of soft MOE and all of them still outperform.
Performing the baseline by a large margin suggests that none of these components is the main driver of these performance gains. Since there is one remaining difference between the baseline and soft MOE. In the baseline, networks output of the encoder is flattened. On the other hand, in soft MOE, the output is synchronized.
And to analyze the effect of this factor, we use a soft MUA network with a single expert instead of using multiple experts, and this scales the width of this expert to match the width of the baseline network. And as you can see, using a single scaled expert...
We can reach a very close performance to soft MOA with multiple experts suggesting that the usage of combined organization is a key driver of this performance improvement.
And we find that this observation is consistent across different soft MOEs with varying number of experts. And as you can see, soft MOE with a single skilled experts in all cases.
Obtain a very close performance to regular soft MOE while outperforming Zeb design by a large margin.
As it's interesting finding has two main implications. It suggests that the flattening operation that is commonly used in deep RNN networks is suboptimal and replacing it with some sort of tokenization improves the performance of the network across different architectures.
Then the second implication is that it seems that experts in soft MOEs are underutilized and exploring techniques to improve network usage like reset or shrink and perturb could potentially improve the utilization of these experts and lead to further improvements.
Thank you for your attention and for more details, please check out our paper. Thank you.
