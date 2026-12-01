# Poster 28282

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/28282

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hi, SCR friends. I'm very happy to introduce our paper got accepted by this year's conference, ESE Espresso Sentence Embeddings. I'm the second author, Zhongxi Li.
So the motivation of our work is that we will agree that high quality sentence embedding are very important for NLP tasks, but we also noticed that existing methods like some scalability that compromise the inference efficiency. For example, in the traditional sentence embedding, the embedding has to go through all the transformer blocks so the inference speed is not high.
And the utilization of embedding is also suffer from high computational complexity due to the embedding size. A progress made in 2022 is natural architecture representation learning, or MRL, which enables in scalability as an output layer, which can reduce the complexity of computing industrial tasks.
and motivated by this work and we consider that how about we try to achieve due scalability not only for the embedding size but also for the model depth so we propose this work which has two very important steps and this is to the best of our knowledge the first work to do so
So in our ESE framework, we have two important steps. First one is called learn to express.
So basically we include every layer's sentence embedding and the zero first K dimension sub embedding in the training process, which can improve the embedding quality of shallow layers to allow scalable auto depths. But the problem is we cannot ensure that whether or not the first K dimension sub embedding.
has all the essential information of its original embedding.
Therefore, we propose this learned to compress mechanism. It's just like the extraction process in building an espresso cafe. The idea is the motivation is to reduce the embedding dimensionality while preserving their key features. So we apply PCA to have dimensionality reduced K -dimensional.
representation of the whole embedding vector and then we use this K-dimensional vector to approximate the first K-dimensional sub-embedding of each layer.
And we test our model on STS tasks and our model finds that without introducing additional training data, just for this framework, the model can achieve substantial improvement. And most importantly, we visualize the embedding quality of each layer and the various embedding size.
And we can see that with the help of ESE, the model can achieve reasonably high performance at cellular with relatively small embedding size. And we also test our model for downstream rack task. We evaluated our Hotpot QA and we found that model can achieve substantial performance improvements compared with baseline models.
And most importantly, we would like to discuss the application scenario. We argue that different enterprise applications have different requirements for response speed and accuracy, like chatbot in reasoning applications. They have much higher requirement of the precision than real-time content retrieval, but we can use different layers of put to facilitate our need.
And most importantly, for traditional approach, the company have to maintain multiple scale models. When any crucial information need to be updated, they need to retrieve all the versions. But with the help of ESE, they can maintain and train one model only and dynamically scale to different company needs to retrieve embedding from different layers.
and truncate them into different size of embeddings. So this is the end of our presentation. If you like, please scan the QR code to get more information and feel free to reach the first author, Xiaming, or me by WeChat and see you in Singapore.
