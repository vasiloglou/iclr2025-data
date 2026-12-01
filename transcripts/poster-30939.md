# Poster 30939

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/30939

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello, I am Hyung-Kyu Kang from Seoul National University. I am excited to present our work, Adversarial Post-Optimization for Offering Preference-Based Reinforcement Learning with Professor Minhwan Oh. Designing a reward function is often difficult in reinforcement learning. Preference-Based RL, or PBRL,
One is from human preference instead of rewards. Since collecting preference online is expensive, we focused on the offline setting using pre-collected data. So recent offline PPO methods pre-hand in a single parallel offer theoretical guarantees.
But they rely on explicit costs and sets, which are computationally inefficient with complex topological classes. Therefore, our goal is to design an algorithm that is both statistically and computationally efficient. We consider a next-level MDP where the agent does not observe state rewards.
Is that it receives binary preference labels comparing drift repair pairs. We also assume access to unlabeled drift trees. We note that criticism was also learned using standard MLE under general functional approximation. Prior work shows that optimizing policy under the conservative rewards leads to near-optimal policies.
At this constrained optimization is intractable in general. We instead frame the problem as a two-player game. The policy maximizes its return while the reward model minimizes the policies advantage over the behavior policy. To regularize the reward, we use a trajectory parallel loss rather than a hard constraint.
What challenges here is that optimizing the reward model requires samples from the online policy which we don't have in the offline setting. We address this using a reparameterization of reward in terms of Q function based on the Bellman equation. This allows us to reduce the two -player game in a single offline optimization problem.
Alternating discrete parameterized optimization and policy updates We propose our algorithm, APPO, which can be implemented efficiently using deep learning tools and standard policy optimization. To prove some optimality bound for APPO, we need some standard assumptions. We would then train it on realizability.
Bounding the self-function class and trajectory of constant velocity. The bound implies that we can obtain a near optimal policy with polynomial sample complexity. The bound matches prior works in terms of preference data, but is looser for unlabeled data. This reflects a trade-off.
Training results are highly rebound, but computationally intractable. We evaluate MPP on the meta -word benchmark using offline preference data. The result shows that MPP consistently outperforms word matrices from baselines.
Also, it scales well with the number of feedback, and works well across a lot range of hyperparameters. In summary, APPO is the first open-APPO algorithm that is both statistically and computationally efficient.
It is based on a two-player game formulation and a reparameterization technique that avoids explicit constants. Therefore, it is theoretically grounded while showing strong empirical performance. Thank you for listening.
