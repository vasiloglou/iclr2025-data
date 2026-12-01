# Poster 29061

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/29061

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone, I'm Hong Kim from KAIST of Korea. Today I'll be talking about the task in software related learning, focusing on practical scenarios and how we tackle these challenges. Our motivations come from two aspects. First, because our work focused on graph data we must consider its mutable nature. So graph data frequently evolved.
new neuroscience new connections which can easily cause the shift in lab distributions or the structure distributions second while graph data are prone to change in lab distributions some studies have found that client models in federate earnings are particularly prone to overfitting to the current state distributions after local
COVID. This means that if the current distributions has no data for certain classes at all, federated learnings will struggle to predict new nodes belonging to the minority or missing classes.
To address these local buffering problems, we thought of compensating for the absent knowledge by using synthetic data that includes the missing knowledge. However, in federated learning, the absent knowledge is often helped by the other clients. So this leads us to two main challenges when generating synthetic data. The first challenge is determining which data from other clients should be used.
should be aggregated to ensure reliability and the second challenge is is figuring out how to aggregate the data from other clients without promoting compromising the privacy
For the first challenge is in graph data, we focus on finding nodes with reliable knowledge, nodes that have accurate and consistent information that other clients can use to fill their missing nodes. And the key finding is that nodes with both a high degree and a high class from other clients carry the most reliable knowledge.
technology. To show the first challenges we collect knowledge from these head degree and head class nodes across clients and use it to create synthetic data.
For the second challenge is related to privacy. We use the data condensation methods to generate the synthetic data. Our overall structure consists of two steps. First, generating this global synthetic data for each class by data condensation method. And then use the data as additional training data to learn.
the accent knowledge. At the class level, we condense the knowledge from hand degree nodes into the synthetic data and then at the server levels we condense the knowledge from head class nodes. So in this way the final global synthetic data includes both category and head class information from all clients.
So our work is first to tackle the local rotating problems in graphical learning to evaluate how well the models can do this. We came up with four different settings. First, the same graph. This is the traditional approach where we evaluate the models on the same graph and the classes is during training. And the second...
In this case, we keep the same graph but added new nodes.
From the classes, the model has already seen during trainings. And missing class here, we both the graph by adding those that belong to classes the model didn't see in training and new client finally we test the models on the completely new graph structures that includes both the seen class and the missing classes.
You know, SADIS, our model, performs the baseline models, and this is especially true in the missing class settings because local models fail to predict the missing classes due to the lack of data, and other client, other baselines also exhibit local overfitting issues.
By learning the condensed features that are separate from the original node feature distributions, we can tackle the privacy concerns. Since synthetic nodes do not have explicit graph structures, their feature distributions differ from the original nodes, which helps to protect the privacy.
In summary, our work is driven by the changing nature of graph data and the local refining problem in federated learning. So the issue happens because each client is missing some data, so we create synthetic data to help them learn the missing knowledge. We identified two challenges where and how to aggregate the data.
In our experiment, we propose four settings to task of visualizations.
