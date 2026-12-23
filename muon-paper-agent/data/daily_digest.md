# Daily Muon Paper Digest

## Top Highlights

1. Lightspeed: Trustworthy Feedback for Agentic Improvement Loops, Tested on CUDA Kernel Optimization
Authors: Sicheng Zhao
Link: http://arxiv.org/abs/2612.37458v1
Category: Muon-Adjacent Experiments
Paper type: Experiment
Relevance score: 7.0
Abstract: Agentic systems increasingly improve their own outputs, and in some cases their own code, by repeatedly proposing a change, evaluating it automatically, and keeping the better version. Such a loop can be no more reliable than its evaluator, because an optimizer capable of real progress is also capable of shifting its own measurement. We study this problem in CUDA kernel optimization, where the objective is physical, late gains amount to fractions of a percent, and spurious gains leave measurable traces. We present Lightspeed, an agentic kernel optimizer that treats the evaluator as part of the system under design. Lightspeed pins GPU clocks, accepts a change only after an interleaved paired comparison with a 3-sigma test, checks outputs against a float64 reference, restores device state before each reference run, and isolates every agent call in a sandbox. A language model steers a tree search over kernels, and each round targets the workload on which the parent kernel is slowest, with up to three separately judged edits that are recombined by code ownership. We also catalogue ten ways in which feedback was distorted during development, together with the safeguard that each one prompted. On a VAE ResNet block from SOL-ExecBench (20 workloads, RTX 5090), none of 15 comparisons of a kernel with itself was accepted, and searches steered by MCTS, combined with several manual edits, produced a kernel 2.14x faster than the fastest PyTorch implementation we could construct. In a later batch steered by a language model and seeded mostly with published kernels, six-hour searches outperformed the PyTorch reference on all 14 problems, by 4.24x in geometric mean. The search improves kernels rather than itself. We argue that such safeguards are a precondition for systems that do modify themselves, and we identify the experiments needed to test this claim.

2. Beyond the Smoothness-Recall Paradox: Dual-Regime Composable NTK Memory for Long-Context Transformers
Authors: Xiaoyu Li, Chiwun Yang, Penghao Jiang, Zheng Gao, Jiaojiao Jiang
Link: http://arxiv.org/abs/2612.37426v1
Category: Not Relevant
Paper type: Theory
Relevance score: 7.5
Abstract: Compressing long prefix key-value (KV) caches into compact parametric operators promises $O(1)$-memory inference, as recently formulated by NTK-Attention (Liang et al., 2025). However, scaling static Neural Tangent Kernel (NTK) prefix operators to factual retrieval and multi-hop reasoning exposes a fundamental Smoothness---Recall Paradox: a rank-$D_{\mathrm{eff}}$ static operator achieves $1 - O(1/M)$ output cosine similarity on diffuse queries as prefix length $M$ grows, yet incurs an irreducible $Ω((1 - D_{\mathrm{eff}}/M)\mathrm{Var}(V))$ mean-squared error on sharp verbatim lookup, collapsing passkey recall to 0%. Further, under Rotary Position Embeddings (RoPE), token pooling fails to commute with $SO(2)^{d/2}$ rotations, inducing query-position covariate shift and high-frequency Dirichlet kernel cancellation across pooled keys. We resolve these pathologies by deriving Duo-NTK, a training-free, closed-form dual-regime composable memory over the exact partitioned Log-Sum-Exp (LSE) monoid that admits six major KV compression paradigms as boundary degenerations. Minimizing post-prefix reconstruction risk under a fixed memory budget bifurcates heads by spectral concentration: diffuse streaming heads (~65% of KV heads) compile into zero-KV-slot Cholesky NTK operators with closed-form holdout Wiener shrinkage at post-prefix Target-RoPE positions, freeing budget to concentrate un-averaged ridge-leverage span anchors with Top-$k$ chunk LSE routing onto sparse retrieval heads (~35%). We prove a chunk-count-independent partitioned error bound and closed-form Wiener optimality. Across Qwen2.5 (1.5B, 7B) and Llama-3.1-8B on LongBench and RULER (4K--16K) against 12 baselines (2023--2026), Duo-NTK (8.0x) ranks first on LongBench across both 7B/8B models (32.45 and 34.99) and reaches 75%--90% 16K RULER recall on Llama-3.1-8B at 3.6x--9.0x fewer active decode slots.

3. Camsistency: Consistent Multi-Trajectory Video Re-Rendering via Training-Free Attention Routing
Authors: Gal Fiebelman, Ishay Be'ery, Ianir Ideses, Sagie Benaim
Link: http://arxiv.org/abs/2612.37715v1
Category: Not Relevant
Paper type: Unclear
Relevance score: 7.0
Abstract: Camera-controlled video diffusion models re-render a monocular video of a dynamic scene along a novel camera trajectory. Along multiple trajectories, however, they generate each view independently, and the views are inconsistent in the unobserved regions, those not visible in the input video. Existing approaches either train on scarce multi-view video data or warp the views with error-prone depth. We present Camsistency, a training-free framework that adds no geometry estimation to the backbone, and instead uses the geometric correspondences implicit in its attention. Our key insight is that the attention of a frozen camera-controlled model already separates unobserved from observed content, and locates the corresponding content in a previously generated view. Building on this, a grounding gate detects the unobserved tokens of each new view, and cross-view attention routing aligns only their content with a previously generated view, keeping the observed regions faithful to the input video. Across three backbones from two model families, Camsistency increases the ratio of matched pixels between views in unobserved regions by up to 2.8x, outperforms methods that enforce consistency through explicit geometry, and improves the held-out PSNR of 4D reconstruction in these regions by up to 4.2 dB.

4. Function-Space Newton Methods for Neural-Network-Parametrized PDE-Constrained Optimization
Authors: Michael Hintermüller, Denis Korolev, Marius Zeinhofer
Link: http://arxiv.org/abs/2612.36709v1
Category: Not Relevant
Paper type: Experiment
Relevance score: 7.0
Abstract: In this work, we develop Newton and Gauss--Newton methods for solving PDE-constrained optimization problems with neural network classes. Pursuing an ``optimize-and-project'' approach, optimization algorithms are derived in an infinite-dimensional setting. Subsequently, the resulting schemes are Galerkin-projected onto the generalized tangent space of the ansatz resulting in neural network parameter updates informed by the structure of the optimality system. Particular attention is paid to the stability of the underlying function space formulations and to the preservation of this stability upon discretization. We further discuss numerical solution strategies for the resulting linear systems. Numerical experiments include elliptic optimal control problems with control and state constraints, as well as a high-dimensional semilinear elliptic control problem. The results demonstrate substantial improvements in accuracy and computational efficiency compared with first-order optimization of penalty formulations in the considered benchmarks.

5. Ordered Action Transport for Generative Robot Policies
Authors: Guanting Ye, Wenhao Yu, Fangchuan Wang, Jiahao Li, Haohan Geng, Sai Li
Link: http://arxiv.org/abs/2612.37738v1
Category: Not Relevant
Paper type: Experiment
Relevance score: 6.5
Abstract: Generative robot policies, including vision-language-action models (VLAs) and world-action models (WAMs), generate an action chunk by jointly refining a sequence of action tokens, one per future action. These tokens inherit rotary position encoding (RoPE), which relates two tokens by how many steps apart they are. However, existing positional encodings represent action-token relations primarily by their positions in the sequence, overlooking the motion induced by the actions are taken and in what order. We propose Action-Transport RoPE (AT-RoPE), which advances the encoding at each step by a rotation determined by the action rather than by a fixed one. Each current noisy action parameterizes an orthogonal operator, and these operators are composed in execution order, so that the prefix transformations of two tokens differ by the composition of the actions between them. AT-RoPE reduces to RoPE-style rotation when the step is action-independent and to an order-insensitive summed prefix when the operators commute. For backbones with rotary attention, a complementary pathway further conditions query-key matching on the actions being compared. Across four VLA and WAM backbones, AT-RoPE improves success on LIBERO and RoboTwin 2.0 for every backbone, with consistent gains on long-horizon tasks, and improves zero-shot robustness on LIBERO-Pro and LIBERO-Plus. Ablations confirm that ordered composition outperforms prefix-free and summed-prefix alternatives, and rollouts with AT-RoPE are smoother.

## Additional Papers

6. VGGT-Confluence: Frame Sinks as Bridges for Consistent Long-Sequence 3D Reconstruction | Not Relevant | Theory + Experiment | Score: 6.5 | http://arxiv.org/abs/2612.36944v1
7. TempoWiMAE: Self-Supervised Spatiotemporal Representation Learning for Wireless Channels | Not Relevant | Theory + Experiment | Score: 6.5 | http://arxiv.org/abs/2612.36836v1
8. Behavior-Aligned Causal Transformer for Real-Time Neural Population Decoding | Not Relevant | Experiment | Score: 6.5 | http://arxiv.org/abs/2612.36515v1
9. SyncTAP: Tracking Any Point from Unsynchronized Multi-View Videos | Not Relevant | Experiment | Score: 6.5 | http://arxiv.org/abs/2612.36259v1
10. On the Geometry of Hierarchy: An Empirical Study in Vision and Language Transformers | Not Relevant | Experiment | Score: 6.5 | http://arxiv.org/abs/2612.36231v1
