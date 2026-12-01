# Poster 27977

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/27977

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

This is a joint paper with Christopher Hone and Maximilian Merkert and the meta question we address in this paper is whether high depth implies high expressive power. So by depth we mean the number of hidden layers and we restrict our attention to ReLU networks, so the networks with the activation function being the ReLU activation function which is the maximum of zero and the input variable t.
So we address exact representation which can be motivated by quantization and versions of which one uses the domains with exact arithmetic.
So, since the relu function is a continuous piecewise linear function, it is not hard to show that employing this function one gets a network that represents also a continuous piecewise linear function. So every relu network represents a continuous piecewise linear function. And fundamental theorem of Aurora et al. from 2018 states that for relu networks
depth logarithm binary logarithm of n plus one rounded up is enough to represent any continuous piece of linear function in n variables and the main conjecture that we are going to like we discuss in our paper is the following one it states roughly speaking that all the way up to this logarithmic value there is an increase like there is a raise in the expressive power
So for each depth value K from one to the this value there exist functions in n variables representable with depth K but not with depth K minus one. And this
Conjecture can be formulated equivalently, and this is the conjecture of Hattridge et al. from 2021, an equivalent one, and it specifies more precisely the function that falls into the gap if the main conjecture is true. And that's the n-variate rectifier, where n, the number of variables, is the power of two, right, two to the t, right, and this function, the n-variate.
great magnet rectifier falls into the gap between depth t plus one and depth t so this conjecture has been studied in the case with the restriction on the domain of the weights and it has been confirmed by Hazy et al in 2023 in the case of the
networks that have weights which are integer values and we go on and pass from the study of integer weights to the study of rational weights
And more particularly, specifically we consider weights which are inner refraction. So you can consider floating point numbers in any base, not only in base 2 and 10, but in any base, but of course the most important bases are 2 and 10. And the floating point numbers that have finitely many places are called inner refractions, right? Like with respect to the base capital N.
And the main result is about representing this invariant rectifier maximum of zero, x1 and xn and the lower bound on the depth that is necessary to represent in the invariant rectifier if you're working with weights that are
And a refraction with respect to the capital N. And the lower bound is that the depth is at least the log to the base P of N plus 1 rounded up, where P is just any number that is prime and doesn't divide the capital N, the base of your number system. And there are two consequences to this. Like if you use the prime number theory, you have the depth.
depth bound of order log of the little n of log of the input number divided by the log log of the base that's one bind that you have and if you are specifically interested in decimal weights then you can choose your prime p to be three because three doesn't divide ten
And you get the bound where you use log to the base 3 instead of the log to the base 2 as in the conjecture, so that's very close to the conjecture bound.
