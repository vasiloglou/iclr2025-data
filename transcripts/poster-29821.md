# Poster 29821

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/29821

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hi, I'm Angelo and I'm going to share with you our work on model compositionality and incremental learning. In our work we focus on a setting with declassification tasks in which for each separate task we fine -tune a specialized different model. Importantly, each model starts from a common retrained base model with weights indicated with the zero.
In our work, given a pool of all these specialized models, each of which has been fine-tuned on a separate task, the overall goal is to obtain a composed model that works well across all tasks. One possible solution is given by weight averaging, which basically means averaging all the weights within the pool to obtain our final model.
Our works deal with the weight averaging and in particular try to answer the three research questions. The first one tries to establish a relation between the empirical risk of each individual model and the empirical risk instead of the compositive model.
To derive such a relation, we employ the second-order approximation of the empirical risk, and show that under some condition we can apply the Jensen inequality. This inequality is particularly important because give us an upper bound to the performance, to the empirical risk of the composite model.
In the second research question, we try to leverage on this finding and try to give a way to train all individual models in order to achieve a reliable merged model. We basically try to optimize to reduce the upper bound and we do so by leveraging continual learning.
In our approach we basically extend the training algorithm of each individual model in order to minimize the error on data from other tasks. To do so, we basically encourage the model to stay close to the prediction of the original base model.
The third research question instead revolves around the optimization, the direct optimization of the loss of the composed model. Basically, we transform the inequality into an equality and show that we can optimize directly the loss of the composed model, but we have also to take into account another regularization factor that basically is the alignment between task vectors.
We formalize these two ideas into two distinct algorithms and show that basically when benchmark in a class incremental setting they achieve state -of-the-art performance. Second outcome is that more important that says us that applying regularization is a good way to enhance model compositionality.
So the take-home message is that in order to have an effective model composition we have to ensure that each model perform well on other tasks and in order to do that remaining within the peritoneal basin as we do basically in a continual learning is a good valuable strategy. In future works we plan to investigate application to other domains or architectures.
We invite you to join us at our poster session and thank you for the attention.
