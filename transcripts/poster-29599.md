# Poster 29599

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/29599

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hi, my name is Ma Kaijing, and I'm a senior student majoring in computer science and technology at Tongji University. In this work, we introduce knowledge of sociorithmic benchmark to evaluate models in changing reasoning and planning abilities. First, we provide a brief introduction to the background and the motivation. Reasoning is a fundamental aspect of human intelligence.
We humans learn new tasks or solve new problems we are never truly starting from scratch, instead we are nearly starting from scratch, leveraging existing knowledge and methods to quickly adapt to new situations. However, existing benchmarks fail to separate memorization from true reasoning ability.
Next, let's review some prior works, reasoning ability realized on two key aspects, possessing broad knowledge and effectively integrating new information. There are already many knowledge -dependent evaluations, but few assess how well models incorporate new information. Additionally, evaluations are shifting from general instruction.
should follow in to rule following. During this chance, we introduced the concept of knowledge orthogonality. To explain more clearly, we provide a formal definition. Knowledge orthogonality must satisfy three characteristics, knowledge role decoupling, knowledge assistiveness, and rule centrality.
Based on this concept, we introduce KOR Bench. It consists of five main task categories.
These five categories are operation, logic, cipher, puzzle and counterfactual. Data construction follows three main phases. The entire data creation process is primarily carried out through manual annotation with large language models utilized only for quality validation and difficulty filtering.
Here are some statistics. Each category has 25 rules and each rule has 10 problem instances. We test different top large language models on KORBENCH. We focus on two types of models, chat models and base models. So when we compare the performance of different chat models or when preview with the overall score of 72%
52.88 % and over mini scoring 70.16 % really stand out. As for base models, MetaLama 3.1405 million gets the highest accuracy scoring 39.68%.
We perform detailed analysis. We use step-wise prompting to analyze the bottlenecks in the model's reasoning process, particularly in spatial operations like rotation, conditional filling and conditional reading. Self-correction experiment shows the most improvement in the first two rounds.
We also conduct the complex task processing experiment to evaluate model's ability to handle multi-problems, manage long reasoning chains and test its reasoning robustness. We set up three different settings. Next, we evaluate how providing a cheat as additional input affects the model's performance on puzzle tasks.
We introduce a needle field to help highlight key parts of the input that the model should focus on. We use the retrieval head ranking the top 50 retrieval heads and accumulate the attention within the row's range to better guide the model's focus.
We evaluate the robustness of this benchmark by examining the impact of dataset size. We use three key metrics and two sampling strategies. We further calculate the correlations between QR bench and several other benchmarks. The most similar is MMLU Pro, which aligns with QR bench's focus on reasoning.
Finally, we conduct an interesting experiment to test whether the model could independently infer reasoning rules with only questions. In the zero-shot setting, the model struggle relying only on prior knowledge, which isn't sufficient to answer correctly.
In three -shot settings, the model performed better. With three examples, it could infer patterns and solve problems. In conclusion, we propose knowledge -orthogonal reasoning to minimize realized on-domain specific knowledge and evaluate reasoning abilities in out-of-distribution settings. For more information, please take a look at our paper as well as our project page at the bottom.
Thanks for listening.
