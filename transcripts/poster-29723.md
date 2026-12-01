# Poster 29723

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/29723

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone. Today we will talk about dropout in GCN. We ask: what does dropout really do in GCN? Dropout is a tool we often use in deep learning. But in GCN we do not fully understand it. Does it help? How? Does it only stop co adaptation like in MLP? We find key insights about dropout in GCN. First, it creates stochastic sub graphs for each feature dimension.
Second, it has degree dependent effects. Third, it helps mitigate over smoothing. Fourth, its generalization bounds depend on graph structure. Last, dropout plus batch norm can achieve SOTA performance on many data sets. First, we see the formula: dropout uses a mask, called m each time the mask is random. The mask turns some node features to zero, but each feature has a different mask.
So, for each feature, the graph becomes a little different; we call this a subgraph. In the figure, the same origin graph becomes many different subgraphs ; each subgraph keeps only the nodes that have this feature. Dropout helps high degree and low degree nodes in different ways: high degree nodes are more stable. The experiments show that high degree nodes often need a larger dropout rate.
We give a theoretical upper bound for g c n with dropout. We can see that dropout gives a better bound. Also, with dropout deep color lines, feature energy becomes higher. Next, we look at the feature norm and the distance between node feature pairs. We found that dropout doesn't really change them much. This shows that dropout works for a different reason it's not about mitigating co adaptation. The key takeaway is dropout can help reduce over smoothing.
And we also give the generalisation bound of g c n with dropout. Dropout makes the graph more random; batchnorm keeps the signal strong. When we use both, we get good balance. We test node level tasks on ten data sets like CORA, PUBMED and OGB datasists.
Our method is g_c_ and plus drop out plus b_in; it shows that it's even better than other g_n_n_ Drop out helps the energy stay high; it mitigates over smoothing. We also test on graph level tasks like m_n_i_s_t_ and peptides. Drop out plus b_in also gets the soda results ; so drop out helps both node and graph tasks. We compare with dropage, dropnode, dropmessage.
But simple drop out still works best; it gives strong and stable results. In conclusion, I want to emphasize the takeaways from our study: drop out in gcns is not simple noise ; it is smart, it looks at graph structure and degree, and it helps stop over smoothing. Second, we can only use drop out plus bn to get the soda results.
Thank you for listening, you can find our code on github. We hope our work helps you.
