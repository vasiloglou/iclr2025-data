# Poster 31185

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/31185

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone, my name is Zijixiong. I'm from the audio speech and language processing group in northwest CERN Polytechnic University. Today I will talk about GEN's generative speech enhancement via language model using hierarchical modeling. Speech enhancement aims to improve the intelligibility and the quality of degraded speech or noise speech.
And it can be divided into two parts of our previous approach. The first part is directly modeling the mapping between noise speech and clean speech. And the second part is generative model, which modeling the distribution of clean speech data.
However, all of them ignore semantic information, and semantic information refers to meaning covers of words, and the context relationships between linguistic structure and human can leverage semantic information to reconstruct incomplete or masked speech signals in noise environments.
So to leverage semantic information in speech enhancement, we choose language model as an efficient semantic information learner and propose a hierarchical modeling framework called GENS, as you can see in the figure.
The Jensen's content is two modules. The first one is semantic to noise to semantic module, which extracts noise semantic tokens from noise speech and converts noise semantic tokens to clean speech and clean semantic tokens. And the second module is semantic to speech module, which first extracts noise acoustic tokens.
and a contact noise semantic token, clean semantic token, and noise acoustic token to generate clean acoustic tokens. Finally, a codec decoder reconstructs clean speech signal from the generated speech tokens.
To reduce the complexity of language model prediction, we also propose a codec module called Sim2Gadget. SimCodec contains only a single content analyzer to reduce the number of acoustic tokens and it incorporates a reorganization process to support a large scale codebook size.
Therefore, experimental setups. We conducted several baseline systems and employed both subjective and objective evaluation metrics to evaluate our proposed system. The first experiment is DNS challenge datasets, and as you can see in the table, our proposed solutions outperform all baseline systems by a large margin.
And we also use Chim4 as evaluation datasets. It includes real -world noise from four distinctive environments, which is different from the training data domain. And as you can see in the table, our proposed agents also achieves the best performance in both quality and speaker similarity, and the lowest word error rate.
For scientific evaluation, as you can see in the winding plots, our proposed agents achieve significantly higher median values and overall distributions than baseline systems. And we also compare the codec performance as you can see in the table.
The figure. Our proposal seems to could echo outperform with DAC under a similar band-wise and achieves a higher reconstruction higher quality reconstruction using the fair synthesis tokens. Evaluation studies demonstrate the effectiveness of each component in our proposed framework. So to conclude.
In this paper, we propose a language model-based generative speech enhancement approach called JANS, and it consists two key components. The first one is a novel neural speech codec called SIMCODEC and a hierarchical modeling framework.
Experimental results demonstrated that chains outperform this data over the art speech enhancement systems in both subjective and objective evaluations. That's all, thank you.
