# Poster 29362

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/29362

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone, I'm Yifan, and today I'll share the paper Discovering In-Free Azure Neuron Paths in Vision Transformers.
So why explain vision transformers? Vision transformers demonstrate remarkable performance on multiple tasks like classification and image synthesis. However, their internal working remain opaque. So the question our paper want to solve is how is the vision transformer model processing the input information by layer and which part of the model is significant to derive the final outcome.
There's a lot of existing explanation paradigm, but they all have some limitations. So let's get some insights from the neuronal science. The human vision system processes information through a cascade from low-level feature to high-level semantics, which give us the motivation of our paper. We are trying to reveal the hidden information pathway in realities.
is by identifying a train of influential neurons that bridge the input and the output.
So in this paper, we propose a new method which is the neuron paths. It starts with the metric, the joint attribution score. It's a metric to evaluate the joint contribution of a set of neurons across layers. It integrates gradients from a baseline which is zero effect to the actual neuron values.
With this matrix we can have our neuron path definition. It's a sequence of neurons, one from each layer, that maximizes the joint attribution score. And here is the pipeline figure of our proposed method. In this paper we will only focus on the neurons within the feed-forward networks.
For the searching algorithm, we'll use a layer progressive neural locating algorithm that iteratively selects the most influential neuron player, and it comes to the validation of our neuron paths approach. The first is the quantitative comparison. We'll do manipulation experiments by either generating out
The selected neurons which is removal or doubling the selected neurons which is enhancement. The first finding is the neural path method more effectively identifies the inferential neurons within the model and we also showed the probability deviation of this manipulation study. So the finding is the discovered neural paths
play a vital role in model influence and how do we learn from the neuron paths the first is some certain neurons contribute more at each layer to specific classes which is intraclass analysis
And for intra-class analysis, we can see that neuron passes reveals semantic similarity of different categories. And finally, we
We tried to explore the potential application of our proposed neural path method by doing a pruning experiment. We can see that neurons within vision transformer models are largely redundant with only a sparse subset significantly impacting the model performance.
Finally, looking ahead on some opportunities and some future works, so we can expand our approach to more modules beyond the void fieldforward network, for example, the attention networks, right?
And we can do some cross-task adaptations. We can apply the neural path framework to diverse tasks besides the classification. For example, segmentation, we do analysis or generative tasks, right? And we can do something toward trustworthy AI by improving the model interpretability, right?
And finally, some potential for combining this approach with other explainability methods like information theory for richer interpretations. Okay, that's all. Thanks for listening.
