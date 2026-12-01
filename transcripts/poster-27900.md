# Poster 27900

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/27900

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone, I'm the speaker from Utah. Today I want to share our new work titled Towards Empowerment Gains Through Color Structure Learning in Model-Based Reinforcement Learning. This talk will have four parts. The first one is the core idea.
And we aim to solve the problem that current causal reinforcement learning works passively rely on pre-existing or learned causal structures. Look at this example, row one, there have random states represent the least effective trajectory that cannot control nodes and find the target. While row two and three, they find the controllable state demonstrate learned.
control and efficiency, with high empowerment focusing on movable objects.
And our core idea is that we post that empowerment coupled with the causal understanding of the environment can improve the agent's controllability over environments, will enhance the empowerment gain can further facilitate causal reasoning. Therefore, by iteratively improving empowerment gain with causal structure for exploration, refining causal structure with data gathering through the exploration.
The agent should be able to develop a robust codon model for effective policy learning. And the preliminaries that the first one is a Markov decision process. MDP is the basis of a model -based RL. The interaction between the agent and environment is formalized as a MDP process.
And the second one is the structural causal model. Look at the red figure. We define Bayesian distribution over random nodes of structural causal model in MDP. And we model affected MDP with underlying SCM between state actions and rewards as the equation two.
And the empowerment is to confine the influence an agent has over its environment and the extent to which this influence can be perceived by the agent is a real good and learning objective for RL.
Okay, this is our whole framework. It has three steps. Step one is the model learning phase. We learn causal dynamic models with the causal mask and reward model. And step two is that with the learned causal structure, we integrate empowerment, driven inspiration to model optimization. And step three is that the learned causal dynamics and the reward models are used.
use the two -learn policy for the downstream tasks. That's our learning objective like causal dynamics model, causal discovery and reward model. Then we execute exploration-driven inspiration and finally we execute policy learning with curiosity reward or causality.
Okay, that's the experiments we execute experiments in eight environments like chemical, physical and manipulation and visual based tasks like card pull, robot desk and other three locomotion tasks. That's the performance of our work like we can find the real red note and the cube under the interruption of different nodes and we can
and executed the locomotion task with random background video. Thus our co-dynamic model learning performance we can find that our work itself have more performance to learn the real true color graph.
Okay, this paper proposed a method agnostic framework of empowerment through code structure learning and EMBIL to improve controllability and learning efficiency. And we have the limitation is that if they are implicitly enhanced controllability but not those explicitly these apart different behavior dimensions. That's all.
