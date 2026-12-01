# Poster 29593

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/29593

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone, my name is Zhengjun Hao. I'm very happy to introduce our work, called Sparse Graph Editing in Continual Learning of Language Models. First, let me introduce our motivation. We find that fine-tuning on just 10 examples will lead to a sharp drop in performance of ZT alignment. And we have a surprising observation.
That is, the old task performance can be rapidly restored by a bit of additional training on a new skill without suggesting that original knowledge was forgotten truly lost. This challenges the notation that the model has forgotten in the traditional sense. Then we define first forgetting.
A stressful getting shows an apparent performance loss that stems from a declining task alignment rather than actual erasure of underlying knowledge. In other words, the model still knows about tasks but can no longer apply their knowledge effectively. Why is stressful getting matters? It indicates that the performance drops.
does not equal to knowledge loss. This emphasizes cost of new continual learning strategies focusing on preserving task alignment, not just memorizing knowledge. We first reproduce the interesting phenomenon in safety alignment and we consider our strength.
It's the Reynolds that's using the synthetic data. In our setting, we train the model on a synthetic tough zero, then introduce tough one. We observe that in the first 115 steps of tough one training, tough zero accuracy promise. This sort of observation tends to undo the prior tough zero alignment.
especially in the bottom layers causing a quick performance collapse. More importantly, we find that the old knowledge is recoverable. If we intermingle or follow up with a small amount of task failure data or even unrelated data, the model will analyze the task failure and its performance bounce back.
It's because the tensile steel knowledge remains in the model, dominated by the intact. And we introduce a very simple strategy called freeze to preserve alignment. Concretely, we keep the bottom layers frozen when fighting a new task.
In practice, this means not updating the lower network's layers including input embeddings during continuing learning and only training the top layers on new task data, okay? And we also tried many existing continual learning strategies and we find none of them are effective in our...
Synthetic data. Okay, that's all of our presentation. Thank you.
