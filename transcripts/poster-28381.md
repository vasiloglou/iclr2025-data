# Poster 28381

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/28381

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone. Today I will present my work on natural gradient for pits. So physic-informed neural networks aim to solve the following equation where D is a partial differential operator and B a boundary operator. Okay so the traditional approach is we define this empirical loss and we try to minimize it with traditional optimizers.
The problem is that this leads to a lower accuracy. And so one idea that has been proposed is to use natural gradient. Okay, so what is natural gradient? We will take a simpler problem, quadratic regression. And so now we try to minimize this empirical loss and we see that in the limit of infinite number of data this leads to this functional loss.
Okay, so this functional loss can be derived and we get a quite simpler problem, which in fact means we can take the straight line and with an easy solution. Okay, so now when we use a neural network we cannot span the whole functional space. So the best we can do is to project into the tangent space through the manifold defined by the...
Okay. And so this gives this update here. And we proved in our paper that this projection is an integral operator given by this kernel. And when doing the calculations we see that we get the traditional equation of natural gradient. Okay so the shortcoming is unknown is that this algorithm is cubic.
But we will introduce a new natural gradient algorithm that scales linear. Okay, so what is the idea of a is that so they referring to the NTK work by Jack Waitall, we know that the gradient descent can be described by this equation and so the key observation is that this happens in a smaller space.
which is defined by the points what we call the empirical potential space. And so in the same way as before we can define natural gradient updates but projecting on this smaller space. And we show that by doing so we can approximate it.
And gets an algorithm that scales linearly in the number of parameters in the overparameterized settings. And also when we take p points, we recover the traditional natural gradient. Okay, so how can we apply it to pins? The key idea is that quadratic regression and pins is essentially the same problem.
The difference is that we take a bigger model where the operators D and B appears, okay? So what is the intuition? We have our target FG and we project it first on the tangent space defined by the operators and then in this space we project it again on the tangent space defined by the neural network.
Okay, so in practice, this works very well and is in general faster than former natural gradient approaches. And also in the nonlinear case, there is, so the equivalence does not stand anymore and we perform better than...
We now can sign off. Okay.
We also established a connection with the Green's function theory that you can read in the paper. Also we identified from the numerical point of view that the cutoff factor in the SVD, so it's a kind of regularization, is very important for the algorithm to perform well. And we plan...
So the following extensions, so some have already been partially done and we we think or we we believe that taking this geometrical point of view and the localization through an NTK is a very effective way to solve pits. So thank you a lot for your attention and here are some references.
