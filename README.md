# ConformalLab — Interactive Conformal Prediction & Distribution-Free Inference Laboratory

An interactive, zero-dependency laboratory for exploring **conformal prediction** — the gold standard for distribution-free uncertainty quantification in machine learning. All computation runs in-browser with no external dependencies.

## 🔬 6 Interactive Modules

### ① Split Conformal Prediction
The foundational algorithm. Split data into training and calibration sets, compute nonconformity scores, and construct prediction intervals with guaranteed marginal coverage. Visualize how the prediction band adapts to different data-generating processes (sinusoidal, quadratic, step functions) with configurable noise levels.

### ② Adaptive Conformal Inference (ACI)
Gibbs & Candès (2021). When data distributions shift over time, standard conformal prediction breaks down. ACI adapts the miscoverage level αₜ online using gradient updates, maintaining long-run coverage under arbitrary distribution shift — including sudden shifts, gradual drift, periodic oscillation, and expanding variance.

### ③ Conformal Classification Sets
For classification, conformal prediction produces **prediction sets** — subsets of labels guaranteed to contain the true class. Compare Simple (THR) vs Adaptive Prediction Set (APS) methods. Visualize how set sizes vary with model confidence: singletons in high-confidence regions, larger sets in ambiguous boundaries.

### ④ Coverage Guarantee Visualizer
The central promise verified empirically. Run thousands of Monte Carlo trials to confirm the finite-sample guarantee: P(Y ∈ Ĉ(X)) ∈ [1−α, 1−α+1/(n+1)]. Explore how calibration set size affects coverage reliability and the tightness of the guarantee.

### ⑤ Conformalized Quantile Regression (CQR)
Romano, Patterson & Candès (2019). CQR combines quantile regression with conformal calibration to produce **locally adaptive** intervals — wider where uncertainty is high, narrower where the model is confident. Compare side-by-side with standard (constant-width) conformal prediction on heteroscedastic data.

### ⑥ Mondrian Conformal Prediction
Addresses the **fairness** dimension of uncertainty quantification. Standard conformal guarantees marginal coverage, but coverage can vary wildly across subgroups. Mondrian CP calibrates separately within each group, guaranteeing group-conditional coverage. Visualize coverage gaps and how Mondrian closes them.

## Key Concepts

- **Distribution-free**: No assumptions on the data distribution
- **Finite-sample guarantee**: Valid coverage for any sample size, no asymptotics
- **Model-agnostic**: Works with any underlying predictive model
- **Exchangeability**: The minimal assumption replacing i.i.d.

## Tech Stack

- Pure HTML + JavaScript (zero dependencies)
- Canvas-based visualization
- All computation in-browser
- ~66KB single file

## References

- Vovk, Gammerman & Shafer (2005). *Algorithmic Learning in a Random World*
- Lei et al. (2018). *Distribution-Free Predictive Inference for Regression*
- Romano, Sesia & Candès (2020). *Classification with Valid and Adaptive Coverage*
- Romano, Patterson & Candès (2019). *Conformalized Quantile Regression*
- Gibbs & Candès (2021). *Adaptive Conformal Inference Under Distribution Shift*
- Angelopoulos & Bates (2021). *A Gentle Introduction to Conformal Prediction*

## License

MIT License — Built with Claude Code
