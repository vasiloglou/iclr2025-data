# Poster 29404

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/29404

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone, I am Vincenzo Di Vita, a PhD student of University of Virginia and author of Learning to Solve Differential Equation Constraint of Transition Problems. In this talk I will start from the motivations to the problem setting and the associated challenges. Then I will discuss our proposed approach, present quickly experimental setting results and draw the conclusions.
The main motivations behind our work lie in the computational challenges associated to solving this class of problems, which can also be seen as optimal control problems. Typically, classical optimization-based approaches struggle with scalability, efficiency, and also nonlinear components, in some cases the dynamic.
dynamic behaviors of the system are even disregarded. The problem setting we consider is the following where we aim to minimize a cost functional J which is sum of a terminal cost L and a running cost phi subject to system dynamics.
1B and 1C, where we note that there is no dependency from the decision variables or control variables to you from T, the time, the independent variable, and that the control variables affect the initial condition of the state variables through function I. Additionally, there are constrained functions.
G and H on both the decision and state variables.
Here it is our approach which we call differential equation optimization proxy which is a dual network consisting of a learning to optimize model which approximate the decision variables and a neural differential equation model that capture the system dynamics. In our setting the learning to optimize model takes as input as typically in learning to optimize a pipeline that takes as input problem parameters.
such as, for example, load demands in an optimal dispatch problem. The learning to optimize model F approximates the decision variables. These decision variables are input through the function I to the neural differential equation model which estimates these state variables and then both the decision and state variables estimates are used to compute the loss function.
So the learning task becomes finding the parameters omega and theta which minimize the functional Oh. cost J.
Importantly, as the neural differential equation model input are provided by the learning to optimize model, it is useful to initialize this neural differential equation model on a steady state decision so that they can then provide accurate estimate of the state variables. This can be done by leveraging constraint functions G and H.
which provide bound on the control variables which is typical assumption in this setting. Our model is trained adopting a primal dual learning, minimizing a loss function which is a Lagrangian base.
A function consisting of a steady state error and violations of the constraint functions. Our training algorithm consists in iteratively refining the dual and primal as well as state variables.
In one of our experiments we tackle the stability constraint as the optimal power flow problem, where in addition to the classical steady state constraints we also consider the dynamic behaviors of generators which are subject to stability condition on the rotor angle as expressed by 16H.
Our results show that our approach is capable of producing solutions which adhere the generator dynamic constraints while other learning to optimize method produce violations of these constraints, all while producing minimal violations of the state-state constraint functions and in near real time.
To conclude, we presented the differential equation of truidation proxy, another learning to optimize method to solve this class of problems which is trained adopting a primal dual learning method. Future work will focus on extending this idea to a broader class of optimization problems. Thanks for your attention.
