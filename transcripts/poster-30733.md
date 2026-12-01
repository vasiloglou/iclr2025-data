# Poster 30733

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/30733

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hi, I am the presenter, Yuan Yuanlong from School of Data Science, Fudan University. And I am going to introduce our work FRAC prior improving video diffusion models with frequency filtering Gaussian noise.
At first, I'm going to introduce the noise priors of video diffusion models. Noise priors proposed by PewIco establish temporal correlations across frames. However, they require extensive training and cannot be applied to other pre-trained video diffusion models directly. If we use these noise priors to some other video diffusion models, the results will be will crash.
The other well -known noise prior in video diffusion models is frame edge. It uses classical frequency filtering on the large priors to enhance the temporal consistency, but the generative videos suffer from excessive smoothness, limited motion dynamics, and a lack of details.
To address these limitations, we propose our method, FRAC prior. The framework consists of three stages: sampling process, diffusion process and noise refinement. As for the sampling process, we use D_D_I_M_ sampling. For the diffusion process, we just diffuse the latent with the elation noise epsilon and turn it into intermediate time step.
and this will cause partial sampling. Actually it will not affect the overall quality. It can save much time as it reduces d noise steps. The core of our method is noise refinement. Will we design a level filter frequency filtering for the Gaussian noise?
At first, we just a prepay of two sets of noise. One set is to convey no frequency information and the other is to provide high frequency details. Then, in the frequency filtering step, we just map the noise to the frequency domain and then perform frequency filtering.
The most difference of our method from the classical frequency method is that the high-pass filter in our method is defined as one minus m squared times square root rather than just one minus m. And this modification can enrich high-frequency features.
And the third step, which is the last step, we just map the frequency features back into the latent space and find the new lowest prior. And in our paper, we just conduct theoretical analysis. So first, we need make an important assumption. After the diffusion process, Z lowest follows a standard Gaussian distribution.
Besides that, we explore the properties of the DFTE matrix. We just note A and B as the app report and image report respectively, and it holds that AB equals BA equals zero matrix, and A squared plus B squared equals M identity matrix.
Consider refraining height and width dimensions, we can infer the distribution of radiant noise prior in our method. Then we can acquire theoretical results. Under the condition of the thin low-pass filter M, we can derive that the covariance error of our method is smaller than radiant.
And besides we conduct numerical results. As we can see in this table, the covariance arrow of our covariance of our method to the identity matrix is quite close to zero. And actually it can be considered as zero.
And that means the covariance of our loss prior is almost identity matrix. And in the experiments, the results show that our method achieved the highest scores in quality, thematic and total video qualities. And besides that, the inference time of our method is
less than 3 edit, and that shows the superiority of our method. At the follow we just to show some quality comparisons our method against 3 edit and raw Gaussian noise, and this demo shows that our method can generate better
It can generate videos with better colleges. Since that is all, and the QR code is our project page. Thanks.
