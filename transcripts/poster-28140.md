# Poster 28140

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/28140

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone. So our topic is partial Gromov-Warsan symmetric. In this work, we present a partial Gromov problem in the partial matching setting and we prove the related metric properties. So first, a lot of real world data can be modeled as a probability distribution, for example, the Euclidean data or the manifold data.
Optimal transport is a powerful mathematical tool which can be used to measure the similarity between the two distributions and this formulation
Classical OT can define a rigorous metric between the true probability measures. One limitation of OT is it generally requires both distribution are defined in the same space. To address this same space limitation, one classical work which is called the Gromov-Warsensen problem has been proposed. So in a new problem setting, we model the data.
as a metric measure space, which is defined by this tuple. So X is the space, DX is the metric function in the space, mu is the probability distribution. And the Gromov-Wardenson problem, or for short GW problem, between the two metric measure space, is defined by this quadratic formulation.
And similar to OT, GW also defines a Ravelous metric. In addition, the classical solver for GW problem is called the Frank-Wolf solver, whose complexity in general is n to the 7. And both OT and GW require you have balanced mass, so it means that your two distributions must be a probability distribution.
So to address this issue, in this work we propose the so-called partial grand model of worst-and-stand problem. In a new problem setting, the two measures are just positive measures, so their total mass do not have to be one. And the formulation is defined by this.
So the first term is the transportation cost, which is the same to the classical GW problem. This term tell you the mass which will be destroyed in the source domain. And this term tell you the mass which will be created in the target domain.
And similar to GW, we prove the partial GW is also a river symmetric for two different metric measures basis. In addition, we propose the relative framework solver for the new problem.
And here is a comparison between different GW problems. So the red is your source data and the union of the light blue and dark blue is your target distributed, is your target data. And you can see the GW problem.
We will give you a matching which match everything to everything and the PjW will only match the similar parts. So it will treat this part as outliers. The UjW is obtained by replacing this total variation term by the KL divergence term.
Under MPDW you can treat it as another equivalent formulation of the PDW. But in their formulation they don't have the penalty term. So MPDW is not a metric. In this experiment we test different GW distance in this point cloud classification problem.
So we pairwise compute all the JW or PJW, UJW and PJW distance, get a kernel matrix and based on this kernel matrix we train a linear classifier and test the accuracy. So you can see JW and PJW have higher accuracy because they are metric properties. And in this experiment we have two point cloud.
And we want to find the interpolation between them. The technique what we use is called the barycenter. The challenge here is the target point cloud has some outliers. So we observe that because the outlier, the GW interpolation is not desirable for some moment and Ptw gives you a better result.
Okay, so thank you for watching.
