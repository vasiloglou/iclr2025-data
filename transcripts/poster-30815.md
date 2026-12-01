# Poster 30815

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/30815

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hi everyone, thanks for coming to our talk on careers for learning so it's a metric combinatorial continuous there are some games. I'm Yu Jiali and this is a joint work with Pan Mengwang and Hepeng Jin, all from College of Villain and married. There are some games are prevalent in various real world domains such as board games and poker.
Puzzle words focus on real structures in battery games or in symmetric games with traditional backgrounds. However, much less exploration has been made towards asymmetric games with combinatorial strategy space, especially that another player or an infinite compact strategy space.
Such asymmetry games has broad implications in the real world, such as petrol game where the attacker manipulates his attractive degrees to targets, influence maximization with uncertain age rates, and the facility location under unknown outer condition effect.
Pretty find this class of games as a two -player is a natural combinatorial continuous zero-sum games, that is, a chess game. Player one's strategy space is combinatorial, the player two is infinite and combat with a continuous utility function. An example of a chess game is a best -patrillion game between a defender and an attacker.
Except for definition, just still exists our primitive thought doesn't exist. Is there any algorithms that can convert to AE? And how to design practical algorithms which can actually implement in the real world?
To address these challenges, our paper offers three contributions. Firstly, we prove the existence of mixed NIE, and secondly we propose two algorithms, CCDO and his approximate version CCDO -REO, which bridge the gap for solving the exact games and implementing in the real world respectively. The convergence, guaranteeing and analysis are both provided. Finally,
We show that the CDREO can converge to an E and perform better empirically than other baselines.
Here is the framework of our algorithms. CCDO and CCDRL substitute mixed and EE exhaustive schemes between a combinatorial player and a continuous adversarial player through interactively computing EE of subgame and adding a new best response to the current subgame until stopping criterion is satisfied. Need to notice that different epsilon determines different convergence status.
And next is our theoretical analysis. The starting existence of AE-AE or exact scheme. The proving idea is approximating AE through the finite game approximation, a more concise method than the fixed point proof. And based on theorem 1, we prove that sensitivity of algorithm can converge to an absolute AE in a finite number of epochs when the epsilon is bigger than zero.
And when option equals zero, every weekly covariance subsequence in the subgame A easy pass can converge to the AEE of the whole game.
This was the NP-hardness of the least combinatorial optimization problems. Finding the exact best response for the combinatorial player is computationally impractical. Hence, we use a more practical approximation version since in the LRO. We prove that this LRO can converge to a finitely support approximate AE in a finite number of iterations.
And even when epsilon equals zero, sensitivity of R0 can also terminate if the nine laws, if the approximant error of the approximant batch is one or prior to has a uniform lower bound.
And finally, we evaluate the CDO -REL3 instances. Empirical results show that, across a various sizes and different noise settings, the combinatorial player trained by CDO-REL obtains better average reward than best baselines and shows greater generalizability on unseen graphs.
