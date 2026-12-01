# Poster 28700

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/28700

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone, my name is Hao. I'm presenting our work Stochastic Variance Reduced Gaussian Variational Inference on the Blu-Ress Version Manifold. This is a joint work with Han Lin, Bernardo Marcello and Arthur from the University of Helsinki and the Finnish Centre for AI.
We study an optimization problem where the objective function is the KL divergence between a Gaussian distribution mu and a target distribution pi where pi is known up to a normalizing constant. This is a constrained optimization problem over the Bourrest version space which is a Riemannian manifold with the Western geometry.
The objective function can be rewritten as the sum of a potential function and the negative entropy. To minimize this function, we can use either FW Euler or FW Backward Euler schemes.
Forward Euler for Constant Cap, Remaining and Gradient Descent, while Forward-Backward Euler handles the smooth potential in the forward step and the convex but not smooth negative entropy in the backward step. Forward-Backward Euler is more stable than the Forward Euler due to the smoothness of the negative entropy. For Gaussian distributions, the backward step has a closed-form solution.
But the forward step often requires approximating a posterior function gradients of the potential energy. Pierre et al. in 2023 proposed stochastic Gaussian VI using Monte Carlo estimates with a single sample. However, these estimates are typically noisy, so in this work we explore variance reduction based on the principle of control variates.
By constructing a highly correlated random vector y with an efficiently computable expectation, we adjust the estimated x to obtain a new estimator z with reduced variance. While this technique improves gradient estimation, it has no effect on the Hessian expectation, so we retain the Monte Carlo estimator for that term.
And our method differs from stochastic Gaussian VI only in the variance-reduced gradient estimator, which is in step 2 in this algorithm, and the modification incurs a minimal overhead. By using Stein's lemma and the first-order optimality condition, we prove that at the optimal solution I have.
Our estimator has a lower variance than the Monte Carlo estimator for any C in the interval from 0 to 2. Furthermore, if the Laplacian of P is 0, this variance reduction effect propagates locally. In other words, there's a region around Z so that we get variance reduction.
For strongly lock and case targets, variant reduction is thanks to Gaussian distributions satisfying a trace condition. Moreover, for any Gaussian distribution with a suitably chosen C, we can always ensure variance reduction.
Before they showed up, whenever a variance reaction happens along the algorithm's iterations, the effect will propagate through the convergence group in DLO and improve their optimization bounds. Finally, our experiments demonstrate significant improvements over previous Gawsian-VI methods, particularly in high-dimensional settings.
