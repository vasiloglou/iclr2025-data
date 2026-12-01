# Poster 28673

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/28673

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Mastel to encoding has proven to be a powerful self-supervised learning paradigm for generating and learning representation in both language and vision. This technique can also be extended to reinforce learning field, enabling versatile inference capabilities based on a unified bidirectional trajectory model. BTM serves not only as a policy model but also as a word model.
Having capabilities like forward dynamics inference and reward prediction, to investigate whether our model from the same BTM can improve itself decision making, we propose M3PC, a test-time model predictive control framework that leverage a pre-trained mass trajectory model.
Our pre -trained model processes flattened trajectory with masks, adding embeddings to encode positional and modality information, and were trained to reconstruct the unmasked trajectory with the transformer-based encoder -decoder architecture. Then we propose a test-time model predict-controll framework to enhance decision-making capabilities.
To allow BTM to generate a series of action candidates, we refractor the pre-training loss to reconstruct the action with uncertainty. With appropriate masking, we do forward prediction with BTM given each action sequence candidate. Then, we use a TD lambda style utility function at the evaluation metric and execute the first action from the sequence d data table.
In offline RL, our methods serves as an inference -phase refining approach, improving total performance by 15 .3%. Within the same model, with additional online samples given for planning-based exploration, our approach achieved 31% higher final performance and 123%.
A more substantial improvement compared to similar sequence modeling framework, Online Decision Transformer. Moreover, because BTM can naturally infer from both past and future, we propose backward and pre-PC for goal-reaching tasks. Given a goal state, we first predict the optimal intermediate waypoint state.
On which we implement inverse dynamics for actions. We highlight the effectiveness of backward M3PC in the following video. Backward M3PC can drive the Walker 2D agent to do splits, Paptita agent to flip, and Harper agent to wiggle.
Even at specific frequency. Backward M3PC can also drive manipulator to reproduce behavior seen in the pre-trained data side, such as can throwing away, can pick up place into the red box. M3PC can also generate unseen behavior, such as can pick up place into the left box.
A court MP3C is also tasked on the hardware.
