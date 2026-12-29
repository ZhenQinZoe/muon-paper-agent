# Daily Muon Paper Digest

## Top Highlights

1. Training-Loss Guarantees for Muon with Finite-Step Newton--Schulz Orthogonalization
Authors: Amartya Roy, Souvik Chakraborty
Link: http://arxiv.org/abs/2610.03306v2
Category: Muon Core
Paper type: Theory + Experiment
Relevance score: 19.5
Abstract: Existing convergence analyses of Muon either assume exact orthogonalization or analyze classical Newton--Schulz polynomials, and guarantee only stationarity, so it is unresolved what Muon's five tuned Newton--Schulz steps preserve and whether that suffices to reach a prescribed neural-network training loss. We establish a finite-time training guarantee that accounts for both momentum accumulation before orthogonalization and the tuned finite-step update. For full-batch training of a sufficiently wide two-layer ReLU network with fixed random output weights and a positive-definite limiting neural tangent kernel, we prove that Muon reaches any target empirical squared loss $\varepsilon>0$ with high probability over initialization. For every momentum parameter $μ\in[0,1)$, a target-dependent constant learning rate proportional to $(1-μ)\sqrt{\varepsilon}$ yields a hitting-time bound of $O((1-μ)^{-1}\varepsilon^{-1/2})$, with other problem parameters fixed. The sufficient width is independent of both target accuracy and momentum. The analysis shows that the tuned Newton--Schulz map preserves alignment with the momentum buffer while bounding the update's spectral norm. Control of gradient variation near initialization transfers this alignment to the current gradient, ensuring descent until the target is reached without requiring exact orthogonalization. Numerical experiments support these mechanisms at widths below the sufficient theoretical threshold: gradient-update alignment remains above the analytical reference, and all 30 runs across six widths and five student initializations on a fixed teacher-student dataset reach the target loss while maintaining kernel positivity.

2. HOLON: Holographic Fast-Weight Relativistic Optimization for Transformer and Post-Transformer Language Models
Authors: Shubham Barmase
Link: http://arxiv.org/abs/2612.42618v1
Category: Muon Core
Paper type: Experiment
Relevance score: 18.0
Abstract: Orthogonalized matrix optimizers such as Muon have recently displaced AdamW as the frontier choice for language model pretraining, yet they suffer from three structural limitations: an $O(m^3)$ Newton-Schulz scaling bottleneck on CPU and wide matrices, sensitivity to non-uniform layer curvature in post-Transformer architectures, and a fixed isotropic step geometry that ignores local curvature and uphill energy dissipation. We introduce HOLON (Holographic Fast-Weight Relativistic Optimizer), a single-file, zero-dependency PyTorch optimizer unifying Relativistic Hamiltonian Mechanics, Factored Fast-Weight Second-Order Preconditioning, Zero-Sync TensorCore Polar Projection (12 GEMMs vs. Muon's 15), Soft Hamiltonian Lyapunov Cautious Gating, and Per-Layer Hypergradient Auto-LR (in HOLON-Omega). On CPU, HOLON's Online-Tucker $O(mnr)$ mode eliminates Muon's $O(m^3)$ wall with up to 108.45x kernel speedup at (2048, 2048) and 6.24x end-to-end speedup on a $d=1024$ Transformer block. On real FineWeb-Edu pretraining (Tesla T4, fp16), HOLON: (1) beats Muon and AdamW at 10M scale (65.5M tokens, 1,000 steps), reaching 1.5429 BPB / 96.0 PPL vs. Muon 1.5514 BPB / 98.4 PPL (-2.4 PPL) and AdamW 1.6621 BPB / 136.6 PPL (-40.6 PPL), while using 891 MB less peak VRAM than Muon; (2) matches Muon's perplexity while running faster at 99M scale (19.7M tokens, 300 steps), achieving 1.6284 BPB / 123.6 PPL at 29.6k tok/s (666.4s) vs. Muon 1.6245 BPB / 122.2 PPL at 29.4k tok/s (670.4s) and outperforming AdamW (239.5 PPL) by -115.9 PPL; and (3) dominates NorMuon on 100% attention-free post-Transformers (QUARTZ-10M, 32.8M tokens), where HOLON-Omega achieves 1.6741 BPB / 170.8 PPL vs. NorMuon 1.7299 BPB / 202.7 PPL (-31.9 PPL / -0.0558 BPB), with monotonic zero-shot 4x context extrapolation (170.8 -> 155.3 PPL). Code: https://github.com/shu195/holon-optimizer

3. AcceleGrad#: Adaptive Geometry-Aware Acceleration
Authors: Hanka Goralija, Francesco Tonin, Kimon Antonakopoulos, Alp Yurtsever, Volkan Cevher
Link: http://arxiv.org/abs/2612.45328v1
Category: Muon-Adjacent Theory
Paper type: Theory
Relevance score: 9.5
Abstract: Modern neural-network optimizers occupy a three-way design space: online adaptivity, architecture-aware geometry, and acceleration. We introduce AcceleGrad#, an accelerated linear-coupling template that couples an adaptive anchor with a norm-induced sharp, mirror, or linear-minimization geometry branch. The scalar-anchor specialization recovers the accelerated $O(1/K^2)$ rate for smooth convex objectives, while the diagonal-AdaGrad clipped-LMO training variant admits local $μ$-Kurdyka-Lojasiewicz certificates: a generic conservative $O(K^{-1/4})$ rate and, in a SCION cross-entropy regime, a $O(K^{-1/3})$ last-iterate rate to a self-bounded mini-batch noise level. On image classification and language modeling, the training variant improves over Euclidean AcceleGrad and remains competitive with recent non-Euclidean optimizers. Using stochastic gradients directly in spectral oracles also reduces polar-computation time and optimizer overhead in practice.

4. RL Can Be Unscrambled: LLM Checkpoints Show What Was Really Rewarded
Authors: Ely Sheikh
Link: http://arxiv.org/abs/2612.45376v1
Category: Not Relevant
Paper type: Unclear
Relevance score: 11.5
Abstract: Developers say what their language models were rewarded for, and outsiders have to take it on trust; even the log can be lost, incomplete or wrong. Copies saved during reinforcement learning hold a second record, and it can be unscrambled. Between two copies, training mixes thousands of responses into one weight change. Each trained response pushes its words up if it scored above average and down if below, so we can separate them again and see what was really rewarded. The clearest case: we trained four 30B models on one log claiming twelve penalties and really applied all of them, none, or half. The log cannot tell them apart; the weights got every claim right, 48 of 48. The check held on 8B math full fine-tuning across AdamW, Hybrid Muon, averaged checkpoints and PPO, and broke when Pure Muon updated the output matrix directly. In public runs, weights gave away all 479 hidden steps and, read blind, named the rewarded response in 94% of pairs (against chance on an imitation model). In a sealed test on an unopened 120B run, weights exposed 194 of 200 falsified logs when told where to look, a text judge tuned afterwards exposed 192, and a 25 kB one-bit digest keeping weights private still exposed 193. Without a hint the 120B search failed, yet on twelve online runs a separate language model reading weight residuals separated hidden behavioral rules from clean runs and stated three of six in plain English with no clean false alarms. With LoRA, missing steps do not show, yet rewards do, from a midpoint copy or one pass over the log. Weights can contradict a log, not prove it.

5. Incoherent Feedback: Eliminating Massive Activations at Softmax Boundaries
Authors: Peng Xu, Jiacheng Sun
Link: http://arxiv.org/abs/2612.31016v2
Category: Not Relevant
Paper type: Theory + Experiment
Relevance score: 11.0
Abstract: Muon preserves rotational symmetry across Transformer trunk weights, yet deep residual layers still concentrate activation energy onto one coordinate. Tracing these massive activations reveals a boundary mismatch where per-token normalization leaves a nonzero cross-token mean entering the LM head on AdamW. Calibrating skewed token frequencies under softmax loss drives a rank-1 common-mode gradient along this shared mean. Coordinate-wise AdamW concentrates this gradient onto individual axes faster than biases absorb and feeds spikes into deep layers. Because vocabulary calibration relies on this shared mean, zeroing it degrades language modeling. We instead introduce HadaSmooth, a fixed Hadamard rotation before the output head that extends symmetrically to tied embeddings, scatters return gradients uniformly across residual axes, and folds offline into weights. Up to 9B MoE pretraining, HadaSmooth cuts late-layer channel concentration by $54\times$ and lifts low-bit quantized accuracy by up to $8.5$ pp at zero inference cost. Pointwise shift invariance further explains why unrotated causal attention keys self-cancel common-mode gradients unlike rotary projections or Sigmoid routers, and yields foldable mean centering that eliminates Softmax MoE dead experts. We release code, evaluation scripts, and pretrained checkpoints at https://github.com/BellXP/IncoherentFeedback.

## Additional Papers

6. Reduced DM-RS Overhead in 6G NTNs with EP2D Channel Prediction | Not Relevant | Theory + Experiment | Score: 7.5 | http://arxiv.org/abs/2612.44678v1
7. Topological Precariousness Index: Identifying Structurally Fragile Architectures at Design Time Using May-Wigner Stability Theory | Not Relevant | Theory + Experiment | Score: 6.5 | http://arxiv.org/abs/2612.45235v1
8. WanDrive: Factorized Conditioning for Multi-View Driving Video Generation | Not Relevant | Unclear | Score: 6.5 | http://arxiv.org/abs/2612.44723v1
9. Native Spatio-temporal 4D Variational AutoEncoder | Not Relevant | Unclear | Score: 6.5 | http://arxiv.org/abs/2612.44283v1
10. FlaxSpeaker: An Open-Source Speaker Verification Framework in JAX and Flax | Not Relevant | Unclear | Score: 6.0 | http://arxiv.org/abs/2612.45261v1
