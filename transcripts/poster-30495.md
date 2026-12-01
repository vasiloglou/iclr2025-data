# Poster 30495

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/30495

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hi, EEG-based neural technology has a growing market size due to its good stability for health care and home use, and its convenience to be cheap and non-invasive. However, it has a limitation of poor generalization due to its distribution shifts.
In terms of generation, the draw is determined or classified from some source subjects or source domains and tests it on a completely new subject or a target domain. As shown in the visualization on the right panel, there are severe distribution shifts across subjects.
When analyzing distribution shifts, we typically consider conditional shifts between the source and target domains which involves the changes of the distribution boundary. However, in real-world scenarios, label shifts also exist, which is the shift in the output distribution.
And generally, both conditional and label shifts coexist in practical applications. In EEG-based tests such as sleep staging, label shifts are particularly common. To address conditional shifts, our previous work introduced a geometric deep learning model denoted as TSMNet.
And obtain state-of-art result. TMSNet has a learnable feature extractor to map observations to the latent space on the HBD manifold, a layer that aligns domain-specific first and second order statistics to the identity matrix.
And a shared crossfire to be learned at the identity matrix, TM-SNA is trained end-to-end by minimizing cross-entropy loss as the standard supervised learning problem. To inference on a new target domain, the feature is shorter and the shared crossfire remains fixed. Only the target domain statistics are estimated and aligned.
This inference fashion, which does not require source data and the label information in the target domain, is known as source-free unsupervised domain adaptation. However, in the presence of label shifts, the alignment between source and target domain collapses.
To address neighbor shifts in target domains, we introduce a framework called SPDM. SPDM shares the same source domain training process as same state, and during target domain inference, it also keeps the feature structure and the shared terms file fixed. And instead of directly estimating target domain statistics, SPDM learns a domain specific bias parameter for alignment.
experiment. I speed up frame this as a optimization problem where a new target domain arrives, it optimizes a bias parameter constraint to the SPD manifold by minimizing the information mismatch loss via batch gradient descent. And on the right panel, estimation validation compares alignment with and without SPDAM.
As shown, SVM achieves better class separation. We consider EEG-based speech staging classification in our experiments. We compare various deep learning models for sleep staging with the common SFUDA method in EEG, Euclidean alignment.
Our approach reaches state -of-art performance with a non-optimized TMC network architecture out-of -box compared to deep learning models specifically proposed for speech staging. And our approach achieves a 5% improvement compared to the standard TMC net.
Additionally, we provided a theoretical analysis showing that all approaches try to address specific conditional and label shift relevant to EEG in your paper. Thanks for watching.
