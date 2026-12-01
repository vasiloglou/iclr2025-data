# Poster 29046

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/29046

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Well, which we call NINO, is based on two main components. First is weight-node-caster networks. WNs are some kind of meta-networks which are used to predict parameters of other networks. So it's kind of hyper-networks, but they are trained a little bit different. They are trained in a supervised way.
Using the parameter difference like L2 or L1 between the ground truth parameters which are obtained by training with SGD or ADAM and the parameters predicted by the WNN. So the WNN takes only the parameters as input, the history of past parameters, few epochs in the past for example.
We try to predict the future parameters, say, a parameter at epoch 10 given the parameters of first 5 epochs. And since we know the parameters, we can obtain the parameters at epoch 10 by training with SGD, we can use the supervised loss to train the WNF.
Now, once it's trained, it can be reused on any other task, any other network, because it simply takes a single parameter value. So it doesn't really care about the structure of the neural networks, it takes each parameter on its own and makes a prediction for a single parameter. Of course it can do it in parallel for all the parameters, there is no interaction.
that the WN captures between the parameters explicitly right so you can use it at any task to improve to speed up optimization as I shown the right in the example so for most of the steps you would use atom as usually but once in a while for example every thousand steps you would use the WN
to predict future parameters given the past parameters. So no gradients are needed for this particular step. And the second component of our work is neural graphs. So neural graphs, we use them to to resolve this issue of W_n as that they as I said they take on the single parameter as input.
And neural graphs can model the interaction between the parameters in a model by constructing a graph where neurons respond to nodes and the weights between neurons correspond to the edges. Neural graphs model not only interaction between the parameters of a neural net, but also it models the neuron permutation symmetry, which is a very important.
properties so that we can permute neurons in a model without changing the function. We can also permute the same way our nodes in a graph without changing the graph structure. So in our work we further improve these neural graphs with transformers and even so it's even possible to build those graphs.
for modern architectures like Lama 3 and model their permutation symmetry accurately as we show in the paper. And to achieve strong speedups, so in our setup we use as in WN we use Atom for most of the steps, but once every thousand steps we apply the Nino model.
or the WNN model or line fit as the baselines, right? And the numbers here are the percentage of speed-up compared to atom optimization. And 50% means that we basically reduce by half number of steps required to achieve the same performance as with atom.
And it generalizes our model can be applied even to new tasks and new architectures, since the neural graphs are very flexible tool. They can model any graph, and the model doesn't need to be changed. The neural model can stay the same.
