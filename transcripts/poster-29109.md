# Poster 29109

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/29109

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello, everyone. I'm Binghao Liu from Alibaba Damo Academy. Today, I'm excited to briefly introduce our paper titled Prototype Antithesis for Biological Fieldshot Class Incremental Learning. Let's start with the motivation behind our work. In the field of biological data analysis, new or variant species frequently emerge.
These key mind models capable of incremental learning and iterations. However, under traditional frameworks, a challenge arises when new species closely resemble existing ones, a scenario quite common in biology. In such cases, models tend to confuse new and old species.
Resulting in poor running performance on the new species while also degrading accuracy on the old ones. To tackle this issue, we propose a novel method called Prototype Antithesis. Within the framework, our model simultaneously captures two types of features, those unique to each species and those shared among similar species within the same family.
When learning new species, it leverages this knowledge to better identify the distinctive features that set new species apart from existing ones, effectively reducing confusion between new and old species. Our method consists of two key components: Residue Prototype Learning.
Channelled RPL and Residue Prototype Mixing channelled RPM. In the meta-learning phase, RPL uses species-level and family -level labels to decouple species-unique and family-shared features during the learning process. These features are then stored in the class files parameters, known as prototypes. In the incremental learning phase,
RPM mixes the trend time series features with those of the new species. This drives the model to focus more on the unique trends of the new species, while generating additional samples to address overfitting, which is a common problem in few-shot learning task. Our experiments
demonstrate that the model successfully decouples features, significantly reducing confusion between new and old species. Moreover, it outperforms other methods on public datasets, showcasing its effectiveness. Thank you all for your attention. For more details, please refer to the original paper.
I would be delighted to engage in further discussions with you. Thank you.
