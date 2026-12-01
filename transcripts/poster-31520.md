# Poster 31520

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/31520

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello, my name is Devin Graham, and I'm going to talk to you about utilitarian algorithm configuration for infinite parameter spaces, and this is work done with my supervisor, Kevin Leighton-Brown. So in this work, we introduce COOP, continuous optimistic utilitarian procrastination. COOP is a bandit-based procedure for doing automated algorithm configuration.
Algorithm configuration is the problem of finding a set of parameters for a given algorithm that optimizes its performance on a given task. So in previous work, we described a configuration procedure that is based on the successive elimination algorithm from the bandits literature.
And this procedure is able to search a fixed and finite set of parameter configurations to find one that is approximately optimal. Koop, on the other hand, is based on the UCB bandit procedure, and it is able to search a continuous, infinitely large parameter space to find a parameter configuration that is approximately optimal.
So the ECB procedure is fairly straightforward. It runs in a loop and in each iteration what it does is it selects the configuration that has the largest upper confidence bound. It runs this configuration on the next input instance and then it eliminates any configurations that it can prove are suboptimal.
So the trick to applying this to algorithm configuration is that algorithm runs take time to complete. So when we run the configuration on an instance, we have to wait for it to finish. So to deal with this, we introduce a cap time parameter kappa. And when we do a run, we only run it for up to kappa seconds. And if it hasn't completed, then we terminate that run.
and as necessary we double this cap time and rerun instances that have been terminated. So this turns the UCB procedure into something that can be used for algorithm configuration.
Okay, and then the final piece is that every so often we add new configurations to the pool being considered and in this way we're able to search an infinitely large space. And if we're careful about maintaining the bounds properly, we're able to keep the theoretical guarantees that we make.
Okay, so that's Koop, whereas our previous work added this cap-time exploration procedure to the successive elimination algorithm, Koop adds this cap-time exploration to the UCB algorithm and also grows the configurations that being considered, which makes it applicable to continuous infinitely large parameter spaces.
But Coupe is also a strict improvement for finite configuration spaces. As you can see here in these plots, Coupe shown in green spends significantly less time running all but the very best configurations, which are the ones shown on the right of the image. And in fact, we can prove that it will always do this regardless of the input data. So that's Coupe. Please see the paper for more details. Thank you.
