# Poster 29840

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/29840

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hi, I am Andrea Ruscella from the University of Bologna and I'm presenting our ISLR 2025 paper Sparse Adaptive Federated Training. This work was developed in collaboration with researchers from the University of Bologna, the University of Cambridge and Intel Labs.
A brief introduction, Federated Learning or FL is a powerful paradigm that allows us to collaboratively train model across distributed client without ever sharing raw data. This enhances privacy and reduce the need for centralized storage, but bringing FL into the real world comes with
with two major challenges. First, eye communication cuts between client and server and second, limited computational resources available on edge devices. Sparse training offer a promising solution that is reduce model size and computation.
However, introducing sparsity in NFL isn't straightforward, since it raises new challenges, such as, first of all, it is difficult to achieve consensus on sparse models across clients with heterogeneous data. Second, it's challenging to ensure efficient convergence while maintaining high levels of sparsity. And third, minimizing communication overhead without sacrificing.
So, if you guys think model accuracy requires careful balances and most existing methods only take off some of these issues, often making trade-off between adaptability and consensus. This is where our method...
SparseFed is a novel adaptive sparse training approach designed specifically for cross-device federated learning. It's built on three core components, activation pruning, weight reparameterization and sparse update.
First, about the first key point we implemented activation pruning before the backpropagation. This reduced computational overhead during training, lowering both memory usage and FLOPs while preserving critical information.
Then we utilize a sparsity inducing weight reparameterization technique that improves resilience to pruning and enabling efficient training without excessive hyperparameter tuning. Finally, we prune all the state before transmission from client to server, significantly reducing communication cost in uplink communication.
without degrading the accuracy.
We conducted extensive evaluation across multiple data sets including CIFAR -10, CIFAR-100 and speech command under various data heterogeneity condition. Our results consistently demonstrate that SparseFed outperform all state -of-the-art baseline including zero-fell and flash. Remarkably at 90-95 % of sparsity SparseFed maintained performance comparable to the dense.
the Dense Model and sometime even exceed it. Thanks to the communication efficiency, SparseEvent reduces costs by almost 20 times compared to the Dense Model minimizing both uplink and downlink overhead.
This is also obtained thanks to the fast sparsity convergence, sparsity event, in fact efficiently reached the target sparsity level early in the training and maintaining it stable through the learning process ensuring minimal deviation from it.
To conclude, sparse field represents a significant advantage in federated learning by making sparse training practical for resource constrained environment. Our approach successfully balances the trade-off between computational efficiency and computational requirement.
a communication efficiency and computational requirement and model accuracy, making it particularly suitable for real-world cross-device federated learning application. Thank you for your attention and you can find the link and QR code for the full paper and code repository.
