# Daily Muon Paper Digest

## Top Highlights

1. On Learning Rates and Convergence of Muon via Integral Quadratic Constraints
Authors: Mohit Sinha
Link: http://arxiv.org/abs/2612.21726v1
Category: Muon Core
Paper type: Theory + Experiment
Relevance score: 17.0
Abstract: How large a step can Muon take when training a neural network? We study two variants with Nesterov momentum ($0 < β< 1$) and five Newton-Schulz iterations per update. For losses bounded below with $L$-Lipschitz gradients, we bound the largest interval of constant learning rates for which the gradient tends to zero from every starting point with zero initial momentum. Accounting for the normalization before the Newton-Schulz iterations strictly enlarges the interval guaranteed by a sector bound. Yet for $β$ close to one, the iterates can approach a regular polygonal orbit even at rates below the threshold for local exponential stability on a quadratic of curvature $L$. At that threshold, we use an integral quadratic constraint (IQC) on successive gradients to prove local convergence for convex losses in this class that attain their minimum and satisfy the Polyak-Lojasiewicz inequality. After $k$ Muon updates, the loss gap is $O(k^{-2})$, and a scalar example attains this order. In a transformer, rescaling the query and key matrices can rule out a global Lipschitz bound on the gradient. How then should we choose the learning rate? Our line search uses the loss and gradient at both ends of a trial step to enforce an IQC that tracks how the gradient change affects the error in the moving average. If the loss is bounded below and its gradient is locally Lipschitz, the smallest gradient norm seen so far tends to zero and every finite accumulation point is stationary, even if the iterates are unbounded. For one bilinear classifier, every sufficiently small constant rate admits initial weights from which the gradient stays away from zero. From the same weights, however, the line search drives the loss to its infimum when each step is tested separately. To assess the cost of the search, we count the extra gradient evaluations in full-batch training of a small transformer.

2. Shaping Gradient Feedback through Parameter Interventions for Language Model Pretraining
Authors: Hanzhen Zhao, Anji Liu, Pan Zhou, Shuicheng Yan
Link: http://arxiv.org/abs/2612.20176v1
Category: Muon-Adjacent Theory+Experiments
Paper type: Theory + Experiment
Relevance score: 14.0
Abstract: Language model pretraining requires learning predictive relationships beyond those already represented by the current parameters. We study how parameter geometry affects the corrective signals returned by subsequent batches. We introduce LIFT, an adaptive parameter intervention that couples spectral redistribution with bounded radial compensation after a base optimizer step. In a streaming model with two independently trained matrices and correlated inputs, we show that small interventions strengthen the next gradient's corrective projection per unit remaining error when covariance interference is controlled. This gain leads to a larger fractional error reduction after a joint SGD step on the next batch. Our analysis retains the change in the residual and the variability of the batch gradient. Moreover, it permits different recovery errors across responses. An initially zero response can benefit from the next update even when the intervention leaves its current prediction unchanged. We also establish immediate prediction benefits and compare finite sample test risk under a stable fitting map. In six C4 pretraining comparisons, LIFT lowers training and validation loss with Muon as the common base optimizer. The models include five dense configurations from 130M to 1.3B parameters and a MoE with 3.65B total and 1.10B active parameters per token.

3. The Nature of Optimization in Deep Learning
Authors: Yiheng Zhang, Kaiyan Zhao, Yiming Wang, Leong Hou U
Link: http://arxiv.org/abs/2612.12284v5
Category: Muon-Adjacent Theory
Paper type: Theory
Relevance score: 9.0
Abstract: Consider a setting that isolates optimization dynamics from generalization and data distribution shifts. Classical optimization theory treats training as a local convergence problem near a stationary minimum. In this work, we argue and demonstrate that a defining regime of deep learning optimization is instead stability-constrained traversal: preserving net progress along a hidden, persistent descent path buried inside violent transverse canyon oscillations under a strict step budget. We formalize this principle as Output-Space Descent Shaping, seeking parameter updates that maximize a relative descent floor ($Z_{\mathrm{YH},φ}$) across all identifiable output directions. This formulation directly resolves the mechanism of Muon: under isotropic inputs at zero signal scale and identical step budgets, exact Muon emerges as the unique optimum, delivering a quantifiable descent speedup over normalized SGD even when the persistent downhill direction is unaligned with any singular axis and the singular basis rotates at every step. Lifting the isotropic-input assumption leads to a Sylvester equation whose unique solution defines a new optimizer family, YHO, unifying normalized SGD and exact Muon as its isotropic endpoints. YHO uses the input second moment to measure the RMS output motion induced by a weight step and to set the shared descent template. On a nonconvex 64-layer chain plateau, one frozen direction lowers actual loss at all 500 subsequent probe states at the original step size. In long matched continuations, the net-displacement lead from the shared checkpoint precedes the loss crossover. Our practical approximation, Fast YHO, lowers tail training loss at seven matched 1.34B checkpoints and leads Muon in every trailing 500-update window from step 1,747 onward in 4B training from initialization.

4. One Learning Rate, Many Positional Steps: Position-Aware RoPE Preconditioning
Authors: Hanzhen Zhao, Zhisheng Tao, Zhaochen Yu, Liqun Cao, Ah-Hwee Tan, Anji Liu
Link: http://arxiv.org/abs/2612.20186v1
Category: Muon-Adjacent Theory+Experiments
Paper type: Theory + Experiment
Relevance score: 8.5
Abstract: Rotary positional embeddings (RoPE) assign different frequencies to two-dimensional query/key pairs, yet standard optimizers ignore this structure. We identify a potential RoPE-induced learning-rate mismatch: the same parameter-space turn can induce different positional steps across pairs, with sensitive pairs potentially limiting the stable global learning rate. We derive an analytic sensitivity for each pair and show that the same frequency-dependent structure appears in a RoPE-specific component of the local generalized Gauss--Newton geometry. Based on this, we propose Position-Aware Preconditioning (PA), which preserves the scale-changing part of a base-optimizer update and recalibrates only its turning part using RoPE information. PA requires no extra forward/backward pass or per-parameter optimizer state and retains first-order convergence guarantees for its gradient specialization. On C4 pretraining with 130M- and 350M-parameter LLaMA-style models, PA improves AdamW and Muon, reaching baseline training-loss levels with 13--27\% fewer optimizer updates.

5. Orthogonal Looped Transformer
Authors: Zijie Yu, Teng Long, Yue Song
Link: http://arxiv.org/abs/2612.24410v1
Category: Not Relevant
Paper type: Experiment
Relevance score: 8.0
Abstract: Looped Transformers increase computational depth by reusing the same layers, but inference cost grows with each additional loop. We introduce the Orthogonal Looped Transformer (OLT), which constrains each attention and MLP update to be orthogonal to the hidden state entering that branch. At matched training token budgets, OLT lowers validation perplexity at both 4 and 8 loops across four language model backbones (81M--330M parameters). At 8 loops, it also improves mean five-shot accuracy across 11 downstream tasks on every backbone. With just 4 loops, OLT achieves perplexity comparable to that of the 8-loop baseline while increasing decoding throughput by 65--67\%. Together, these results show that controlling the direction of residual updates can make each loop more effective.

## Additional Papers

6. Small Enough for One Core: Multilingual Streaming TTS with 4.6M Parameters | Not Relevant | Unclear | Score: 7.5 | http://arxiv.org/abs/2612.24460v1
7. Hearing Notes, Missing Melodies: Why Frontier Audio Models Need Relational Pitch Geometry | Not Relevant | Experiment | Score: 7.0 | http://arxiv.org/abs/2612.25128v1
8. NeoGFM: A Prior-Fitted Graph Foundation Model for Node and Link Tasks | Not Relevant | Theory + Experiment | Score: 5.5 | http://arxiv.org/abs/2612.25112v1
9. Tokenizer Choice and the Measured AdamW--SGD Gap in Small Language Models | Not Relevant | Theory | Score: 5.5 | http://arxiv.org/abs/2612.25092v1
10. Estimating LLM Serving Latency Near and Beyond the Training Data | Not Relevant | Theory + Experiment | Score: 5.5 | http://arxiv.org/abs/2612.25078v1
