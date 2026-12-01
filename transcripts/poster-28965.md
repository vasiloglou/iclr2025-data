# Poster 28965

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/28965

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone, this is Abhishek. I am excited to present our paper ProbeScale, a method for making transformer encoders more efficient in universal segmentation tasks. Vision transformers are powerful for dense perception tasks, but efficiency remains a challenge. So the question we ask is, can we retain performance while reducing compute? We build our work on the popular image segmentation model Manos 2.4. It has three components, a backbone, an encoder, and a decoder.
The backbone extracts multi-scale features from input images. These multi-scale features are passed through an encoder which helps them attend to each other across resolutions. The decoder then
transforms these attended features into segmentation masks and their associated labels. We show this whole operation in this figure. Notice that the encoder takes all the backbone multi -scale features concatenated together. Now while the backbone can be a CNN, the encoder and the decoder are pure transformer modules. Despite its strong performance, mask to former is computationally expensive.
To reduce the computation cost, one can easily use small backbones like ResNet 50 and Senti. However, with such small backbones, the encoder computation cost dominates the whole computations by almost 50%. To address this challenge, we propose ProScale, Progressive Token-Length Scale. It's a plug-in method to reduce computations in transformer encoders.
The key idea is to progressively introduce new tokens through deeper transformer layers, which means fewer tokens would lead to less compute while preserving critical information. Flow scale works great. It significantly cuts computation while maintaining and sometimes even improving segmentation accuracy. Thank you for your attention. The code and the paper are available on GitHub. We're happy to take any questions.
