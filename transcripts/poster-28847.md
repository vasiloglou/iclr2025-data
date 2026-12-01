# Poster 28847

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/28847

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hi everybody, my name is Jordi Nozikiti and I'm really glad to be here presenting you our latest work called Gramean Multimodal Representation Learning and Alignment. It is a novel approach that redefines how we can align multiple data modalities all together.
Okay, now, in this world, AI isn't just about understanding text images, audio, or whatever type of modality in isolation. It's much more about integrating them and a lot the full potential of any assistant. This is the core, the essence of multimodal learning.
Now, the standard approach to train and align encoder Right one for each modality relies on a network-based strategy. In essence, we choose one modality as anchor and align or de-order to it in a pairwise fashion. Although this method achieve good performance in individual-based alignments,
It's also struggles to achieve a truly unified alignment across all the modalities, leading to weak overall performance. Our intuition is to exploit a much more geometrically grounded solution based on the volume of the k-dimensional parallelotopes spanned by the embedding vectors of the modalities as edges.
The co -idea is that the lower the volume, the best the modalities are aligned and on the contrary, the worth the highest the volume, the worth the alignment among all the modalities altogether. Cool, this could be a cool idea, but how we can first compute this volume and then how we can plug this formulation into our...
standard and modern computational learning theory. It turns out that the computation of the volume is very easy and straightforward thanks to the determinant of the gram matrix that is directly linked to the volume.
Much more important this formulation is differentiable. This means that we can plug it directly into whatever type of contrastive learning function. We decided to use this sort of symmetric InfoGAN -C loss, also well known as keep style loss. We replace the cosine similarity between two modalities with
with our volume coefficient and we adjust the sign to be coherent with the formulation the lower the less alignment and the higher the more alignment we were training encoder encoders one for each modality and we um
The performance of our framework in retrieval tasks that are retrieval tasks that is a classic task to verify the alignment of the latent space and we basically we reach state-of-the-art performance on all the data sets taken into consideration.
But what is much more important to us is the fact that as far as we inject information into our system, it means as far as we have modalities to receive them, the system is able to destroy all the dependencies among all these modalities in order to
declare the final decision and so what's the performance of our system increases. All in all, again, we developed a framework that is able to align multiple modalities using a single joint loss function.
In order to formulate this function, we exploit geometrical theory that give us strong mathematical guarantees and a highly explainable framework. We are able to still have some modalities up to n modalities and basically with our proposed framework we still obtain very good maps respect to all order.
Mental fluids. This is all for our presentation. Thank you for all your attention.
