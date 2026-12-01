# Poster 30041

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/30041

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hi, I am Filip and I am going to present a paper called Locally Connected Echo State Networks for Time Series Forecasting. The current state of the art in time series forecasting is mostly focused on deep feedforward gradient strength architectures. We wanted to bring something new. We wanted to design a model significantly different from the industry standard while still having competitive accuracy.
We have chosen the echo state network approach for this purpose and we had to address a few of its limitations. The echo state networks are based on a very simple idea. The idea is that a large randomly generated recurrent network fed by an input sequence generates so many useful nonlinear features that the readout of any derived output becomes a simple linear task.
So at the core of an acoustic network is a large random recurrence network and there is a small readout layer trained by linear regression. Our first improvement was a locally connected reservoir. Instead of using a fully or sparsely connected reservoir, we placed the neurons on a grid.
and limited the length of the connections. This technique reduces time and memory complexity of the echo state network step, so it allows much larger networks. Furthermore, it allows a very efficient GPU implementation because of call of state accesses to memory. Our second improvement is called forced memory.
Traditionally, the echo state network has to store all its context, all the memory in a state, and the state is propagated step by step along with the noise. So for instance it is not that straightforward to decide based on something that happened a hundred steps ago. In the forced memory approach
We, instead of using just the previous state, also use one historical state. The historical state and the previous state are combined in a fine combination to the next state. The distance, the delay of the historical state and the affine combination coefficients are both chosen randomly for each neuron individually and remain fixed.
This aligns with the random nature of echo state networks and it doesn't introduce new hyperparameters to be optimized. And pre-clue, it significantly improves results for benchmarks with long time dependencies. Not only that it improves the accuracy, but it also keeps the network away from the edge of chaos. It makes it more stable.
We have compared our model to multiple state-of-the-art models in time series forecasting and it reached very competitive results on the longest of the data sets. To summarize, we have introduced an original recurrent model based on echo state networks. We had to address two other limitations.
Our local topology allows for much larger networks at the same computational cost without the loss of accuracy. Our forced memory approach facilitates longer time dependencies and makes the network more stable by allowing it to access its own historical states.
Along with a few other minor improvements, we call our model Locally Connected Echo State Network or LCESN and it was able to reach very competitive results on widely used real -world data sets. Please refer to our paper for more details. We have released the code for our model publicly at our GitHub.
Thank you for your attention.
