# Poster 30465

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/30465

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone, today I will present iCreate2025 paper titled Improving Data Efficiency While Creating Out-Driven Rating Systems. First of all, I will introduce motivation. Recently, we got a new consensus that data quality matters far more than quantity. Therefore, the criterion of data quality is crucial. Here we have...
theoretical metrics such as perplexity or completion length and there's another parallel work called an M-based data selection such as M-driven rating systems among different data quality metrics M -driven rating system have shown more competitiveness
This system will utilize per-channel AMs to generate rating scores for individual data samples based on specific prompt templates. However, there are inherent square roots within these systems. Here we provide an example to illustrate this. And intuitively, square roots are wide-speed and heavily depends on rating AMs.
How to detect the score errors? Here to detect the score error patterns we introduce KNN score cross-validity hypothesis for theoretical analysis without knowing the ground truth scores and then we utilize consensus vectors to measure the agreement between neighboring scores.
Here we provide a binary example to illustrate how to use consensus equations to derive the score transition matrix. This score transition matrix measures the probability of transitioning from ground truth score I to the observed rated score J. The theoretical demonstrates three...
Critical error patterns of three different rating LMs. To select high-quality score, high-quality samples, we propose a three squares pipeline. This pipeline includes four steps. In step one, we use LLM to evaluate data samples. In step two, we estimate the score transition matrix.
and then use it to curate the scores. In the step 3, we will calculate the long tail scores to measure the data diversity. Finally, we will select data samples based on the curated scores and long tail diversity scores to prioritize quality while maintaining diversity. Here are the main empirical results.
From this table we have three observations. The first one is 3.3% of the data are from the full data pool. The second one is speaker LLM plus score curation can obtain better performance than GPT-4 minutes model performance. The third one is score curation works for all rating models.
To evaluate the high quality selected by the squares, we introduce a human annotated dataset, Lima. By comparing with Lima, we can see that their square two can be an alternative to Lima.
Then by resisting data scaling laws, we can see that their squares consistently outperform baseline across different data budgets. Here I would like to summarize the main contribution of this paper. The proposed data pipeline can largely improve data efficiency by using only 3.3% of the data pool and can be an alternative to LIMA. Thank you very much.
