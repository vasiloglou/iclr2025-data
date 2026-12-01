# Poster 29604

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/29604

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

This is Qichen Peng. I'm going to present our eye -clear 2025 work 3D vision language Gaussian splatting. The advancement of 3D reconstruction method such as Gaussian splatting has enabled effective acquisition of 3D color representations from 2D images via inverse graphics.
Moreover, vision language models such as CLIP are now capable of generating dense 2D language maps, assigning semantic embeddings to each pixel in an image. Combining the two, recent solutions like LensBlat and L_E_Gaussians can sequentially learn
Vision and semantic scene representations, but the two modalities are poorly tied together. The rationalization of language features incorrectly relies on the color opacity parameters, which degrades performance, especially for reflective and translucent objects, and the embedded 3D GS cause overfitting on color modality.
thus resulting in semantic inconsistency. Therefore, we propose a novel method which strikes a better balance between the vision and semantic modalities, jointly learning the two to achieve greater accuracy on a variety of downstream tasks. Then our contributions are as follows.
First we introduce a semantic -aware rasterization process to jointly render color images and language maps. We first concatenate color features C_I_ and language embedding F_I_
To endue self-attention to fill these two modalities so as to enhance the semantic consistent semantic features, we also introduce a learnable attribute named smoothed semantic indicator for the language feature resizination so that it no longer relies on color opacity while the resizination of both color and language features are conducted in parallel to maintain efficiency.
Furthermore, we also propose a view blending technique designed specifically to augment the semantic modality by leveraging multimodal information. Our approach involves blending two ground truth language maps to create new ones while providing semi-consistent corresponding camera poses through pose interpolation involving linear and spherical linear interpolation.
Our goal is to enhance the semantic consistency across existing views and the associated synthesized images thereby regularizing the 3D semantic representations. So we leverage the augmented data to introduce an additional custom loss.
We evaluate our solution against the state of the art over various applications such as open vocabulary object localization and as well as open vocabulary semantic segmentation, showing greater performance all across numerous public benchmarks.
We also provide some ablation studies to validate our contributions, such as the impact of semantic indicator on the quality of relevance maps as shown there. Please refer to our manuscript for our complete experiments as well as the methodology. In short, the goal
of our 3D Visual Language Gaussian Splatting model is to strike a balance between the visual and language modalities, rather than simply embedding language features into RGB -based reconstruction.
Here is a novel cross-modal rasterizer that parameterizes the correct rendering of language features, and a novel camera view blending scheme to regularize the language modality through enhancing semantic consistency between existing view and novel views, leading to more robust 3D semantic representation. That's all. Thank you so much.
