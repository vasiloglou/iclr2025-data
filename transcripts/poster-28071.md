# Poster 28071

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/28071

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone, I'm Yuan Kai Luo. Today we're excited to introduce our new work in ICLR, Node Identifiers Compact Discrete Representation for Efficient Graph Learning.
The big challenge is efficiency in large-scale graph. First, message-passing GNNs need to load the full graph when doing inferences. This is very slow and expensive, especially when the graph has millions of edges. Another problem is that GNNs often produce high-dimensional embeddings. These large embeddings take up a lot of space, and they are also hard to understand.
In message passing, each node updates its representation by collecting information from its neighbor and combining it with its own features. Over multiple layers, this process makes node features more similar to each other.
Due to this smoothing, GN produces different clustering patterns at different layers. Interestingly, we can view these clusters as a form of compressed representations learned by the GN. By using this cluster information, we propose a low-dimensional, discrete, and interpretable
Node representation refer to node ID. Look at the example, node A and node B have the same first index in their node ID, which means they share the same one-hop neighbor. But we can see that in node E and node F, they have different second index in their node ID because their two -hop neighbors are actually different.
The node ID framework have two stage. First, we generate node ID. We use a multiple layer genome to capture the neighborhood structure of each node. At each layer, we apply residual vector quantization RBQ to compress the embedding into node IDs. Second, we apply the node ID to downstream tasks.
Unlike normal VQ, we don't use reconstruction loss here. Instead, we train the codebook only using the VQ loss. This means that we only get clusters but not reconstruct it. Here we show the theoretical analyze. We show that the optimized VQ can ensure node IDs from different classes are distinct.
Then we can train a linear head to do the classification task. Now let's look at the experiment result which show that NodeID is typically comprising 6 to 15 in 4 integers served as effective node representation.
The supervised task, node ID match or even outperforms SOTA GNNs. More importantly, it achieves 10 to 1,000 times faster during inferences. The same results can be observed in unsupervised tasks. Let's analyze the node ID. It was observed that the VQ graph suffered from codebook collapse.
In contrast, NodeID achieves high codebook usage and NodeIDs do a good job for subgroup retrieval. As we talked before, NodeIDs significantly reduce inferences time.
Finally, we look at the interpretability of node ID. We can see that certain code word value are mostly used by one label only. This means that node IDs can clearly distinguish different categories. We show that they are highly interpretable.
In conclusion, I want to emphasize three takeaways from our study on node ID without the reconstruction task. First, no performance drop. Second, they are ideal for large scale. Third, they are meaningful and human understandable node features. Our code is available at this link. Thanks for listening.
