# Poster 30070

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/30070

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone, thank you for being here today. I'm excited to share with you our work on making graphs neural networks more interpretable. The title of our work is From Geneins to Trees, Multigranular Interpretability for Graph -Neural Networks. Interpretable Graph-Neural Networks aim to reveal the underlying reasoning behind model predictions.
Attributing the decisions to specific subgraphs that are informative. However, existing subgraph-based interpretable methods suffer from an overemphasis on local structure, potentially overlooking long-range dependencies within the entire graphs.
Although recent efforts that rely on graph cosine have proven beneficial for global interpretability, they inevitably reduce the graphs to a fixed granularity, such a flexible way can only capture graph connectivity at a specific level, whereas real-world graph tasks often exhibit relationships at varying granularity.
For example, relevant interactions in proteins span from functional groups to amino acids and up to protein domains. In this paper, we introduce a novel tree-like interpretive framework, TIF, for graph classification, where planar chains are transformed into hierarchical trees with each level featuring close graph of different granularity as tree nodes.
Specifically, TRIFS iteratively adopts a graph clustering module to compress original graphs, in other words, root nodes of trees, into increasingly coarser ones, in other words, child nodes of trees, while preserving diversity among the tree nodes within different branches through a dedicated graph perturbation module.
Finally, we proposed an adaptive routing module to identify the most informative route lead paths, providing not only the final prediction but also the multi-granular interpretability for the decision-making process. Extensive experiments on the graph classification benchmarks with synthetic and real-world datasets demonstrated the superiority of T interpretability.
We are also delivering a competitive prediction performance akin to the state-of-the-art counterparts. That's a brief overview of our work. We would be honored if you could take a closer look at our paper. Thank you for your attention and have a wonderful day!
