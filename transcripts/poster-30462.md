# Poster 30462

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/30462

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello, my name is Sung Kim. In this talk, I will present our work on dynamic assortment selection and pricing via sensor -preference feedback, which is a joint work with Minano. In our setting at each round, a seller offers a set of products as T, each with an associated price P.T. A buyer then views this assortment. If a product's price exceeds the buyer's valuation V,
They do not consider it for purchase, and this is what referred to as ownership. Among the remaining affordable products, the buyer chooses at most one according to their preferences. Motivating examples include e-commerce platforms where sellers must dynamically decide which products to offer and what prices to set.
To model this behavior, we introduce a novel censored multinomial logistic choice model. The probability of selecting an item i from the offer set ST follows equation 1. In this model, any product priced above the user's latent valuation V is censored and excluded from consideration. The selection probability increases with higher valuation V and lower prices P.
Modulated by a price and stevia parameter alpha. The expected revenue from an item is the product of its price and its selection probability. The avoider expected revenue is the sum over the offered set and our goal is to design a policy that maximize community revenue over time horizon t.
Here is a summary of contributions. We propose a new framework for dynamic multi-product selection and pricing, incorporating norm sensor version of the multi-luminal logic model. We introduce an LCP-based pricing strategy that encourages exploration by lowering prices, reducing censorship, and facilitating preference learning.
We developed two algorithms that combined LCB pricing with UCB or Thompson's sampling for a certain selections, achieving regret bounds of scarcity, respectively. We validated our algorithms on aesthetic datasets showing superior performance over existing methods. This is end of my presentation. Thank you for listening.
