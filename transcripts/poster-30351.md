# Poster 30351

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/30351

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone, my name is Ray Jiang. In this video, I would like to share our work which is it's version 3D situated spatial understanding of 3D world in large scale models. This work is co-supervised by Dr. Precious Kojevski and Dr. Yifu Huang. In this work, we try to address the limitation of the current 3D large scale models.
that they have trouble to understand the basic straight visual information. For example, in this...
figure that given like a question what should you do to wash hands and if you provide a different situation like in this case you're standing beside a trash bin while there's a toilet in front of you but in this case another situation is you're standing beside a trash bin while there's a toilet behind you but given those different situations the current 3D LMs they can't
When they ask questions like what should we do to wash hands, the current three UMs just provide a very basic answer like scrub your hands with soup and water or like go to sink without any special information. But for the embodied agent, those kind of special information is very important to understand.
the layout of the environment based on its current initial heading or elevations. So we hope the agent can say, okay, give it different situation, say, okay, in this case, you should use the sink on the right because if you face this sink is on your right. And for this case, the answer is to sink on the left.
Why the current 3D apps cannot achieve this goal because there's no data to train this task.
So although there are like human annotations for this task, there's kind of like, you know, like human annotations very expensive. This is not like optimal way to solve this problem. So this brings us motivate us to think like whether there's kind of like whether we can use LM to help to generate such data. So in this work, the first contribution is to we propose such a pipeline to generate like situated understanding data set.
uh to help the agent to understand the uh environment special environment uh this figure shows our pipeline so given a 3d scene we first design the situation which is kind of to put to set where the agent stand and what uh orientation the uh headings the agent initial headings the agent look at
And after we have this situation, we then build a situated scene graph, like to say, okay, standing in this point, what is the relationship between a standing point with other surrounding objects. We consider different spatial information like the angle, distance, and pass-by attributes.
After we have those Kaggle Lexi-trained using Graph, then we input to the apps to do a bit like prompt engineering to generate security captioning and also security QA.
In this figure, in this slide we show an example of our Spreader's 3D dataset. You can see in the central captioning it's kind of like given a direction or standing point the agent is supposed to describe the surrounding environment and also like a
There's a QA like we provide different level of challenges to let Asian to answer the corresponding object align with the spatial information. The second contribution of our work is to introduce this kind of like we propose alignment loss to narrow the gap between the 3D space and the text space.
Um, and this figure shows our qualitative study you can see compared to the baseline models our work can not only can generate the object related object but also provide very accurate spatial information based on the initial situation.
Yes, that's kind of basic idea of our work. If you are interested into the experiment or more like details of our design, you can look at our paper. Thank you.
