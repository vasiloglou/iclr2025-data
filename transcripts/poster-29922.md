# Poster 29922

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/29922

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone, my name is Xinyu Su. Today I'm excited to present how recent work titled Learning to Discover Regulatory Elements for Gene Expression Prediction. Let me begin with some background knowledge. Gene expression prediction is a key task in understanding gene regulation.
It helps us explain how different genes are turned on or off in different cell types and under different conditions, which is critical for understanding development, disease and cell identity. Both DNA sequences and epigenomic signals play crucial roles in regulating gene expression.
While the DNA sequence encodes the static genomic context across all the cells, epigenomic signals provide dynamic cell type specific context about which regions are active or repressed. Integrating these two sources of information is essential for accurate prediction.
In practice, gene expression prediction remains challenging. Many existing models rely only on DNA sequences, and thus cannot capture cell type specific regulatory mechanisms. While epigenomic data provides a context, it's often very noisy and inconsistent across platforms.
Meaning each technology brings its own biases. Most models also treat sequence and image genomic signals in separate pipelines, failing to learn their interactions. And finally, regulatory elements are sparse and distal, meaning that they can regulate genes from very far away, making them hard to detect and model.
All of these limitations motivate our goal to create a unified framework that can directly discover active regulatory regions and accurately predict gene expression. Our key idea is to model the causal relationship between DNA epidemiomic signals and gene expression directly.
We first build causal relationship as the figure shows. We think DNA sequence contains all regulatory elements that can interact with a target gene.
The co -activator regulator region (RAG) can directly affect the gene expression value. Both DNA sequences and epigenomic signals contribute to the key Causal Region, and the regulatory elements RM reflects the active regions in the cell.
Based on the previous causal relationship between the DNA sequence, epigenomic signals and the gene expression value, we build up this framework. Try to model both sequence and signals into better distribution and combine them to learn a mask to select actively interacting regions. Finally, we use a predictive model to predict the gene expression value.
For the experiments, we evaluate our model on two human cell types, GM12878 and K562. As metrics, we use MSE, MAE, and Pearson correlation, comparing the predicted expression values to real cage measurements. Cage stands for Cap Analysis of Gene Expression.
A technique that can provide accurate expression quantification near transcription start sites. Compared with other baseline methods, our model achieves significantly better performances, especially in capturing subtle but functional regulatory regions.
This suggests that directly modeling a causal regulatory mechanism can lead to better biological insights and predictive accuracy. Thank you so much for your attention.
