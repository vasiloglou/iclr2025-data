# Poster 30450

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/30450

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Welcome to our presentation of the paper Efficient Off-Policy Evaluation with Safety Constraint for Reinforcement Learning. I'm the presenter Claire Chen from the University of Virginia. Our contributions are based on a surprising fact that running the policy itself is not the optimal way to evaluate it. We proposed an efficient and safe behavior policy for policy evaluation.
A method saves up to 57 % of evaluation cost. The current gaps of evaluation in reinforcement learning are listed as follows. The online interaction in reinforcement learning can be really slow. Taking the Google Industrial Cooling System as an example, each real-world interaction step takes 5 minutes.
With a total of 5 million steps, which is the common requirements of reinforcement learning, the total execution time would be 3480 days. Even if with a well -established simulator, the total time can still takes up to 116 days. Although existing methods try to solve the data efficiency issue,
They only care about variance reduction while ignoring safety during the online data collection. So what about using offline evaluation methods? Although offline methods does not suffer from data efficiency and safety execution issues, they might be biased because of the TD target and distributional mismatch between target and behavior policies.
As a result, most offline RL practitioners still heavily rely on online policy evaluation methods. In our methods, we use the per-decision importance sampling estimator, which is defined as the sum of the reward weighted by the importance sampling ratio to obtain the efficient and safe behavior policy.
We propose to solve a safety -constrained variance minimization problem, and we prove that this problem is convex and feasible. We enable unbiased policy evaluation, and our proposed behavior policy is proved to reduce variance and ensure safety during online data collection, as proved in theory 3 of our paper.
I propose behavior policy new start has the following desired properties Firstly, it gives lower variance than the own policy Monte Carlo estimator, which is the traditional wisdom Secondly, it gives lower total cost than the safety threshold, ensuring safety throughout the execution Our method leverages offline data efficiently
We learn the proposed behavior policy new start easily using incomplete offline data tuples. Then with this learned behavior policy, we interact with the environment efficiently to collect data. Empirical results show that our method achieves superior performance compared with existing best performing methods, including the own policy multi-color.
Offline data -informed method ODI and ROS. As you can see from the table, our method saves up to 57 % of cost in Mujoco robotic control tasks. As seen in this graph, with the same total cost, our method consistently outperform all the other baselines in terms of the estimation error.
The future works of our method could be to extend the constraint-based minimization technique to temporal difference learning. Thank you for listening.
