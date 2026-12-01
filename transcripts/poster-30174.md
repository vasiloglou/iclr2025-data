# Poster 30174

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/30174

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone, I'm Minghui Ouyang. It's my great honor to introduce our work towards explaining the power of constant-depth graph neural network for structured linear programming. Here is a physical phenomenon saying the shallow GNNs often perform well in predicting optimal solutions to linear programmings.
For example, a research on ICML 2024 says a four-layer gene in can save 50% iterations of PDLP on page rank with 100 ,000 of nodes. Actually this is counterintuitive since LPs are global optimization problem, but gene in, no matter how wide it is.
is local. Each node has to base its output on local information from its d distance neighborhood. In our previous work, we show actually polylog n-depth GNNs can solve non-negative LPs within any accuracy with 1 plus epsilon multiplicative error.
Now we further show that constant depth DNMs can solve sparse binary LPs in average. We focus on sparse binary LP, which means it has only 0-1 binary entries, and the number of non-zero entries is linear with respect to the size of the matrix.
There is a theorem saying that there's a constant round distributed algorithm that could approximate low spars column spars binary LP. So our task is to reduce a random generated spars binary LP into this case.
Let me brief introduce that idea of the theorem you can refer to our previous neural IPS work for detail. The key idea is to view GN as a distributed algorithm. We take a bipartite graph as the computer network. In the graph, we put a processor on each node and a communication channel on each edge.
The computation proceeds in rounds. In each round, each processor first do a local computation, then send a message to each of its neighbors. Finally, each node outputs a value x or y. Then, applying a distributed algorithm help us to get the desired gene in.
For the rest of the proof, we need to reduce a random generated sparse binary gene in into a gene in with bounded degree. We achieve this by deleting all dense rows, all dense columns and all columns which intersect with some dense row. Then we can run the constant round algorithm on the reduced LP.
And we claim the output of the reduced LP is linear to n with high probability. Here is an observation that after padding zeros to the deleted entries, we can convert a feasible solution of the reduced packing LP into a feasible solution of the original packing LP.
For the dual covering LP, we can also achieve this by padding an all one vectors into the deleted entries. Since the number of deleted rows and columns are a small fraction of the original size, we get an additive error of the optimal solution and this can be transformed into a multiplicative error. Thank you for listening.
