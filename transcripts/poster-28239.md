# Poster 28239

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/28239

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone. I'm Tianyuan Chen from Beihang University. Today I'll present our work, ACTIVE: Offline Reinforcement Learning via Adaptive Imitation and Ensemble via Ensemble. First of all, we focus on the offline RL setting and the goal of this work is to alleviate the over-regularization of Ensemble Learning. Now the over-regularization problem is twofold.
First of all, in value learning we have a gap between theory and practice. In theory any high tau better approximate in sample maximum, but it faces overestimation or divergence in practice. And for policy infraction advantage weighted regression tends to monotonically increase theta set likelihood, which could be suboptimal. So for the first problem we propose to use the
In sample, we ensemble trick, which is the IBE trick, and it suppresses error accumulation in bootstrapping. Consequently, it enables us to use a larger expectile tau or lower recognition factor alpha. For advantage estimation, we use the C quantile of the ensemble, which gives us another lever to control advantage sparsity.
And we will show that it could be, it could significantly facilitate learning in some cases. And since this is an ensemble-based method, we show that it captures in sample epistemic uncertainty. Our previous work, most previous ensemble-based methods focus on all the actions. But here we show that uncertainty estimation helps even when there are no all the actions.
Theoretically, we show that in the NTK regime, ensemble-based bootstrapping suppresses initial errors in value estimation. Next, we have the adaptive cloning temperature trick, which automatically tunes the behavioral cloning temperature with dual gradient descent.
And most importantly, the ACT trick avoids monotonic increase in data set length with vanishing derivative regression. And therefore, it allows the algorithm to become more discriminative on suboptimal data sets. Putting it all together, we have the complete algorithm.
And here are the experimental results where active outperforms baseline in sample methods across datasets. And it is particularly effective on mixed or suboptimal datasets like medium, medium replay datasets or kitchen mix. And here we show that web active training on kitchen mix achieves comparable performance to kitchen complete training.
And for the abrasion studies, we show that the impact of the quantile C on policy performance varies across datasets. In Mujoko, we benefit from better filtering for a larger C and for sparser environments like Mates and Kitchen. And we see that the biased sparsity trade-off significantly facilitates learning.
Here are the more ablation studies on three classes of data sets. And in conclusion, active effectively mitigates over-organization in example learning methods and strong empirical performance across various offline RL data sets are shown. For future work, we consider that incorporating our sample learning for better generalization.
Thank you for your attention.
