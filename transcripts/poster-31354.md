# Poster 31354

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/31354

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello, my name is Tess Ivanova. I am a faculty fellow at the Department of Statistics at University of Oxford and today I would like to tell you about our blog post called Towards More Rigorous Evaluations of Language Models. This was joint work with Ilya Liski and Muncho Konstantinov.
Now the key takeaway of our blog post is super simple. It is to add error bars to your large language model evaluations.
As we know, researching LLMs is very empirical in nature, and therefore error bars are really essential for making robust and reliable conclusions. They also help us sort of prevent us from over-interpretation by giving us an idea about the uncertainty in our results.
In this blog post we use a recent paper that gained popularity on social media as a case study. The paper is called the GSM Symbolic Understanding the Limitations of Mathematical Reasoning in Language Models. And as the title suggests, this paper looked to evaluate the mathematical reasoning abilities of LLMs on a modified version of the GSM8K dataset that is called GSM Symbolic.
On this new data set, language models are found to perform much worse than on the original GSM 8K data set. Indeed, as we can see on this plot, the red dots, which correspond to the accuracy on the original data set, are higher than the accuracy on GSM symbolic, which is denoted by blue triangles.
Now this, along with some additional statistical artifacts, is then taken as evidence to suggest that language models don't really reason. So one of the questions that we ask and answer in this blog post is whether this performance difference is actually significant. To do that, we simply add error bars around the performance of GSM 8K.
And with very few exceptions, we can see that the performance on this new data set lies within the 95% confidence interval that we construct.
So what this tells us is that taken individually, only Phi 2, gamma 7b and Mistrov 7b instruct perform statistically worse on this new GSM symbolic benchmark and in fact LAMA 3-8b performs better on GSM symbolic than on GSM 8k.
However, we can also notice something else, right? There is a trend that models tend to perform worse sort of taken together, right? So the red dots tend to be larger, tend to be above the blue triangles.
And of course, we can test for that as well. Indeed, we find some weak evidence that models sort of jointly perform worse on GSM symbolic than on GSM 8K. However, it is important to acknowledge that a lack of reasoning abilities might not be the only reason why this discrepancy occurs.
And indeed, the more obvious reason for this might be that the underlying data distribution of GSM symbolic might be different from GSM 8K. We find some evidence to suggest that these are in the different distributions and that the distribution of the newly proposed benchmark is actually harder than GSM 8K.
Details on all of this along with further statistical analysis can be found in the full blog post which you should check out if you're interested and finally if you're interested in learning more about how to add error bars to your LLM evals you should check out our position paper which is on archive and which also comes with a sort of super lightweight library that allows you to
to construct these error bars super easily in practice. So to conclude, consider adding error bars to your large language model evaluations. It is super easy and it is super cheap. Thank you so much for listening.
