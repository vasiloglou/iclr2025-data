# Poster 30255

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/30255

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone. Today I want to present our recent paper in iColor. At the zero was addiction using the upon with stabilized embeddings. Addiction involves training a model and ID samples which is a data set with different categories and in a influence time use its output to differentiate if the ID and OD set.
Here is an example we try to consider a mnemesis ID and patch a mnemesis audio.
The main intuition here is that although the methods works very good in the clean scenario, but their performance would drop dramatically under the adverse data perturbations, which also more formally introduced here with increasing the epsilon and increasing the attack, the model's performance with experience a larger drop performance.
There are many methods derived for improving the robustness of the models. One of the interesting concepts is control theory concepts, which is related to using a stable equilibrium points and trying to handle perturbation by changing the perturb samples and moving them toward their original data points.
This is done by modeling a deep network as a dynamic system model by also adding ordinary differentiating equation layers and also using control theory concepts, which was importantly here is Syrian tree, where by having a strictly diagonal dominance matrix.
With lower than zero values, we would satisfy Ethereum 2 and 1 where they use all the up and besides Ethereum and try to...
consider each training data and each data distribution as a stable equation equilibrium point of a system and by doing that each perturbed samples would be handled by model by putting that by making them close as much as possible to the clean version of the perturbed samples in the embedding space
The main important point for us is that we are trying to develop that for our oil detection tests, which also have been already tagged for the classification test before. To doing so, we are trying to finding better intuition and give more information to the model about the distribution data.
And as a result, we try to find a proxy for all these samples which we do not have access to them through the training data. So for doing that, we train a classifier on in-distribution samples and by extracting their embeddings and fit a Gaussian on them, we can sample from the boundary and out of the distribution to have some samples.
provide information about the boundary of the ID data and visualized here it could be considered as a good privacy for providing information about the out of distribution
And also, as we are trying to use a stability theorem and concepts here, and at the same time we are trying to train a classifier, we develop this loss function which the first one is cross entropy and second one is trying to making each training data as an equilibrium point of the system, which is a deep network and we try to model it as a system, dynamic system, and two other terms.
are related to theorem 3 which try to make the math risk as a diagonal as a dominant diagonal in math risk which with the minus values and this is provide intuition about the overall overview of the Aries error method and finally we are trying to use the orthogonal binary layer to more increase to increase the distance between the ODN IAD distribution
And as you see, our performance or voice performance is really larger than previous ones. This is we can see quantum versus C400 is the first work that works better than random prediction. Thank you for joining me for this presentation. Have a nice day.
