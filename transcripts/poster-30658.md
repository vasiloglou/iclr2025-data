# Poster 30658

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/30658

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hi everyone, today I'd like to give a presentation about my paper titled Robust Detection and Enhancing Robustness of Radar Camera Fusion in Burst I -View for 3D Object Detection, which is accepted by the ACLIA 2025. And these are my co-authors and institutions.
Okay, now let's set the motivation. Both the inherent noise of the radar itself and the noise in the image signals will have a significant impact on the robustness of the model. Among all the external noises, addressing the noise caused by adverse weather conditions is the most intuitive and pressing issue. And because there are really limited simulations of the...
radar corruption especially the simulation that is complete enough so
We give the simulation, like we divided all of the radar corruption into four categories that are keep on missing, spurious points, point shifting and non-positional disturbance. Let's see below. These are some pictures of a camera signal in AdWords batteries like this one at night and rainy.
me and this one is heavy for gate and you can see that
In these situations, it will cause huge disturbance to our 3D object detection model. The impact for the radar noise, the impact of noise on the radar pattern is mainly reflected in the density and distribution of the point cloud. And this is also one of our major insights. And next is a method, 3D Gaussian expanding performs to
Relative denoising of the radar signal by utilizing the difference in the density of red points between the target area and the non-target area. Let's see the test picture. The sigma and the deformable kernel map determine the region and weights of the 3D Gaussian expansion and they are key parameters that determine the effect. And then as a confidence guided.
more than one across attention. As showing in this figure, we use degradation-aware head to learn the degradation level or we say to learn the quality of the image.
And then we create a confidence map on the clean data robot artifact detection also shows a comparable performance like you can see this table are also tested on the clean data and the robot detection get the state of the art performance.
Okay, this one. This one, this picture is under table.
Show the performance of robot-assisted detection in corruption conditions. Okay, then come to the conclusion. Firstly, robot-assisted is a radar camera fusion method designed to enhance the robot's ability of 3D object detection. Secondly, we designed two modules, encourage the model to pay more attention to the target area and the characteristics of high quality signal features.
Certainly, our robot-assisted OT performs previous methods in challenging degraded scenarios, and there are also some limitations that the future works could do. Firstly, for the task, robot-assisted OT is mainly
trained and evaluated on synthetic locality scene. This limitation is also is mainly caused by the limitation of data sets. If there are more real world locality scene data sets we will expand and like test our model on the real world data. That's all. Thanks.
