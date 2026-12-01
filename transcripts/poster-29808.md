# Poster 29808

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/29808

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hi everyone, I'm Yuuka. I'd like to give a brief introduction to our paper. Recently, various question and codings for transformer models have been proposed. If we categorize them based on their implementation, we can divide them into two types. Abstract which expresses a question of a document from the beginning and reactive which expresses a question reacting to other documents.
Furthermore, if we categorize them based on how the question is incorporated, we can divide them into two types, those that use imaginary embedding and those that are based on functions. For sharing encoding, it's either based on functions that are mostly derived from sine and cosine functions.
These two types of personal encoding are particularly relevant now because container models based on recent transformer models are increasingly handling long contexts.
ROP is a possible encoding that applies rotation modulation and its computation efficiency, but it has a low reconstruction capability and requires extra fine-tuning for around context. On the other hand, RBI is computationally efficient and has higher exploration performance. However, its throughput is
Capturing the wasp's dependencies because it remains the receptive field of attention.
Therefore, we propose a way to fix the frustrating representation. We represent push shots by incorporating labeled push shots into record PE. Record PE typically use random embeddings to represent push shots, but instead we incorporate push shots using labeled push shots.
We use the word specific parameters and much more scale parameters for each head invention index. For example, to prevent web data functions, our scale of two and a 60 of several ones general web break has a scale of two and a scale of six of minus one. We use of using much more parameters like this around us to capture a variety of expressions.
Please note that this does not exactly match the Weber threshold. However, because proposed method does not perform clipping, but operates similarly rather be it can capture relative position information over a wider range and at much lower resolution compared to conventional relative be.
We just X'd the model with the same size as a transformer-based model. We used the WickedCat as the one-dimensional 3D dataset and measured the properties of the transformer model using each personal encoding. Here are the results. The top table shows the properties result using a sliding window and the bottom table shows the result without a sliding window.
When using sliding windows, a suppression score for rock and a knob are good. On the other hand, when not using sliding windows, a suppression performance for knob and rock is poor. When I write performance well in a suppression, its interruption performance is worse than rock. On the other hand, our method, where whether it be
can outperform the other in both conditions. Our method is also possible to interpret and our method's interpretation performance is the best.
Additionally, we compared air bubble and over proposed methods in terms of the receptive field of attention. Loop does not limit the receptive field but with the maximum running rates during the training epochs to 512, their diagonal range appeared, which we believe it is to exceed its extrapolation performance.
On the other hand, our proposed method can capture information about indistinguishables without repeating the subjective field. Finally, let's summarize our main contributions. Thank you for watching.
