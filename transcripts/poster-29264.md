# Poster 29264

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/29264

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hi everyone, I'm Ivan Avashin. Today we'll present our paper, Hamiltonian realization of a fuzzy logic. Let's define real-time RL. Here we can see the settings where environment keeps evolving while the agent is still processing its actions. It means the agent can't pause and can't think. This leads to observational delay. The agent's actions are based on a based observation. The longer inference takes, the more old based observations become.
We assume each neuron of a layer takes a fixed amount of time to execute. Here you see a three-layers neural network example where each layer takes time Δt. When network processing the sequence stream, so the total delay is three Δt. This sequential setup leads to problems. A delay of a Δt and a period where the agent can't act. It's an action period counter-gradient performance, especially in fast-changing environments.
To address the recent proposed turnaround, such as pipelineing and computes different layers in parallel, is shown in the middle figure. This reduces the action period.
Second example of the connections shown in the rightmost figure, bypasses the switch as far as not just the oscillators, but for time, reducing the delay. For example, a direct connection from input to output brings delay down to 1 delta. We also know that direct augmenting derivations through the previous section helps to preserve Markovian property.
How experiments can help us sequentially interrupt the wrongs of laws is paramount significance in connection with the improved wireless systems. It was environments of methods shown in the right methods of correspondence consistently of the correspondence.
We believe this work is especially useful in real-time systems like robotics, autonomous devices, where inference latency is an important consideration in computational semantics. It could also complement another computational thanks to its parallel nature. Thank you for your attention.
