# Poster 28206

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/28206

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello, my name is Yesh Nemeczek and I would like to present to you the work LICE. LICE is a shorthand for likely counterfactuals or likely counterfactual explanations. What are counterfactual explanations? If you are not aware, counterfactual explanations are
explanations which take the form of a minimal change in the input in order to achieve some desired output. So imagine you want to apply for a loan but you're rejected, so you get the explanation you would get this loan, you would be accepted if your income was $100,000 instead of $75,000.
Other than this minimality of this change, there are many other desiderata for counterfactual explanations. For example, actionability, some things one just cannot change, for example, their age or something like that, or gender.
One of the crucial, as it turns out, that we are concerned with in this paper is plausibility. We define plausibility as that the counterfactual should have a high likelihood with respect to the data distribution. Some works suggest that there is a trade-off between plausibility and similarity.
However, in our work we show that this is not really the case. We are able to successfully optimize plausibility and similarity at the same time, as you can see in this example image. What we see is the heatmap of likelihood and on top of it are overlaid the counterfactuals where the white cross is the fact of the original sample value. We see that lights are very close.
very plausible. And of course we are able to incorporate other further constraints such as the action ability I was mentioning or discrete data. How do we do it? Well, we do it by formulating some product networks in mixed integer linear optimization.
And then we basically solve a mixed integer linear program and obtain the closest counterfactuals. What are some product networks? If you are not aware, some product networks are a model of probability distributions. They take the form of a directed acyclic graph where...
They compute the samples likelihood. In leaves we have in our case univariate distributions and in the inner nodes we either do a weighted sum or a mixture of these distributions or a product of the distributions. And what is great about sum-product networks is that they are modeled both discrete and real-valued random variables at once which makes them very useful for
Tabular data. In conclusion, we showed that LICE is able to outperform other methods that focus on plausibility and counterfactual explanations and it can not only outperform them on the likelihood or on the plausibility, but it can also...
We mentally outperforms them on similarity. Here we see a plot where on the y-axis is mean sparsity and on the x -axis is the mean negative log likelihood. We see that lights take the prior to optimal solutions by quite a large margin.
And another thing that we have shown is that we are able to tightly approximate the sample path networks within mixed integer optimization, which opens up various future directions for future work, which could also be exciting.
So if you have any questions regarding any of this or if you have suggestions how one could use these semiconductor works with an integer optimization please let me know on this on this email right here or whichever other mail you are able to find and if you want to try our method the implementation is available on github at this link thank you very much and I hope
You have learned something.
