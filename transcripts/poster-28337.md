# Poster 28337

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/28337

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello, I'm Deng-King from Dolby. Let me tell you in this talk where I will propose a new method for constant reinforcement learning. In many reinforcement learning application, a reward function consists of multiple terms. As the number of
With the word terms increase, the design process of the reward function becomes more complex. To reduce this complexity, we propose the constant multiple objective alignment framework, where each reward term is treated as separate reward and cost function. Here, the cost functions are from the safety -related terms.
In CML, we aim to solve the following problem, maximizing the expected sum of each reward while ensuring that the sum of the cost function remains below predefined threshold. However, since this problem involves maximizing multiple objectives, determining which policy is optimal can be challenging.
To address this, we use the concept of Pareto dominance. Imagine we have two policies, pi_1 and pi_2. If all objective value of pi_1 are smaller than those of pi_2, we say that pi_1 is dominated by pi_2. Then if a police pi is not dominated by any other policy, we call it a Pareto multi-policy.
Also, it is important to note that there can be multiple Pareto -optimal policies. Therefore, the goal of CMRA is to find a set of Pareto-optimal policies. In real-world scenario, we need to find a policy that is not only Pareto-optimal but also satisfies safety constraints such as avoiding collisions or preventing the robot from falling.
The important goal of CMLR is to find the set of right optimal policies within the feature plus space where policies satisfy safety constraints. So far we have explained what is the CMLR. Now we will propose an effective method to solve the CMLR problem.
Our key insight is based on the observation that the following two problems have the same solution. The first one is to maximize the objective function within a trust region. The second one is to minimize the L2 norm while satisfying the constant that is derived from the original objective function.
From this observation, we try to expand this idea of transforming the objective function to constraints to the original semi-plane. To this end, we first linearize the objective and constraint function within the trust region. Next, we apply the idea of transforming the objectives into constraints.
Finally, we update police by solving the risk-certainty quadratic programming problem. Furthermore, we have proven that by updating the police using the proposed method, we can achieve a perfect optimal police that satisfies all our constraints.
To show the effectiveness of the proposed method, we present the simulation results. There are two objectives, following a given velocity command and minimizing energy consumption. This is the trend behavior given a frequency 1 comma 0.
And when the preference is set to 0.1, the robot focuses on minimizing the energy consumption, as you can see. Finally, with a preference of 0.5, 0.5, the robot shows well-balanced behavior between the two objectives. Thank you for listening.
