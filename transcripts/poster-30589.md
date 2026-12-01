# Poster 30589

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/30589

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

In this work, we provide a linear Grumov -Warsenstein embedding technique which can project the data to the function space under the Grumov-Warsenstein setting. So first, many real world data can be modeled as probability distribution, for example, the Euclidean data or the manifold data or graphic data.
And the optimal transport is a powerful mathematical tool which can be used to measure the similarity between the two probability distributions.
And one limitation of the classical OT is it requires the two distributions to be defined in the same space. And to address this issue, a new formulation called the grand more correspondence problem has been proposed. So in a new setting, the data in different space are modeled as the metric measures basis, which is defined in this tuple. So axis space DX is the metric and mu is the data, I mean distribution.
The Gromov -Warsensen problem is defined by this formula, and in general, compute this problem requires n to the 7 complexity, which is very high. The n is the data size. So to increase the computation, one technique called linear Gromov-Warsensen embedding has been proposed. So the main idea is
And suppose we have a k different target measures, we choose a reference measure and we solve the GW problem between the reference measure to each target measure and we get a transportation plan. Here the T0i is the amount mapping from source measure to the target measure.
And this function describes the displacement from the source domain to the target domain. And this is called a linear GW embedding. And given two such embedding, we compute the L2 norm.
We call this norm distance as linear JW distance and we use this to approximate the classical JW distance. So the advantage is to conduct the embedding you need n to the 7, I mean you run the Frank -Wolf algorithm, but to pairwise the compute the two measure distance, we only need to compute this L2 norm which then square and it's much cheaper than.
this one so what we did is that we extend this formulation to the partial grow more worth and send setting partial grow more worth and send problem I introduced in another video roughly speaking in a new setting some
Mesh has been transported to match some part of the targeted measure, but some part in the source is not transported.
So in the new setting, the embedding is defined by this tuple. So the first term is the displacement, which is the same to the classical linear GW. And this term is the transported mass in the source domain. And this part is the created mass in a target domain. So by this tuple, we can recover the partial matching process when we compute the source.
the P dW problem between source and target domain and given two such tuples we use this formula and to define distance and we call it linear P dW distance and we use it to approximate the original P dW distance.
First thing, directly we prove the linear PGW is also a regularized metric. And here you can see a realization of the embedding. So when the data is corrupted by noise, the data reconstructed by the embedding do not contain most of the noise data.
And this figure is the MDS visualization for the PZW and linear PZW based on different reference measurements. So you can see when the reference measure is good, their MDS shape are similar. So this demonstrates the linear PZW and PZW have similar properties.
And at here we do the amines classification. So we suppose the testing data digit is rotated and we add random noise. And so we conduct different embedding based on linear T-linear T-W and linear P -W. Because the linear P -W embedding do not incorporate so many noise.
the data so it has a better performance and here we demonstrate the digit interpolation okay so this is a reference and thank you for watching
