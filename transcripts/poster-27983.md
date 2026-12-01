# Poster 27983

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/27983

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

I'm going to present novel QA, a benchmark for question answering on documents that exist 200,000 tokens. The motivation is simple. Large language models are weak when it comes to long context retrieval and reasoning. Existing benchmarks like Little in the Haystack test retrieval in irrelevant context and don't really reflect real world reasoning.
English novels, on the other hand, are long, dense, and have rich interwoven relationships, is perfect for testing long context understanding. Inspired by it, we built a dataset containing English novels, novel QA. It covers 89 books, both public domain and copyright protected.
With over 2,300 TV pairs and 3 ,500 supporting address space, the average document length is over 200,000 tokens. This is huge compared to typical QA datasets. The questions fall into three types.
Detail-based, which adds about information very deep in the book and not mentioned elsewhere. Multi-hop, which requires conducting evidence across chapters. And single-hop.
which are casual and can be answered in one place. To enlarge the differences among models because they are simple to large models but not smaller models. Some sample questions include how many candles did Madame McQuarrel when the bishop had his last dinner with Jean Balajan?
How many times do two characters meet in a specific location and whether two names are actually referring to the same person? These are not trivial. They demand real comprehension across a massive text. In terms of results, current models perform poorly.
Especially for the open source models, a closed vocab is also performed to prove that the models have a limited interior knowledge about the vocab contents. So there's a clear gap between the model capability and the benchmark difficulty. We also observe the drop for questions.
whose evidence appeared after the 100,000 tokens for fall of our main models GPT-4, Cloud 2 .1 and Azure LM 7 billion and 20 billion we also expect that it just can be generalized to other models the resources are all public the data set is on hugging face
There is an evaluation platform called CodeBench and a leaderboard on GitHub. Bottom line, if you're working on long context language models, this benchmark is a must try. It pushes the limits of what models can handle and there's plenty of room to improve.
Please, pass on it if you're building your own benchmark, borrow from it. That's it. Thank you for your attention and questions are welcome through email.
