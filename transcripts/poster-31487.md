# Poster 31487

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/31487

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone, my name is Julia Grabinski and I'm happy to present to you as large as it gets learning infinitely large filters by neural implicit functions in the Fourier domain. This is joint work with Yanis and Margaret Koypar and as there is a trend towards larger kernels we wanted to investigate how large do CNN kernels really need to be and for that I will shortly go over our neural implicit frequency filters.
the ingredients and instructions how to use it and then follow up with a taste test or analysis
So let us go over the convolution theorem which states that a convolution in the spatial domain translates to a point-wise multiplication in the frequency domain. So this is much more efficient. However if we would learn these large kernels then we would increase the number of learnable parameters a lot. That's why we employ neural implicit functions with which we can fix the number of learnable parameters by using
stacked one by one convolutions which are fed with the coordinates of the multiplication width and then we could learn the multiplication width and have it easy and parallelizable
So how do we combine all of this? We use our learned weights from our neural implicit frequency functions and then multiply those with our feature maps in the Fourier domain and with this
We can now use the learned filters to analyze these. And first of all, we introduce a new metric called kernel mass ratio, which gives us the kernel mass with respect to the full mass of the kernel. And with this, we can then get a feeling how large these kernels actually are. So, for example, this would be 11 by 11.
This would be 21 by 21, and this would be 41 by 41. And with this density plot, we already see that for layer 2 in a ResNet, almost all or 60% of the kernels lie within a kernel size of 9 by 9. And this is also true for most of the layers. However, of course, there are kernels that are much larger.
also smaller. So then let's look at the actual kernels and we visualize them with a PCA analysis and as you see you see not that much here. That's why we zoomed in into 9x9 as we have seen 9x9 seems to be a good size. And as you can see the kernels are well localized and are
Not as large as they could be, however, they are definitely larger than the standard 3x3 kernels.
Now you could ask, okay, but are those networks comparable? Yes, they are. So we achieve accuracy on par with the baseline without hyperparameter tuning and the number of parameters is kept similar, whereas for the rest architectures we even could have less parameters. And last but not least, our NIF is quite efficient. So if you consider spatial convolution,
with a 3x3 kernel it's in n squared which is fine however if you would look for kernels that are as large as our feature maps that would result in runtime n cubed which is not feasible whereas our nif is in n squared log n because of the point-wise multiplication and those nif can be an efficient way for large kernel learning
So some take -home messages: the current kernel sizes that we employ are too small. However, if the network can learn an aperture size, it prefers to learn well-localized and not too large kernels. And last not but least, our NF can be an efficient implementation for large convolution. Thank you for your attention and if you have any questions, I'm happy to answer your question.
our questions and our poster. Thank you!
