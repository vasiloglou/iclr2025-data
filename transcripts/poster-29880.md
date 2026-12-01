# Poster 29880

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/29880

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Welcome everyone. Today I am excited to present our work, Zebra Mode, a Criss-Cross-Brain Foundation model for EEG decoding. Here we illustrate the core idea of a brain foundation model using self -supervised learning on large EEG datasets to build a generic
representation. This representation can then be fine-tuned for various downstream tasks such as emotion recognition, motor imagery classification, seizure detection, and sleep staging. EEG foundation models have been trained with traction such as BOLD, LOBRIUM, EEGPT, and NeuroLM.
Most existing EEG models use a patching strategy and absolute position encoding. There are two key challenges in EEG modeling. The first challenge is the unique structure characteristics of EEG signals. The second challenge is channel variation.
To address unique structure characteristics, we propose CRISP cross-stage modeling, which models both spatial and temporal dependencies in parallel. To handle channel variability, we introduce s_p.
Which dynamically learns position relationships among each package. It proposes ZebraMode a novel AG from this model designed for various business applications. ZebraMode leverages a quick-scroll AG modeling and ASP to improve AG decoding performance.
Our method began by patch and masking. HEG patch is then transformed into embedding using a patch encoding network. We apply SPAE to obtain special temporal positional embeddings which are then added to the patch embeddings.
The core of SUPRAMOTE is the crisscross transformer, which explicitly captures the complex spatial and temporal relationships in EEG signals. This architecture often performs traditional sequence modeling approaches. Our crisscross attention...
consistent of two parallel attention models, spatial attention and temporal attention. By perceiving both in parallel, we input EEG representation learning. To pre-train Zebra model, we use a Masked EEG Reconstruction task. Zebra model is pre-trained on a large EEG dataset, the Temple University Hospital EEG Corpus.
After pre-training, zebra mode is fine-tuned on 10 different PCI tasks across 12 public datasets. Our results show that zebra mode achieves state-of-the-art performance across multiple EEG decoding tasks. We compare Crit's growth attention with existing attention. Our approach is a better approach.
Captures both spatial and temporal dependency in parallel make it more effective for EEG modeling. We also compare SCP with other position encoding methods.
SAP automatically learns relationships between patients, leading to superior performance. In summary, we introduced Zebra mode, a novel edge foundation model with criss-cross EEG modeling and SAP. We hope this work advanced EEG foundation models and benefits real-life PCAI applications. Thank you for your time and attention. I am happy to take any question. Feel free to reach out to me.
