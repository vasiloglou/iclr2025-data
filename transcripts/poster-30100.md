# Poster 30100

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/30100

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone, I am Qijun. Today I will introduce our project Revisiting Large-Scale Non-Convex Distributed and Robust Optimization. First I will introduce the background of DRO, the Distributed and Robust Optimization problem. The motivation is that there may exist distribution shifts between your training and testing distributions. So in DRO we first construct an uncertainty set of distribution.
solutions. And then we optimize under the worst case distribution in this uncertain set. The mathematical formulation is provided here. The DRO problem find not all applications such as the domain adoption tasks, the imbalanced data set tasks, and the training schedules where adversary attacks exist. It is challenging to solve this DRO problem because it is a minimax optimization problem.
And the Zenos function is optimized under the unknown worst-case distribution. So to solve this problem, people study a penalized formulation which removes the hard constraint on the worst-case distribution Q. Instead, there is a recognizer which controls the trade-off between the distance between Q and P0.
In this paper, we study the general finite avoidance 0 problem, where a convex function phi is used to construct the answering set. For the general finite avoidance 0 problem, the strong duality exists, which means it is equivalent to studying the following dual formulation problems, where phi star is a conjugated function of phi.
It is easy to solve the steel formation because it is a minimization problem instead of a minimax problem, and the optimization is under the known training distribution P0. There are many existing methods on the general fat divergence problem, and Jing provides one of the weakest set of assumptions.
They assume the standard M -smooth conjugated function, standard L-smooth non-function with bounded variance, and they don't require the function value or non-function L is bounded. They treat the problems as a general net L0-L1 smoothness. It means they combine X and eta together as Z. They show the Lipschitz constant on Z is a linear function of the gradient norm on Z.
So many existing generalizes 0-0-0-1 moves methods can be used for this DRO problem. In this paper,
We provide more precise conditions, the partially generalized smooth and the partially affine-ware smooth conditions, since to our new conditions we provide simple analysis and we show sample SGD with clipping and the spider with clipping converges to the stationary solutions. We provide the convergence rate and the convergence rate for spider is the first and the best.
solution in their own studies, and compared with trans paper or spider analysis is simpler, and compared with the other one, we provide stronger convergence, which is in expectation instead of with high probability.
Our motivation is that we find for our DRO problems, the function is standard R -smooth on eta, which means the gradient norm of eta is easy to bound. So based on our partially general non -smooth, the Lipschitz constant on X can be bounded. So we provide algorithms to optimize X and eta separately. And this is for the deterministic setting.
And this is for the SGD settings with clipping and we further propose an algorithm with spider.
So, for all our three algorithms, we provide three heuristic guarantees to show our methods can convergence to an epsilon stationary point and we provide the corresponding convergence rate. And here is the numerical results for the knife expectation data set. We run a regression test on the non-convex nose functions.
Yes, and just all for our presentation. Please let me know if you have any questions.
