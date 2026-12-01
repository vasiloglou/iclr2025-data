# Poster 28141

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/28141

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

And more importantly, I'm elated to share our paper Quest Query-centric Data Synthesis Approach for Long-Time-Scale Scaling of Large Language Model. Large language models are typically pretrained using fixed -context lens. Recent advancements, however, have highlighted the importance of extending the context lens.
This lecture starts data by filtering long documents from training sites that face the package connectedness. For instance, data engineering demonstrated that increasing the proportion of long-text data can lead to better long-text recall abilities.
Sidewalk. Those documents often come from a few specific domains like grocery or SEO linked to a secured distribution which impacts model performance after continuing the training. Our studies synthesize non-connected data by concatenating short documents to achieve a balanced domain distribution.
Those methods can be classified into two categories, the standard method and the similarity -based method like KNN. The standard method randomly contaminates soft documents to match a specified text target length, and the similarity-based method aggregates.
symmetrically similar documents by contaminating a document with its topic, most similar counterparts from the corpus. Some other similarity -based methods overemphasize semantic correlation. They are prone to falling into narrow context. The results show that as a prioritizing
And that's the diversity as an expression of semantic correlation or over -exercising semantic correlation while stereotyping connectivity leads to suboptimal phenomenon of a lens. We propose a quest and it...
Simultaneously ensures semantic correlation and kinesthetic diversity within the long kinesthetic data. Our inspiration stems from the observation that a similar pair is an aggregate semantic relevant but low redundancy documents were search engines.
PRESS includes five steps. The first is physics of query for each document in the data set, and the second is extract keywords for each query.
The third is building an involuntary index based on the keywords, and the fourth is oversample low-frequency keywords to achieve a more balanced data distribution. Finally, we can generate documents under each keyword to form long -text data for training.
The results is that CHRIS demonstrates better performance on average on the long bench or long book period. CHRIS attends a faster performance. In addition, CHRIS long stream achieves 97 accuracy on the needle unit fast track task.
And I even portray one of the percent accuracy with 1 billion connections. That's all. Thanks.
