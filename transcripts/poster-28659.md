# Poster 28659

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/28659

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hi everyone, today I'd like to present the post paper in ACL 2025 Scaling Diffusion Language Model via Adaptation from Autoregressive Model. My name is Shan Shan Gong and I'm from the University of Hong Kong.
The first question we want to answer is that why we need larger diffusion language model? Nowadays larger LLMs have shown emerging ability many tasks such as reasoning, chain of thought and context learning, and previously the SOTA diffusion model like the SDD played are no larger than the 1 billion parameters. And meanwhile,
According to some previous relative works, diffusion models have shown promising capabilities over autoregressive LLMs such as GPT -2 like they can do token correction, flexible decoding and global planning.
And the second question is that how to get a larger diffusion language model because pre-trained language model at a large scale is extremely resource intensive, especially for the diffusion model. And we can also get some pre-trained LLMs as an invaluable resources. So that's why we consider to do adaptation. However, building diffusion models through adaptation
Creation from autoregressive model is a non-trivial thing. Here we want to build some connections between AR and diffusion.
AR always predict the next token with causal mask while diffusion model predict the mask token at the same position without causal mask. So we want to build the gap between AR and diffusion and we propose our adaptation methods. The first is attention mask annealing operation. We want to remove the causal mask gradually and the second is a shift operation.
We want to maintain the shift operation in the original LLM pre-training and to make the adaptation procedure more smooth. And also we remove the time embedding architecture because we find that in this great diffusion model time can be learned implicitly so we can remove this architecture.
Here is our adaptation algorithm and the key parts already highlighted.
According to the experiment, we have two main settings. The first is based on the GPT-2 and another is based on the LAMA-2. And we train several tokens and get our diffusion model in the end. We conduct evaluation not only on the unconditional generation quality but also on the general benchmarks in LLM so that we
we can conduct the field compressions between different models. According to the experiment results, as we can see in the table, DiffugeBT are much better than the SEED and GPT-2 with the same scale on most of the tasks, and also even if DiffugeBT not surpasses
Llama 2 in the real tasks, Diffuallama still achieves the best performance among all the diffusion models, and also Diffuallama achieves better results on the mass and infinitas.
We also conduct field short in context nearing and soft context sensing and we show that these techniques can enhance performance and we also compare the decoding speed and find that Diffie-Lama can decoding faster than the Lama 2 with special attention 2.
We also have an observation study to show that our shift and annealing operations are effective. Also, for the unconditional generation quality, we compare the deformability with previous models and show that our model can achieve lower generative perplexity with fewer decoding steps.
To sum up, this work successfully adapts autoregressive model to the discrete diffusion model, and we have shown to the community that DiffuLama can benefit from the scaling and achieve some promising results in some specific tasks.
That's how I thank you.
