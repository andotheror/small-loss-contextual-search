# Small-Loss Contextual Search with One Bit of Feedback

[Paper](main.pdf) | [Paper page](https://mltheory.dev/p/small-loss-contextual-search.html) | [DOI](https://doi.org/10.5281/zenodo.25760116) | [alphaXiv](https://www.alphaxiv.org/abs/2701.small-loss-contextual-search-feedback)

A learner predicts a number and observes only whether the outcome was higher or lower. For absolutely continuous predictors on the unit interval with derivative of $L^q$ norm at most one, we determine minimax absolute regret jointly in the horizon $T$, comparator loss $B$ and $q>1$. Write $A=1+1/(q-1)$ and $G(u)=A+\sqrt{Au}$. The rate, capped at $T$, is $G(\log(eT))+\sqrt{B\,G(\log(eT/(1+B)))}.$ One deterministic polynomial-time learner adapts to both $q$ and $B$ without observing its losses. The lower bound allows full feedback. The same law holds under an entropy constraint on the derivative. Our proof encodes a function by refining intervals where linear interpolation fails and charges the costs across all resolutions to a single energy estimate. For Lipschitz predictors on the square the rate is $\sqrt{T(1+\log(1+B/\sqrt T))}$. In higher dimensions $d>2$ it remains $T^{1-1/d}$ throughout.

Research question: Can a learner adapt to the best comparator’s loss while seeing only the sign of each prediction error? For the smoothness classes studied here, one algorithm adapts without observing the magnitude of any error.

Keywords: contextual search, binary feedback, small-loss regret, adversarial comparisons, Lipschitz prediction, Sobolev classes
