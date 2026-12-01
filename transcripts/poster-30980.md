# Poster 30980

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/30980

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone, I am Changyang Deng, and I am very excited to be here to share our work, iFOMA: Integrating Cognitive and Transformer for Mobile Applications. Our goal is to design a lightweight mobile network.
Unlike real ones, that primarily many of those will optimize the default real -time mobile network IP meanwhile, they aim for better scalability that occurs different input image size. To do this, we adopt a multi -scale pyramid architecture.
We are only network layers have not just visual dimensions, but fewer channels. Highly optimized convolution is more appropriate for these early layers. In the later, low resolution steps, we introduce attention to enhance long range modeling capabilities. We stay on the shoulder of ConvNext to run ConvNext efficiently on mobile devices.
We graduate in lighting the network. Here we show a roadmap towards a light-weighted commonist. This improvement results in a 1 .07 times speedup when enjoying a performance gain of 4.5 % based on the light-weighted commonist. We further apply attention in the later stage.
However, standard multi-hand attention is inefficient in mobile devices due to high memory cost from the multi-hand reshape operation. By analyzing cosine similarity between different hands in MHI, we found that single-hand attention achieves comparable performance. To further enhance the flexibility and performance, we propose single-hand modulation attention.
While modulation is to modulate the amplitude using SHL output, this improves the feature's dynamics and the representation power. We compare alpha map with other existing methods on ImageNet in terms of latency and accuracy. All models are benchmarked on an iPhone 13. Our results demonstrate that alpha map is very little optimal.
Due to the quadratica complexity of attention, this HTML become unaffordable for large input set such as 512 in object detection and semantic segmentation. To address this, we incorporate windowed self-attention in some layers. We split the feature map into several groups along channel. Then each channel undergoes independent windowed partitioning.
We then reorganized all the windows and applied a CSHMA. Finally, we reversed the windows into output feature maps. This technique significantly accelerates the information at 512 resolution, achieving a two-point extended time speedup. Beyond scaling to larger input size, we also scale Lightformer to larger model size.
To evaluate its scalability with a 99 medium parameter model, performance and performance comparative against the rate-speed of DC, demonstrating the scalability of various applications. All code and models have been released at our Github repository. Thank you.
