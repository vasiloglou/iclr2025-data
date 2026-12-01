# Poster 27792

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/27792

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone, today I'm excited to present our work on enhancing uncertainty estimation and interpretability using the Bayesian non -negative decision layer. Modern deep neural networks rely on a deep feature extractor, followed by a dense decision layer with millions of parameters. However, this dense layer lacks interpretability, making it difficult to understand model decisions.
By introducing sparsity in the decision layer, we can make the model more interpretable by focusing only a small number of crucial linear coefficients and deep features that drive predictions. On the other hand, most existing deep networks are deterministic and lack uncertainty estimation.
To address this, we model the classification task as a generative process of labels. By introducing a stochastic latent variables into the decision layer, we effectively transforming it into a Bayesian network. This enables principled uncertainty estimation. We introduce the Bayesian non-negative decision layer to make DNNs more interpretable and capable of uncertainty estimation.
It factorizes labels into gamma distributed components, leveraging stochasticity in training for uncertainty estimation. Meanwhile, the non-negative and sparse gamma prior ensures the model is both identifiable and interpretable.
Our experiments show that BNDR maintains model performance while achieving higher accuracy at the same level of sparsity compared to other sparse decision layer methods. Meanwhile, BNDR enforces the latent variables, that is theta and phi, to be non-negative, which facilitates feature disentanglement.
The visualization results indicate that the feature learned by BN-DL exhibit greater semantic consistency. A key advantage of our approach is that it enables uncertainty estimation by modifying only the decision area. This comes with negligible added complexity while allowing the model to quantify uncertainty in its predictions.
Our results show a strong negative correlation between uncertainty and accuracy. High uncertainty often occurs near ambiguous classification boundaries, such as misclassifying a wine bottle as a wine glass. In summary, BNDL enhances both interpretability and uncertainty estimation without sacrificing performance. We believe this work is a step forward in making deep learning models more transparent and trustworthy.
Thank you for your listening.
