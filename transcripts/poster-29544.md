# Poster 29544

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/29544

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello, I'm Daeho Um, a staff engineer at the AI Center at Samsung Electronics. Today I'd like to introduce our work titled Relational Wear Diffusion for Heterogeneous Graph with Partially Observed Features. For graph learning with missing features, diffusion-based feature imputation methods have shown impressive performance, particularly in homogeneous graphs.
These methods work by iteratively propagating known features along edges so that at each step an unknown feature updates its value by aggregating features from its neighbors. However, applying these methods directly to heterogeneous graphs is challenging since heterogeneous graphs have multiple types of nodes and edges.
We identify two key issues here. First, when some nodes have completely undefined features, it hinders the diffusion process. Second, treating all edge types equally during diffusion doesn't make full use of the rich information available in heterogeneous graphs.
To overcome these challenges, we propose a new imputation scheme called HDFT which enables diffusion-based imputation in heterogeneous graphs. The key idea is twofold. First, we assign a virtual feature to nodes with undefined features.
Second, we introduce relation -aware distance encoding which determines the importance of each edge type during diffusion using a novel criterion. This figure illustrates the overall framework of HGF -D. You can refer to our paper for more details. Now let's talk about the experimental results.
In semispobis mode classification, while existing methods show significant performance degradation as the missing rate increases, HashFD successfully mitigates this issue. In ring prediction tasks with missing features, HashFD also achieves strong performance. Furthermore, we test HashFD in the biomedical domain.
and show that it outperforms baseline methods on protein-protein interaction networks for node classification. In conclusion, to the best of our knowledge, this work is the first attempt to utilize diffusion-based feature imputation for heterogeneous graphs and to design relation-aware distance encoding.
We further confirm that our virtual feature scheme effectively transfers the advantages of existing diffusion-based methods to the heterogeneous graph domain. Lastly, our work will significantly contribute to solving missing data problems in various real-world scenarios that contain heterogeneity due to the effectiveness and rapid imputation time of HFG.
Thank you for watching this video
