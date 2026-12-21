# Daily Muon Paper Digest

## Top Highlights

1. A Faster Algorithm and a Lower Bound for Computing Gram Matrices
Authors: Kisu Yang, Yoonna Jang
Link: http://arxiv.org/abs/2612.24224v2
Category: Muon-Adjacent Theory
Paper type: Theory
Relevance score: 12.0
Abstract: The Gram matrix $AA^T$ of a real matrix $A$ is computed in least squares, covariance estimation, and optimizers such as Shampoo and Muon. We present a faster algorithm, Gram-18: a recursive scheme on $4 \times 4$ block matrices with $18$ general products and $14$ recursive products of the form $XX^T$. Gram-18 costs about $0.514$ of a general product, where the best published scheme costs about $0.595$ with Strassen's algorithm for the general products. A variant of our scheme loses at most three of the $24$ significant bits of single precision relative to the conventional algorithm. On eight CPU threads and for $n \ge 16\mathrm{k}$, it is about $1.25$ times as fast as OpenBLAS and about $1.13$ times as fast as the best published scheme. On an H200 GPU, it is about $1.35$ times as fast as cuBLAS at $n = 64\mathrm{k}$ and, in the 16-bit format BF16, up to $1.59$ times as fast as the general product for the shapes of the feed-forward weight matrices of current large language models. We also prove that every real scheme on $4 \times 4$ blocks needs at least $17$ general products, one fewer than Gram-18.

2. Designing JEPAs for Control: Spectral Geometry and Controllable Affine Dynamics
Authors: Avirup Das, Jaeyoung Lee, Samuel Kaski
Link: http://arxiv.org/abs/2612.31136v1
Category: Muon-Adjacent Theory+Experiments
Paper type: Theory + Experiment
Relevance score: 11.0
Abstract: Joint-embedding predictive world models learn visual representations and latent dynamics without reconstructing observations, offering a compact space for planning and optimal control. However, their suitability for control depends on the geometry of the learned coordinates and the structure of the induced dynamics. We study these properties using a relation-Dirichlet objective to shape the geometry of the learned representation. For an analytical VICReg formulation with soft anti-collapse regularization, we derive an eigengap-dependent bound characterizing the stability of the relation-defined low-frequency spectral subspace under joint predictive training. We then establish how local coordinate conditioning and higher-order derivatives influence the curvature of the induced dynamics and the achievable affine approximation error. To address controllability in latent space, we characterize a class of affine dynamics with a Brunovský realization under an orthogonal change of basis, guaranteeing Kalman controllability while preserving latent distances and coordinate conditioning. Controlled geometric experiments and visual-control evaluations demonstrate how the choice of training relations and dynamics parametrization influences geometric fidelity, finite-horizon control authority, and closed-loop planning. These findings offer theoretical insights and empirical evidence toward developing geometry-aware world models for control from learned visual coordinates.

3. Incoherent Feedback: Eliminating Residual-Stream Massive Activations in Orthogonalized Pretraining
Authors: Peng Xu, Jiacheng Sun
Link: http://arxiv.org/abs/2612.31016v1
Category: Muon Core
Paper type: Theory + Experiment
Relevance score: 11.0
Abstract: Even when every trunk matrix of a 9B Mixtureof-Experts Transformer uses rotation-equivariant Muon, one late-layer residual coordinate still absorbs nearly half of the final normalization input energy because embeddings and the output head remain on AdamW. We trace these massive activations to a three-link feedback loop with the language-model head: cross-entropy calibration injects a token-shared gradient along the hidden-state mean (with or without explicit vocabulary biases), head-side AdamW breaks rotational symmetry, and shared coordinates feed that axis back into the trunk. We cut this loop with HadaSmooth, a fixed Kronecker Hadamard rotation between final normalization and the output head, supplying the missing boundary piece for orthogonalized pretraining. HadaSmooth adds zero parameters, adds negligible overhead, and folds algebraically into the head (Wdeploy <- WH) for zero-overhead inference. In 9B pretraining, HadaSmooth cuts late-layer top-1 channel energy by 54x and peak amplitude by 8.5x, matches bf16 loss and zero-shot accuracy (59.61% vs. 58.92%), and reduces integer PTQ degradation up to 25.4x (29.6x with Frozen-γ). Code: https://github.com/BellXP/HadaSmooth.

4. Beyond Weight Reconstruction: Layer-Wise Compression Sensitivity in Large Language Models
Authors: Jorge Martínez Martín, Jordi Duch, Alejandro Mata Ali, Miguel Franco Hernando, Sergio Muñiz Subiñas, Javier Sedano
Link: http://arxiv.org/abs/2612.30995v1
Category: Muon-Adjacent Experiments
Paper type: Experiment
Relevance score: 7.5
Abstract: Post-training compression via low-rank matrix factorizations and tensor networks offers an efficient way to reduce the memory and inference costs of large language models (LLMs) without retraining. However, standard decompositions minimize unweighted reconstruction error in weight space, overlooking the anisotropic nature of input activation distributions. Through layer-wise sensitivity analyses, we show that functional degradation under compression is highly non-uniform across transformer depth, with specific layers exhibiting extreme fragility. Most notably, compressing the layer-2 MLP of Qwen3-1.7B triggers catastrophic functional collapse even at low compression ratios, an anomaly missed by conventional weight-space diagnostics, yet sharply exposed by activation- and Fisher-weighted error metrics. To address this discrepancy within tensor-network compression, we introduce the Activation-Aware Matrix Product Operator (AMPO), a post-training formulation that rescales input channels using empirical activation statistics prior to sequential TT-SVD truncation and compensates for the scaling at inference time without fine-tuning, alongside a gradient-derived, Fisher-like extension (FWMPO). Through controlled, rank-matched comparisons against matrix factorizations (SVD and ASVD) across Qwen3-1.7B and Qwen3-8B, spanning single-layer sweeps and simultaneous multi-layer compression at 10% and 20% global parameter reduction, we demonstrate that AMPO prevents catastrophic collapse in acutely sensitive layers and consistently lowers perplexity over weight-only MPO on WikiText-2 and Penn Treebank. Nevertheless, gains across the broader network remain modest and residual fragility persists in early attention layers, indicating that effective post-training compression requires pairing functional preconditioning with sensitivity-aware rank allocation.

5. Learning EEG Structure in Its Native Coordinates: Operator-Preconditioned Multi-View Pretraining
Authors: Honglin Li, Ang Li, Haifeng Liu, Longjie Ran, Zhenyu Wang, Honglin Hu
Link: http://arxiv.org/abs/2612.31108v1
Category: Muon-Adjacent Experiments
Paper type: Experiment
Relevance score: 6.5
Abstract: EEG foundation models aim to learn general-purpose latent representations from raw recordings, yet different physiological structures are not equally easy to discover in a single signal space. We study feature-space mismatch: under finite data, model capacity, optimization, and readout budgets, a task-relevant structure may be present in the EEG signal, yet pretraining struggles to learn latent features in a mismatched feature space. Although a deterministic change of feature space adds no information, it can make target structures more accessible to a finite learner. Motivated by this principle, we propose operator preconditioning: a fixed operator first maps raw EEG into an observation space guided by prior knowledge, and self-supervised pretraining then learns latent features in that space. Without any learning, our parameter-free operators already perform better than most released pretrained models, underscoring the role of the feature space prior to representation learning. We instantiate this principle as OpView, a modular multi-view EEG foundation model comprising independently pretrained waveform, spectral, cross-spectral, spatial-topographic, and dynamical views whose operators can be extended or replaced to match the invariances of different task families. By separating the contributions of the operator, the architecture, and learning for every view, we show that most of the performance comes from the operator-defined feature spaces, and OpView achieves strong results across multiple EEG paradigms. For EEG foundation models, the feature space is a design choice in its own right, and new operators can direct pretraining toward further structures that decoders use.

## Additional Papers

6. Full Parameter Extraction on Multilayer Transformers with Discrete Token-ID Inputs | Not Relevant | Unclear | Score: 7.5 | http://arxiv.org/abs/2612.30743v1
7. Extended Period Motion Concept and Single Nonlinear Mode Theory: An overview | Not Relevant | Experiment | Score: 6.0 | http://arxiv.org/abs/2612.31025v1
8. Delta3R: Delta Memory for Streaming 3D Reconstruction | Not Relevant | Theory + Experiment | Score: 5.5 | http://arxiv.org/abs/2612.31363v1
9. Convergence-theory-aligned learning for multigrid smoothers: generalization from minimal data | Not Relevant | Theory + Experiment | Score: 5.5 | http://arxiv.org/abs/2612.31040v1
10. Force-Aware Keypoint Policies: Visuo-Tactile Generalization for Tool-Use | Not Relevant | Experiment | Score: 5.5 | http://arxiv.org/abs/2612.30865v1
