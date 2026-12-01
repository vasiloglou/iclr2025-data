# Poster 29919

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/29919

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

This is a short presentation of continuous exposure learning for low-light image enhancement using neural ODEs, aka CLOUD, and the presenter is Dan Kim. This is a task that enhancing images captured in a low-light conditions to well exposed images, and in this method we provide unsupervised method for low -light image enhancement based on curve adjustment method.
To simply tell the background, we can start from gamma correction, as all know, this is a method applying same gamma curve to all pixel, therefore overall exposure enhancement is possible, but it cannot consider exposure enhancement locally. Therefore, pixel-wise curve adjustment methods are proposed with an iterative way.
It can make higher order curves for enhancing low-light images while successfully preserving details of images. However, this is trained by zero-reference loss functions. Therefore, optimal way to iteratively enhancing images is required, but in previous methods there are limitations that update process is conducted in discrete space and cannot guarantee convergence of the optimization.
Our proposing method solves these problems by changing discrete space update process to continuous space update process via neural ODE. And by doing so, we can find input specific higher order curves until convergence. Iterative update formulation can be written as follows.
And to reformulate it to ODE, which is ordinary differential equation, we can convert a discrete variable n to continuous variable t and can represent conventional formula as i t plus 1 equal i t plus f theta. Therefore, furthermore, for very small t, f theta can be interpreted as differential of image i in state t.
Then we can consider it as integral equation and can be solved by conventional ODE solvers as Euler, RK4 or Doppler 5 as other neural ODE problems. These formulas of integral equation and ODE solver can be represented as given figure.
Specifically, we not only propose reformulation of curve adjustment method, but also design network for it too. The network is composed of noise removal module G and curve parameter estimation module H.
Noise remover module provides clean IT which is tilted IT for curve parameter estimation module and curve parameter estimation module estimates appropriate curve map of each state from it. And at equation 1 in here, we use
We use IT not tilde IT to prevent detail losses. Therefore, tilde IT only used for estimating curve parameter map for curve parameter estimation model.
Process the final output I_T. For the final output I_T, we apply noise removal module G to denoise the final output. And also, because our model is based on OD formulation, we can easily control exposure level in continuous space by changing the value of capital T.
We applied conventional zero reference losses for low-light image enhancement and also used additional zero reference noise removal loss, which is from zero shot noise to noise paper for noise removal module.
For experiments, our method shows promising results compared to existing unsupervised outlet image enhancement methods in quantitative and qualitative way. And also, our paper shows effectiveness of continuous space and effectiveness of modules too.
To sum up, our method is the first approach to formulate the higher-order curve estimation problem as a neural ODE problem, and by doing so, we could specifically enhance the unsupervised low-light image enhancement results. If you have any questions, you can send email to here, or you can find codes from our GitHub. Thank you for listening.
Our presentation
