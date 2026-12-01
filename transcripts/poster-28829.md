# Poster 28829

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/28829

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone, today I will be presenting our research on integrative decoding. We developed a novel decoding strategy that enhances the factuality of large language models. LLMs have made significant advances, but they are still prone to generating non -factual content, often referred to as hallucinations, and our aim is to improve the factuality of LLMs with self-consistency.
Self-consistency is essentially a measure of how consistent the different outputs from an LMM are when it's given the same prompt multiple times. The core idea here is that if a statement appears consistently across several sample responses, it is more likely to be factual.
Because of this tendency, self-consistency can serve as a useful indicator for hallucination detection and uncertainty quantification.
So previous research has shown that self-consistency can also be used as a useful tool in mitigating hallucinations in large language models. But the problem is existing self -consistency-based methods often have strict constraints on the task format. They are only applicable to tasks where you can easily define consistency as exact matches between
answers like arithmetic problems or multiple choice questions. So this leads to the research question, how can we apply self-consistency to improve factuality in open-ended and long -form generation tasks and do so efficiently? To address this, we introduce integrative decoding, or ID.
It is a novel decoding strategy designed to improve factuality by implicitly incorporating self -consistency within its decoding objective. It begins by sampling multiple responses to a given prompt. For each sampled response, it constructs a new input by incorporating the original prompt with the sampled response.
Then it processes all these inputs concurrently. At each decoding step, it aggregates the predicted probabilities from all these inputs to select the next token. By doing so, ID can generate a final output that is more consistent with all sampled responses. This simple approach actually incorporates self-consistency within its decoding ability.
In objective implicitly, we compare the integrated coding with existing methods for reducing hallucinations, and we can see that with no need of retrieving external knowledge and additional training, integrative decoding consistently improves the factuality performance over six types of large language models with substantial improvements on three benchmarks.
Beyond just improving factuality, integrative decoding also offers several unique advantages. It strikes a good balance between factuality and informativeness, and is also effective and robust in very long-form document-level generation tasks, and its performance continues to improve as we incorporate more sampled responses.
In conclusion, we propose integrative decoding which offers a promising approach to improve the factuality of large language models by implicitly incorporating self-consistency into the decoding process, ID achieves significant improvements across various tasks and models.
Future research directions would include combining ID with specular decoding for efficiency improvement and exploring more precise ways to approximate the self-consistency objective.
