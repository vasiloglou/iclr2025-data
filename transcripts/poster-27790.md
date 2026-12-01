# Poster 27790

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/27790

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone, I'm here to present our recent work, FICTAL, a method that disrupts your memory back at segment level by introducing a conversation segmentation model that partitions long-term conversations into segments while applying compression-based noisy memory segments to enhance memory retrieval.
To support long-term conversation, this basic approach is typically performed retrieval augmented response generation by extracting memory banks from conversation history at either turn level, session level, or through summarization. However, we find that this traditional memory granularity exhibits limitations, for example, as shown in the figure on the right.
Term level memory is too fine-grained, leading to fragmentary and incomplete context. Session level memory is too coarse-grained, containing too much irrelevant information, and summary-based methods suffer from information loss that occurs during summarization.
The second challenge is that the redundancy in natural language impairs the retrieval system, such redundancy can affect noise, decreases the retrieval recall and complicates the extraction of key information.
Here is an overview of our framework to compress sparse memory bank at segment level by using a conversation segmentation model that partitions long -term conversations into topically coherent segments.
We use speech-to-text as the conversation segmentation model by default, but we also experiment with more lightweight models such as Vistro 7B and even a Reberta scale model. And we find that these models can perform segmentation well. As a second step, second, denoise the memory segments by using a prompt compression model, LLM, link one two, to remove the redundancy in the segments.
There are segments that it has number of retrieval.
We conduct experiments on various data sets, segmentation models, response generation models, retrievers, and compares against a wide range of base lines as shown in the table. SeqA outperforms all base line approaches, showing a significant performance advantage, particularly on the long conversation benchmark Locomo.
We also conduct pairwise comparison by extracting GD4 to determine the better answer and conduct human evaluation using a carefully designed criteria for accommodate. We can see that SLR achieves a higher win rate and is more in line with human needs.
We evaluate the conversation segmentation model in dependability. Should we widely use dialog segmentation dataset to evaluate if a paper should have a GPT-4 powered segmentation model consistently outperform a supervised segmentation baseline. As an ablation, we remove the compression-based technology component from C-cup. The results in the table indicate that it will result in a performance drop.
up to 9.4 GPU score are local more. The reason is that the denoising mechanism can effectively improve the retrieval recall and increase the similarity between query and the relevant signals, while decrease the similarity between irrelevant ones, as shown in the figure below.
For more details, please visit our project page. Thank you and see you in Singapore.
