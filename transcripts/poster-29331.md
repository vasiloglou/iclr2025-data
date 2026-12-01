# Poster 29331

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/29331

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone, I'm going to introduce you our work titled Breaking Class Fairies, Efficient Data Site Distillation with Inter-Class Feature Compensator. Please scan the QR code on the slides to check out our paper and the codes.
So what is data site distribution? Basically, it's a technique that you compress the large training data sets into small synthetic surrogates, and these small sets can train the models to achieve comparable performance as if they were trained on the full data set. Existing methods typically follow a one-instance-per-class paradigm, where each synthetic sample is tied to a specific...
specific class and optimize solely for its corresponding one-hot label. However, this class-specific synthesis strategy inherently introduces implicit class bias.
As more sensitive instance are assigned to the same class, they tend to capture prominent yet redundant features, rather than diversify them to include rare but informative variations. This phenomenon often referred to as the feature duplication, resulting in inefficient utilization of the distillation budget and limits the diversity of the synthetic representation.
Moreover, the rich class barrier hinders the capture of the interclass feature that naturally bridges semantic gap in the original datasets. As a result, the model struggles to learn the seen and the discriminative decision boundaries, ultimately degrading the generalization performance in complex and ambiguous scenarios.
Recognizing the aforementioned limitations, we introduce a novel paradigm for dataset distillation termed the inter-class feature compensator (ICFC). Unlike the traditional methods that allow so one instance for a one-class paradigm and generates a separate synthetic instance for each class, ICFC pioneers on one instance for all-class paradigm by introducing a
As a universal feature comparator UFC, the UFC designed to reflect the general representativeness across all classes of the original dataset, appreciates the importance of the pre-assigned labels.
This feature enables UFC to compensate for inter-class feature while Invert randomly incorporates a few neutral data instance to enhance the inter -class features. Finally, Invert forms the seen and clear decision boundaries among classes in contrast to the chaotic decision boundaries of the traditional approaches.
So we divided the base data set into subsets and in each combine natural samples with learned UFOs to generate multiple synthetic instances. This structured integration enhances the data diversity and makes better use of the distillation budget.
For the optimization, we follow the Beam loss in SRE2L to regularize the values of the generated datasets to fall within the same normalization distribution of the original dataset.
SRE2L uses MixUp to boost performance but has a high cost. Its dynamic soft label drastically increases storage and training overhead. For instance, on ImageNet-1K, soft label alone requires 25.9 GB compared to just 0.7 GB for images. To address this, we adopt a static MixUp strategy.
Being inferior, similar to natural data sets where labels are interpolated once and reused, this reduces soft label storage by up to ninety nine percentage.
Here are some results. You can see the class-specific approach SRE to L exhibits higher feature duplication as the number of IPC increases. Conversely, our E4 achieves improved feature uniqueness, more closely resembling the natural data set. And regardless of the IPC setting and the labelling strategy, the UFC significantly
enhance the quality of the distilled data sets. These are the results on three benchmarks including CIFAR -100, Tiny ImageNet, and ImageNet-1k. Our method achieves better performance on both accuracy and the compression ratio. Thank you for listening. Scan the QR codes for paper and the codes.
