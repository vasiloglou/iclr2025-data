# Poster 29976

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/29976

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hi, everyone. I'm glad to present our latest work, Framer, for interactive frame interpolation, which has been accepted to ICLR2025. The frame interpolation task aims at connecting two input frames to a coherent output video. The progress has been made, existing methods still face several challenges.
Firstly, they only provide deterministic results, ignoring the multiple feasible solutions and do not support user interaction. Secondly, they fail to connect frames or suffer from severe artifacts when the input frames are largely different. To tackle this, we argue that both problems can be solved by introducing explicit correspondence modeling on the point trajectories.
Our framer is trained in two stages. Specifically, we first train the UNet to support frame interpolation. Then we freeze the UNet and fine-tune the controlling branch to support point trajectory. Afterwards, there are two modes during the sampling stage. Specifically, the user can either use direct use directly connect the input frames or apply additional tracks to satisfy their customized needs.
The former mode is also denoted as the autopilot mode, as we guide the frame interpolation using estimated point trajectory instead of the user input trajectories. To this end, we first initialize the point trajectory by finding matching points between input and output frames.
We input the two input frames and connect them to form the initial trajectory. Then we propose a novel bidirectional point trajectory tracking method to update the trajectory via feature matching in the diffusing latent space. Here we show the workflow of the interactive mode in framework. We upload the start and end images.
We draw point trajectory and run the interpolation. We can set different trajectory in different runs. And this is the workflow of the autopilot mode.
The trajectory is automatically estimated for frame interpolation. Qualitative experiments and user studies validate the effectiveness of our method. Here is an example of the qualitative comparison. Framework.
can produce multiple visible interpolations guided by varying trajectories given the same input frames. Moreover, it facilitates multiple downstream applications like image morphing, novel view synthesis, cartoon and sketch interpolation.
and time lapsing and the slow motion video generation. You can find more results in our GitHub repo and website. Thank you for your time.
