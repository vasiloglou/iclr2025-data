# Poster 28033

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/28033

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone, I'm Yu Han Cheng, and let's start our recording.
Our paper title is Knowledge Localization and Query Localization. So let's introduce from the knowledge neuron theory. And the knowledge neuron theory's core hypothesis is that feed-forward layers can store knowledge, and we call these units knowledge neurons. And there are two questions about this theory.
First of all, let's introduce from an example. We know that the knowledge theory assume that for the same fact, different queries may activate neurons in the same locations, but we find for some facts, different queries may activate neurons in different locations.
locations. So we first to conduct an experiment to validate this limitation. We propose the consistent C-score and our conclusion is that the inconsistent knowledge is widespread.
And we also conduct another model editing experiment, and we find that for inconsistent knowledge, editing single queries shows poor generalization, and editing union of neighbor queries, no linear ones, shows poor locality, higher perplexity, and also confirm that knowledge is inconsistent.
And so we found a statistical and model editing perspective to confirm that knowledge localization assumption is not always valid. And naturally we propose our new assumption.
These are two problems with the knowledge stabilisation assumption, and the first is the knowledge storage we have mentioned before, and the second is the knowledge-neuron theory completely ignore attention mechanism.
So, first, we need to know how the knowledge and the knowledge journals is corresponded, and we find that for inconsistent knowledge, localization results relate to the query itself, not the fact, and show the query-dependent characteristics. And we also find that the completely consistent knowledge...
history and the consistent knowledge can be viewed as a special case of inconsistent knowledge.
And for the attention score, we find that the attention module play a role in dynamic scale selection, and so we find first for the queries corresponding to knowledge neurons and the data video and the data probe both show significant changes, but for neighbor queries corresponding to knowledge neurons.
and for non-originants, these two is the best lines. These two matrices show no significant changes and proves that modulation model saves selection function rather than storage function. And finally, we do a downstream instrument application.
And we introduce the consistent aware score and reward high activation values while penalizing low consistency. And we find for inconsistent knowledge, model editing based on query localization hypotheses works better. And this is our paper. A very brief introduction. Thank you.
