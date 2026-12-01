# Poster 29949

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/29949

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Welcome to my talk on Rethinking Invariance Regularization in Adversarial Training to Improve Robustness -Accuracy Trade-Off. Computer vision models based on deep neural networks are vulnerable to adversarial examples, which are carefully perturbed inputs to fool models.
Since adversarial examples can fool models without affecting human perception, they pose potential threat to real-world applications. Adversarial training has been the state-of-the-art defense strategy. However, these methods suffer from a significant robustness accuracy tradeoff, meaning that to achieve high robustness, they sacrifice accuracy on clean images.
Despite the extensive number of studies, this trade-off has been a huge obstacle to their practical use. One approach to mitigate this trade-off is leveraging invariance regularization, which encourages model invariance under adversarial perturbations by minimizing the distance between clean and adversarial outputs. However, this approach still leads to accuracy loss.
In this work, we closely analyze the challenges of using invariant regularization in adversarial training, and understand how to address them. First, we observe that the gradients of the classification and invariance losses conflict, leading to suboptimal convergence.
By decomposing the inverse regularization loss into two directions, we identified that the term enforcing clean representation to align with adversarial representation is the source of this conflict corrupting the representations. To mitigate this, we remove the conflicting term using a stop-gradient operation.
The second issue is a mixture distribution problem. Invariance regularization-based adversarial methods use both adversarial and clean inputs during training. We hypothesize that the model struggles to handle both adversarial and clean inputs due to a large distribution gap.
To address this, we propose using separate batch normalization layers for adversarial and clean inputs. This allows the model to normalize them with different batch statistics, improving training stability. Overall, our proposed ARAT introduces two key techniques to address the identified problems.
First, the gradient conflict is addressed using the stop gradient operation. Second, the mixture distribution problem is tackled with separate batch normalization layers. We demonstrate that properly addressing these two issues effectively improves the robustness accuracy trade-off. To summarize,
Our contributions are in two main aspects. First, we identify two critical issues in invariance regularization-based adversarial training, gradient conflict and mixture distribution problem. Second, we introduce ARAT, a novel method that systematically addresses these issues.
Through our approach, ARED achieves a state-of-the-art robustness accuracy trade-off outperforming existing methods. Thank you for taking the time and for listening to my presentation and if you want take a look into our paper.
