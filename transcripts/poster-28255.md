# Poster 28255

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/28255

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

I'm going to present our paper, Generalization Expensivity and Neuroplasticity of Graph Neural Networks on Attributed Graphs. So our setting is we have neural networks that process graph structured data and output some vector in Rd.
Now our goal is generalization specificity in your style of graphical networks on attributed graphs. Generalization means that we want to show that our neural networks, if they work well on the training data, then they will work well on the test data. Explicitly means that our neural networks can separate points in space and universality means that our neural networks can approximate any function over that space.
Now, if we look at multilinear perceptron, then we have universal approximation theorems, we have generalization theorems, and these are based on the Euclidean norm. So what we need is a meaningful notion of graph signal similarity that describes reality well. Now, previous work...
A hypothesis is a matrices, but no matrices, neither of these matrices can be used to prove both generalization theorem and universal approximation theorem. So what do we need in order to prove generalization bounds and universal approximation? We need a finite covering number, Lipschitz continuity of our functions.
that our functions would be able to separate points in the space, but our functions will be continuous and that our input space will be compact.
Now, in order to have these properties, we use a general method. We have the space of graphs, we have neural networks over that space of graphs. We first embed the space of graph into a different space and prove that it is compact. We define neural networks on the other space and prove that they are Lipschitz continuous and that they can separate points. Now, in order to pull back these results, we define the metric over the space of graphs as a pullback metric.
Now, our goal is to have a commutative diagram, which means that for any MPNN or...
GNN, Graph Neural Networks over the space of graphs. We can find a Graph Neural Network over the other space so that if we take a graph and activate the first Neural Network or we take the same graph, embed it, and then activate the other Neural Network, then we'll get the same representation.
It's a bit more complicated, so we first embed the graph into a graphon and then we embed it to a different object. Now, graphon is just a measurable function from 0,1 squared to 0,1, which is symmetric. You can think about it as a continuous adjacency metric. And the second embedding is to...
I have one WL embedding. So the one WL test is just a test that checks whether two graphs are isomorphic and it involves an embedding into a multiset and then comparison between the multisets. Now these embedding can be seen as both computational tree and distribution over distribution over distribution and so forth. Now this test can be defined for graph ones.
And we can use the embedding of the graph ones you use in this test in order to define our metric. So our metric is defined through optimal transport between the one WL embedding of the one W.
L-tests for graph-on signals, which you can define. And defining this way their metric, we can have all the required properties for generalization bounds and universal approximation. And our results are supported by empirical results that show some correlation between the input and output space when measured with our metric.
In summary, we presented this diagram to prove that it's commutative if we use our metric and then we can have generalization bounds and universal approximation theorems.
