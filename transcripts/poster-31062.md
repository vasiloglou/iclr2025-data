# Poster 31062

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/31062

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hi everyone! Today I'm going to present our work on a fast training in something of ResNet-Boostman machines. ResNet-Boostman machines are a very powerful model but very challenging to train, especially due to the use of Markov chain Monte Carlo processes.
So there are energy -based models used to approximate the empirical distribution of the dataset. The training process involves maximizing the likelihood of the dataset, which requires estimating a partition function, a computationally intractable task. Traditional methods like Monte Carlo estimation are also slow, especially with clustered datasets due to critical slowdown effects during phase transitions.
To address this issue, we will introduce two innovations. The first one is to use a low rank pre-training of the model, effectively encoding the RBM in the first principal components of the dataset. This pre-training phase allows for efficient Monte Carlo sampling and accurate partition function computation.
which gives a good basis for the following training. The second thing and most important thing is to advocate to go from a temperature paradigm to trajectory paradigm when sampling. So in general, sampling algorithm rely on a temperature scale, inverse temperature scale, the beta, to
Let's go from easy to sample distribution to hard and possibly very clustered distribution. This type of annealing still presents lots of problems especially in the case of when sampling a clustered restorable submachine. However, if we take a look at the evolution of the probability distribution during the training of the RBM, we observe that the...
And what at first is just one mode of execution will continuously split into several probabilistic modes covering the whole training data sets. And this trajectory, which I will call a training trajectory, is much easier to use due to the contiguous nature of this transition to sample efficiently the model.
So let's take a look at first the pilot component algorithm. If we take a training air BN where we have saved the models during the training and use them to sample the model, if we monitor the jumps between different clusters, we see that we are at least 10 times faster than state -of-the-art methods today.
Now, if we take a look at another algorithm which is very used in energy basemodeling is an L -invariant sampling which is used to estimate the log partition function of the model.
So if we compare our method where we select model during training trajectory with regard to regular annual importance sampling, we see that we are always as good or better than the model and we outperform as we go further into training, we outperform classical annual importance sampling. Moreover, the
Since we use all models during training to compute this annual importance sampling, it can be performed with no additional cost throughout the training process, enabling an online estimation of the annual of the block partition function.
So in conclusion, we presented padding to sample energy-based models in a classifier. We also propose an online and more accurate estimation of the likelihood than what is currently used today in energy-based models. And finally, training the RBN also helps improving the training quality.
