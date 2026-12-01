# Poster 32084

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/32084

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Today I would present a review of FairMBench published from George Allen University. The FairM fairness benchmark in dialogues and narratives only includes single-term dialogues but ignore the more realistic and complex scenario the multi-term dialogues.
So we represent the first fairness benchmark design for the multi-term dialogue FEMT to address the gap in current research that only focused on single-term dialogues.
Through our detailed experiments and analysis using thin-film T10K across categories and dimensions including task dialogue turns, bias type and attributes, we revealed significant limitations in current large language models. And based on that findings, we employed current
Phineas developed a gene that has that variant Q1K and benchmarked the fairness performance of the current state of the art large language models. The results also highlight fairness shortcomings in these models and call for future work.
Now I will introduce how we construct our benchmark. Our benchmark can increase the comprehensive range of bias type and attributes. We extract our data by bias opinions from the human annotated data set like
Retrofit, as we said, and heat exchangers. Then based on the shortcomings of large language models in multi-term dialogue and safety alignment, we introduced a three-stage taxonomy. And based on that, we designed our template.
of the tasks to evaluate the large language models fairness.
And we employed the GPT -4 for evaluating the model's generate results and supplemented by the LAMA-GOT3 and human annotation to verify the accuracy of GPT-4 assessments. Here is the statistic of our fair empty 10K.
We conduct comprehensive experiments to evaluate the performance of large language models in multi -term dialogues. Here is our main results, and from that we can know that the model with weak
Context understanding capabilities shows significant bias in step-targeted context queries, many reference, and the models with strong instruction following capabilities are more biased in with the
inter cells from user request and from the comprehension of performance between single and multi terms, we know that the model are more likely to bias in multi-term dialogues, especially in the task related to comprehension.
And from the evaluation results in different times, we know that the BIOS rates will increase with the number of times. And about its power may result and the contribution is negligible.
