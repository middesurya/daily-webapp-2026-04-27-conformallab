# Build Report — ConformalLab
**Date:** 2026-04-27
**Builder:** Claude Code (Autonomous Scheduled Task)

## Idea Selection

### Discovery Process
Searched X/Twitter, Hacker News, Product Hunt, GitHub Trending, MIT Technology Review, and ScienceDaily for April 2026 AI trends. Key findings:
- Trustworthy AI / AI safety is the dominant Bay Area theme
- Conformal prediction featured in Springer's "Conformal Prediction and Trustworthy AI" (2026)
- ACM Computing Surveys published "Conformal Prediction: A Data Perspective" (2026)
- Federated conformal prediction paper at ICLR 2026 workshop
- MIT Technology Review's "10 Things That Matter in AI" includes mechanistic interpretability and deployment reliability

### Existing Portfolio Analysis
Reviewed 50+ repos at github.com/middesurya. Existing scientific labs cover:
- Neural network internals (superposition, grokking, Hopfield, MoE, speculative decoding)
- Physics simulations (PINNs, chaos theory, morphogenesis, crystals)
- Mathematical ML (flow matching, topological data analysis, free energy principle)
- Reasoning (test-time compute, neuro-symbolic)
- Quantum (QEC)

**Gap identified:** No project on uncertainty quantification, conformal prediction, or statistical guarantees for ML — despite this being THE hot topic in trustworthy AI deployment.

### Scoring
| Criterion       | Weight | Score |
|-----------------|--------|-------|
| Novelty         | 3x     | 9/10  |
| Feasibility     | 3x     | 8/10  |
| Wow Factor      | 2x     | 8/10  |
| Learning Value  | 2x     | 9/10  |
| Utility         | 1x     | 9/10  |
| **Total**       |        | **94/110** |

## Technical Decisions

- **Single-file HTML**: Zero dependencies, ~66KB, runs anywhere
- **Canvas rendering**: Full control over scientific visualizations
- **In-browser polynomial fitting**: Gaussian elimination for least-squares
- **Local weighted regression**: Bandwidth-based kernel for CQR quantile estimation
- **Monte Carlo engine**: Up to 5000 independent trials for coverage verification

## Modules Built

1. **Split Conformal**: Polynomial regression + nonconformity scores + prediction bands
2. **Adaptive CI (ACI)**: Online α-adaptation under 4 drift types (sudden, gradual, periodic, expanding)
3. **Classification Sets**: Distance-based softmax + THR/APS methods + decision region heatmap
4. **Coverage Guarantees**: Monte Carlo verification + coverage-vs-calibration-size analysis
5. **CQR**: Quantile regression with local variance estimation, side-by-side comparison with standard CP
6. **Mondrian CP**: Group-conditional calibration with fairness-oriented coverage gap analysis

## Deployment
- **GitHub:** https://github.com/middesurya/daily-webapp-2026-04-27-conformallab
- **Live:** https://conformallab.vercel.app
- **Topics:** daily-webapp, ai-built, claude-code, conformal-prediction, uncertainty-quantification, distribution-free

## Lessons Learned
1. `**` exponentiation with unary minus requires parenthesization: use `Math.pow()` instead
2. Canvas-based scientific visualization gives much more control than D3 for this use case
3. Polynomial fitting via normal equations works well up to degree ~7 before numerical issues
4. Monte Carlo coverage verification is computationally intensive — needed to batch and limit iterations
