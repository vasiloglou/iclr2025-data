# Poster 30535

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/30535

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hi everyone, my name is Jinming Wang. It's my great pleasure to share our paper Feeding Networks with a Cancellation Trick, which is a joint work with Jiaxuan Jin from CMU.
To modern real networks, researchers often consider linear or nonlinear models. And nonlinear models, however, are much harder to analyze. In this work, we address this difficulty by discovering a cancellation trick which can convert a nonlinear model approximately to a linear one. And we showcase this approach with a new network model, Logistic CBM. But we believe this idea can extend more broadly.
Suppose we observe the adjacency matrix A for an undirected network with n nodes and k communities. The matrix A is symmetric and all the arbitrary angular entries in A are independently Bernoulli distributed. And we can represent A in a signal plus noise structure where the signal matrix is the Bernoulli probability matrix.
In logic DC BM, the signal matrix omega is defined entry-wise as a nonlinear function of the parameters including the degree parameter theta i, community labels pi i, and the k by k matrix P which catalyze the baseline connection between communities.
And nonlinear term Nij also depends on these parameters. Through this definition, the logistic BM can be regarded especially in space model via logistic link function and this also reduces to the CBM model if we remove the nonlinear part Nij.
In this model, estimating the parameters theta i and p are very challenging due to the long linear term. To address this, we propose two cancellation tricks. Specifically, for simplicity, we let k equal to 1 and consider a simplified version of omega. We carefully construct two different cycles of omega and find that theta i can be obtained from their ratio.
The main idea is that although there is no closed-form expression for each of the sum, the log-linear term in one big sum cancels with those in the other, and thus the ratio has simple closed -form expression. Similar idea also extends to estimating P which can be demonstrated from the estimation of X0 from the second simplified model omega.
As you can see, F0 can be obtained from another two forms that both cancel out the linear term and the degree parameters theta i.
Building on these ideas, we tackle community detection for logistic CPM. Since Omega is not low rank, we propose a recursive algorithm for the R-score, which consists three steps. In step one, we apply score algorithm by pretending this model is DCPN. And secondly, we feed all the nuisance parameters Theta -I and T by adapting the two cancellation trick.
phase. And thirdly we convert the model to an approximate DCBM by removing a long linear term and we iterate this three steps a few times.
Specifically, in the parameter refinement step, we have used the estimated communities from score. Within each of the estimated community, we fix theta-i and entries in P by mimicking the cancellation tricks and replacing omega with empirical data A.
To reach our goal, we started the Hamming algorithms of small algorithms on the original logistic CPM and the repeated model. The two algorithms show how the nonlinear term affect accuracy and confirm that by parameter fitting and model conversion the accuracy can be significantly improved. Furthermore, by carefully starting the accuracy of parameter fitting,
We derive a concrete error rate of our scheme. Finally, we compare our scheme with our scheme in a specific setting where both error rates can be expressed as a power function of n with exponents depending on network sparsity parameter beta. We observe that when the network is less sparse, beta is smaller, our scheme outperforms our scheme significantly. If a network is very sparse,
Then they have the same performance. Thank you for listening. You are very welcome to see more details in our paper.
