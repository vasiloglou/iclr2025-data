# Poster 32087

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/32087

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone, we propose a new deep language pre -training framework named millennia that can achieve superior zero-shot 3D language segmentation performance. The advent of the new language pre -training method, for example, clip has eliminated a new paradigm for remarkable zero-shot object recognition.
This breakthrough also paves the way for significant advancements in video shot release detection and diagnosis. However, leveraging the video shot capability of video language pre-training 3D latent segmentation remains a scarcely explored area. This extension is non-trivial and face two main challenges.
First, the substantial gap between the upstream contrastive pre-training task and the downstream pixel-dense prediction task, with former focuses on aligning image-level global representations with text embeddings, while the latter requires fine -grained vision-level understanding.
Second, lesions can exhibit significant variations in shape and size and may present with blurred boundaries, simply using text inputs such as raw reports or relying on common knowledge of disease definitions is insufficient for learned generalized representations.
In order to segment unseen vision categories, we propose several key designs. First, we utilize a set of mask tokens to leverage multi-scale region information for locating diverse legends. Second, we designed sensible text representations that are robust to out-of-distribution visual characteristics of unseen legends.
Specifically, we structure texture reports into descriptions of various elemental disease visual attributes, for example, shape, intensity, location and density variation.
So we propose a multi -scale mask attribute alignment method which aligns the these region features with different attributes forming multiple positive pairs for each region mask to establish
Fine-grained relationships between video features and various disease attributes. Lastly, we design a cross -modal knowledge injection module that leverages both the enhanced mask and attribute embeddings to generate predictions. Building on this design, we propose a new framework for zero -shot 3D lane segmentation and we named it Millenia.
The inference process of millennia is composed of four steps: Step 1, image partition via masked tokens. Step 2, mask attribute matching. Step 3, cross-modal fusion, and mask prediction. Step 4, disease identification via attribute querying. To thoroughly validate the effectiveness of millennia,
We evaluated segmentation performance on both seen and unseen images using the MSD -KIPS 3 and a curated real -world in-house dataset. Millennia consistently outperforms state-of-the-art methods across 12 legend categories. The qualitative results also demonstrate the merits of our method.
This is the visualization of segmentation and lesion attribute matching results of millennia. We also provide examples to illustrate how our model handles ambiguous or incorrect text inputs demonstrating the model's robustness. Well, overall, millennia is a novel and effective vision language pre-training method.
Tail for 3D zero -shot median segmentation. We also discussed and outlined some promising directions for future research. And thank you very much.
