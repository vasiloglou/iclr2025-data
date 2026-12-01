# Poster 29476

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/29476

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Thank you for watching this presentation. The title of our research paper is Self-Supervised Vision Models for Electron-Aware Molecular Representation Learning.
In conventional machine learning methods on chemical data, we usually assume that we can obtain molecular structures or crystal structures or chemical compounds. Then we convert the molecular and crystal structures into the molecular graphs, crystal graphs and molecular fingerprints. They are used as the input data of machine learning models to predict target molecular properties.
won't generate molecules of desired properties. However, this fundamental assumption we can obtain the molecular structure is not realistic in real-world chemical applications due to the following two reasons. First, many chemical components are not pure. In other words, chemical components usually consist of two or more molecules.
Obtaining molecular structures of mixture compounds requires extensive computational cost. Second, we cannot observe accurate 3D atomic coordinates and electronic density of real-world chemical compounds due to the inevitable quantum mechanical uncertainty. The goal of this work is to learn informative molecular presentations from observable molecular descriptors.
If the quantum mechanical wave-like molecules are described by the electronic density and it plays an important role in determining the physical and chemical properties of the molecules. However, only 2D molecular structure such as SEMISE is accessible in real-world chemical experiments.
The purpose of the proposed method is to learn electron away molecular representations from the accessible 2D molecular structure. To this end, we reformulate the molecular property prediction problem on molecular graph into the problem on the molecular graph and hidden electron library information.
The overall proposed process of the proposed method called daily statics from the input to the molecular graph that it estimates latent embedding that contains the electron vibration information about the input molecule. Finally, the prediction network predicts the target molecular properties based on the input molecular graph and estimated electron vibration information.
However, the electron level information is not observable in most real-world chemical compounds. For this reason, DALI estimates the hidden electron level information X0 through a diffusion model, but the ground truth level X0 is still not observable in the training process of the diffusion model.
In this study, we mathematically derived a self-supervised diffusion model to learn the diffusion model around hidden electron map information.
Recently we proved that we can allow the diffusion model without the ground truth label S0 by approximating it to the diffusion model restoring the input 2D molecular graph from a set of decomposed substructures of the input 2D molecular graph. Please check section 3.2 and appendix B for more details.
By moving the prediction model based on Gailet predicts the target molecular property as follows. We conducted comprehensive experiments on graphene molecular data sets containing experimentally collected molecules and their properties. As shown in this table, Gailet achieved state-of-the-art prediction accuracy for most benchmark molecular data sets in various chemical applications.
Thank you for watching this presentation.
