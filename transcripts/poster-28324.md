# Poster 28324

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/28324

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello, I'm Jaeho Um, a staff engineer at the AI Center at Samsung Electronics. Today I'm going to introduce our paper titled Spreading Out of Distribution on Graphs. Considerable research has been conducted on detecting new samples in Out-of-Distribution (OOD). However, the majority of current OOD approaches assume IID samples.
To overcome this issue, several graph-based OOD detection methods have emerged to utilize interdependency among samples. However, since there is no graph benchmark dataset designed for node-level OOD detection,
Node-level OD detection methods are commonly evaluated on synthetic graph datasets where OD samples are assigned to randomly selected nodes. Specifically, nodes belonging to randomly selected classes or randomly selected nodes are designated as OOD.
These previous evaluation scenarios fail to reflect interactions with the various nodes associated with all the samples. In this paper, we formulate a new benchmark setup for graph-based OD methods termed spreading OD detection.
First we randomly select nodes to locate all the samples on a graph with in distribution ID nodes as in previous graph-based OD studies. These selected nodes serve as sources for the spread of OD. We model the spreading of OD samples by a graph diffusion process where a new sample in OD spreads from the source nodes to its neighboring nodes.
Specifically, we utilize the epidemic spreading models that treat a spreading process as a Markov chain. Then, the goal of spreading order detection is to discriminate all the nodes well across all time stamps on the Markov chain without prior information about the spreading process. The proposed benchmark setup
enables the evaluation of graph-based OD methods on various graph datasets under realistic settings. We then present a new approach energy distribution-based detector EDBD which includes a novel energy aggregation scheme called EDBA. Unlike GNNSAFE that uniformly aggregates energies of neighboring nodes,
Our EDPD deliberately aggregates energies based on the energy distribution of neighboring nodes, which avoids the undesired mixing of energies between ID and OD nodes. In EDPD, the initial energies serve not only as targets for aggregation, but also as controllers of the aggregation process.
Please refer to our paper for more details. We further establish a new data set called Spreading COVID-19 to demonstrate the applicability of spreading audio detection in real-world scenarios. Now let's talk about the experimental results.
In label leave out the conventional node-level OD detection setting, our EDT-PT outperforms state-of-the-art methods across all datasets and metrics. In spreading OD detection, our EDT-PT also consistently achieves state-of-the-art performance. These tables show the results on the COVID-19 dataset.
EDBT further outperforms compared masses in spreading audio detection on existing benchmark data sets. These are our conclusion. Thank you for watching this video.
