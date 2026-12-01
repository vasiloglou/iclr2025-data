# Poster 29533

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/29533

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone, I'm Rui Guang from Sioux Education. I'm excited to present our work HyperPLR, which is hypergraph generation to new projection learning and reconstruction. Hypergraphs are powerful structures for modeling higher order interaction in complex system and generating realistic hypergraph remains a challenging problem.
And this work is done in collaboration with Chengxu Yu. So the holograph can naturally represent group interactions such as case in collaboration network or the structure in biology. However, most existing models focus on simple graphs or a specific structure.
knowledge which limit their ability in capturing the rich patterns in the real-world hypergraphs, and our goal is to build a generalizable and scalable and learning-based framework that can generate hypergraphs in a data-driven manner. So the first step is
In the hypergraph hyper PLI's the projection we map the original hypergraph onto the reality graph and this reality projection capture the frequencies of core occupancy between the nodes in the hypergraph.
And after the projection, as you can see in the picture, the learning stage begins. We will sell a spectral-based graph generator to model the latent structure of the graph.
And we train a GCN to predict the edge weights based on the node embedding learning through the node to graph and these two components work together and self-sample a new adjacency matrix and GCN fields in the corresponding graph and this results a new graph that reflects both structural and statistical patterns of the original hypergraph. And to reconstruct...
A hypergraph from the learned gravity graph. We formulate a new problem called gravity clique edge cover, which we call it WCEC. Unlike a traditional clique cover, WCEC aims to minimize the distance between the learned and reconstructed edge weight. And we solve it using a greedy algorithm called GWC.
And we evaluate the hyper -PLA on five real-world datasets spanning email, social contact, and drug compositions. And to summarize, we propose hyper-PLA, a novel three -stage framework that can project learn and reconstruct hypergraph in frequently and always these parameters is sensitive and performed well across environments.
They have said, and looking ahead, we plan to accelerate clinical immunization using the other knowledge and external framework to some other problem like SED and MIP. And thanks again for your interest in our work. If you have any questions, feel free to reach out to me by email. I'm Wei Huang from the SEO Education Census again.
