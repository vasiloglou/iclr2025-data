# Poster 31009

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/31009

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hi, I'm Alex and this is the gist of our MetaBench paper. MetaBench attempts to take the open LLM leaderboards constituted by these six benchmarks.
do something akin to constraint optimization. Namely, we want to reduce the overall size of the benchmarks but try to keep the informativeness of the reduced version as high as possible. In a nutshell, we took item-wise responses
For all of these six benchmarks from more than 5,000 openly available large language models. We then did some light preprocessing and preselection and then we fitted so-called item response models. These model the probability that an item is responded to in a correct manner.
By making it a function of basically two things, namely a latent ability of the LLM and item properties based on these item fits, we can quantify the information landscape spanned by the entire set and then reduce it iteratively by removing redundancy.
Using this, we reduced the overall set of items to roughly 800. In a final step, we also fit additive models, generalized additive models, which are similar to Gaussian process regression, using the data from the remaining items. And by using this, we try to predict the...
normalized score which would have been observed if we kept all items. Here you can see the test performance of the score reconstruction attempts. On the x-axis you see the normalized original score and on the y-axis you see the predicted score.
R_M_S_E stands for root mean square error and R stands for the Spearman rank correlation coefficient. In particular, if we use the normalized score for all the benchmarks together, we see that the R_M_S_E drops below 1 % and the ranks are almost identical.
But to test if the steps that we took to reduce the number of items are actually useful, we also performed random subsampling for equivalent test sizes and again fitted a similar model to predict the original scores. Here you can see the distributions of the root mean square errors and the stars.
corresponds to our performance which basically shows that in each case we outperform each observed test RMSE by a wide margin in most cases so this leaves us with the takeaways first of all the open LLM leaderboard can be compressed to less than 3% of its original volume and by using item response theory and some synergy across the
benchmarks, the accompanying information loss is actually negligible. And perhaps most importantly for you, you can actually use MetaVenture yourself just scanning a QR code. And with this, I thank you for your attention and also a big thank you to my great collaborators Luca, Kostia and Eric.
