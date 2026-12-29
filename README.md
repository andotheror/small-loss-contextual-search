# Small-Loss Contextual Search with One Bit of Feedback

[Paper](main.pdf) | [Paper page](https://mltheory.dev/p/small-loss-contextual-search.html) | [DOI](https://doi.org/10.5281/zenodo.25760116)

How much absolute regret is unavoidable if a learner sees only whether each outcome was above or below its prediction?

Consider absolutely continuous predictors on the unit interval whose derivatives have L^q norm at most one. For fixed q > 1 and comparator loss at most B in T rounds, the minimax absolute regret has order √log(eT) + √B log^(1/4)(eT/(1+B)). The dependence on q is also determined as q approaches one, and a deterministic polynomial-time learner adapts to both q and B without observing the size of its errors. The lower bound permits full feedback. For Lipschitz functions of d variables, the rate depends on comparator loss in the plane but stays of order T^(1−1/d) for d > 2.

Keywords: contextual search, binary feedback, small-loss regret, adversarial comparisons, Lipschitz prediction, Sobolev classes
