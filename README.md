# Small-Loss Contextual Search with One Bit of Feedback

[Paper](main.pdf) | [Paper page](https://mltheory.dev/p/small-loss-contextual-search.html) | [DOI](https://doi.org/10.5281/zenodo.25741273)

How much absolute regret is unavoidable if a learner sees only whether each outcome was above or below its prediction?

For functions on an interval with derivative bounded in L^q for q > 1, the minimax rate over T rounds with comparator loss at most B is of order √log(eT) + √B log^(1/4)(eT/(1+B)). A deterministic learner adapts to B without observing the magnitude of its errors. The matching lower bound permits full feedback. In one-dimensional Lipschitz contextual search with up to C false comparisons, the optimal total error is of order C + √log(eT). The analysis also determines how the dependence on comparator loss changes for Lipschitz classes in higher dimensions.

Keywords: contextual search, binary feedback, small-loss regret, adversarial comparisons, Lipschitz prediction, Sobolev classes
