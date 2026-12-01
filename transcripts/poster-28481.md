# Poster 28481

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/28481

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello, my name is Jian Hongbai from Zhejiang University, and I'm excited to introduce our work, CINCA Master: Centralizing Multi-Camera Video Generation from Diverse Viewpoints. Let's take an overview of CINCA Master. In summary, CINCA Master generates multiple synchronized videos of the same dynamic scene.
It has the following main features. First, it enables multi -camera synchronized video generation. Secondly, it enables synthesized from diverse viewpoints. And thirdly, it is a simple and efficient model on top of pre -trained text-to-video models. In addition,
We release a multi-camera synchronized video dataset rendered with Unreal Engine 5. Now I will briefly introduce the background and motivation of our work. Existing works in multi-view video generation focused on 4D object generation or generation on specific domain.
such as Autonomous Driving? Well, this paper explores how to achieve open-domain multi-camera video generation. So why should we focus on multi-view open-domain generation? We believe there are two main reasons.
Firstly, in filmmaking, switching back and forth between multiple cameras is commonly used to create a storytelling atmosphere. Secondly, it can be used as a data generator for various downstream tasks, for example robotic manipulation or 3D human pose estimation.
We propose a simple and effective method to achieve multi -camera generation. We introduce two new components, and the first one is a camera encoder which project the camera intrinsic into the embedded space and the second is a multi -view synchronization model.
It modulates multi-view features under the guidance of camera parameters. Due to the strategy of available multi-view videos, we use a hybrid training set, which is composed of multi-view image data, multi-view video data, and general video data. Here is an illustration of the rendering data set.
We basically replace characters into 3D scenes and set up multiple cameras for rendering. Here are some results. It shows that the central master outperformed baselines in terms of view synchronization and camera accuracy. Last but not least.
I also want to introduce our subsequent work RecapMaster. Basically it takes a source video and a target camera trajectory as input and output a new video with the normal camera trajectory. In other words, it allows you to recapture a video with the desired camera trajectory.
camera trajectory. Here are some take-home messages. Firstly, we propose SyncTempMaster to synthesize multi-camera videos from the text prompt and camera intrinsic. Secondly, we release a multi-camera synchronized video dataset rendered with Unreal Engine 5.
And lastly, our subsequent work, Recurrent Master, can recapture an input video using novel camera trajectories. And thanks for your attention.
