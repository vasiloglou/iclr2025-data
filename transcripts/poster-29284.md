# Poster 29284

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/29284

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hi, this is Junghuang. I'm going to present the topic about new algorithms for the learning augmented k-means problem. Clustering is one of the most fundamental tasks in the field of machine learning. The goal of clustering is to partition the given data points into different groups such that data points within the same group share high similarity as much as possible.
Here we focus on the K-means clustering problem. In the K-means clustering, we are given a set P of data points in a D-dimensional Euclidean space and a parameter K to denote the number of centers to be opened. The goal is to find a set C of data points in this Euclidean space with size at most K such that the sum of the squared distance from data points to their closest centers are minimized.
In the Darny augmented setting, we are given an additional predictor where the output of the predictor is a partition containing k predicted clusters. For each optimal cluster, it can find its predicted cluster such that there is only alpha fraction of false positives and false negatives, where alpha is a parameter for controlling the error.
And the goal here is to design algorithms that can break the theoretical lower bound of the k-means clustering problem. Here is an example to show the predictors. The left side is the optimal partition. The right side is the predicted clusters, where the error rate is 0.25.
As the scale of the data continues to grow, the study of linear-time algorithms for clustering problems has become increasingly important. The rise of big data not only provides us with informational resources, but also presents more significant computational challenges.
Even algorithms with near-linear time complexity cannot require a huge computation time when processing data sets with sizes over 100 million. To address this challenge, many new techniques with linear running time have been developed, focusing more on the randomization and approximation of algorithms.
Researchers aim to design more efficient clustering algorithms that can significantly improve computational efficiency and response speed when handling large scale data sets. To achieve linear running time, our proposed methods present new techniques like random sampling and interval divisions. The main result is as follows.
Given a set P of data points in a d-dimensional Euclidean space, with constant probability there exists a learning augmented k-means algorithm that outputs a one plus or alpha approximation solution in time O(n times d times log k d), where n is the data size. That's all for my presentation.
