# Poster 32114

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/32114

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

I will present our GREETI 3D taming large video diffusion transformers for 3D camera control. This is a collaboration between SNAP, SFU and UFT. The task we're tackling is 3D camera controlled video generation. This means we're given the text from, for example, an astronaut cooking with a pan and fire in the kitchen. We want to generate the scene.
a video which follows a certain camera trajectory and this text prompt. On the left side you can also see a reference camera trajectory video which represents the camera trajectory we're actually inputting to the video. And you can see these videos kind of follow the same camera movement. We're not restricted to actually taking a reference camera trajectory video but we can condition on any kind of camera trajectory.
And our goal is to fine-tune this pre -trained video diffusion model to learn this camera control movement.
Their previous works, which also tackled this task, the first work was motion control, which uses extrinsics matrices to condition a pre-trained unit video model with camera cameras. However, recently diffusion transformer models have gained a lot of attention and it's not clear how to adapt this model to these newer diffusion transformer models.
The results of motion control are promising because you can apply the same camera sequence to different scenes and you can see that they all kind of follow the same camera movement and the generated videos. Our method builds upon a pre-trained video diffusion transformer. Concretely, we build upon the SNAP video transformer and incorporate the camera control with a little bit different
camera conditioning mechanism. We first take the camera intrinsics and intrinsics matrices and transform them into plucker coordinates. These plucker coordinates have the same spatial dimensions as the video and by this we can basically use a control net mechanism which operates in the spatial and temporal dimensions and
Condition the pre -trained video model with control net blocks which take the placket coordinates as an input. In the end we basically align the placket tokens with the video tokens which have the same spatial temporal dimensions and we don't have to actually fine-tune the pre -trained video model. This ensures that the model generalizes beyond what we fine -tune.
the model on using the camera annotated data. Our results are very diverse and high in motion. Even though we only train the camera control ability on real estate 10K scenes which are indoor and outdoor scenes, we can generalize to all kinds of objects and dynamic scenes.
And they all have different kind of backgrounds, complexity, different number of objects, and we can show that our model generalizes really well.
To summarize, our model can generate scenes really fast because there's no optimization involved. Our model also works on any kind of category and complex scenes. However, we don't provide any space-time control. This means if we condition the model with the same text prompt and two different camera trajectories, the underlying scene movement and dynamics will be different. Also, our model is not explicitly grounded in 3D.
This means there's no view consistency for sure, so it can introduce kind of flickering artifacts.
