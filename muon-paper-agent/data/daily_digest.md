# Daily Muon Paper Digest

## Top Highlights

1. Fast-SAM3Dv2: 3Dfy Anything in Images Faster with High-Fidelity Reconstruction
Authors: Mingqiang Wu, Chuanguang Yang, Weilun Feng, Zhiliang Chen, Yuqi Li, Guoxin Fan
Link: http://arxiv.org/abs/2612.25956v1
Category: Muon-Adjacent Experiments
Paper type: Experiment
Relevance score: 9.5
Abstract: Modern image-to-3D generation models enable scalable open-world 3D asset creation from complex visual inputs, but their deployment remains challenging due to the high computational costs of iterative generation and high-dimensional 3D refinement. Existing acceleration methods exploit feature redundancy while overlooking structural evolution, extrapolation uncertainty, and spatially non-uniform computation requirements, which can compromise reconstruction quality. To address these limitations, we propose Fast-SAM3Dv2, a training-free acceleration framework for fast and high-fidelity end-to-end image-to-3D generation. Fast-SAM3Dv2 coordinates computation scheduling, cache prediction, and attention allocation through three complementary mechanisms: (1) Temporal-Structural Sensitivity-Aware Cache (TS-Cache), which jointly considers temporal dynamics, feature variations, and occupancy-based structural feedback to determine when to perform full computation or reuse cached states. (2) Evolution-Risk-Aware Damped Extrapolation (ERDE), which estimates evolution risk from trajectory variation, curvature, and prediction horizon to assess extrapolation reliability and adaptively damp predicted increments, mitigating prediction drift and error accumulation. (3) Spectral-Rank Block-Sparse Attention (SRB-Attn), which uses spectral priors extracted from coarse 3D structures to rank spatial blocks and guide probabilistic global attention routing while preserving local interactions. Extensive experiments on SAM3D demonstrate that Fast-SAM3Dv2 achieves up to 3.08x inference speedup while maintaining high-fidelity reconstruction and accurate spatial layouts. Further experiments on models sharing the same architectural paradigm demonstrate consistent gains in efficiency and reconstruction quality, supporting broader applicability. We will release the code at https://github.com/wlfeng0509/Fast-SAM3D.

2. FedCAE: Curvature-Aware Evidence for Federated Multi-Label Recognition
Authors: Junkai Hou, Zhu Meng, Fei Su, Zhicheng Zhao
Link: http://arxiv.org/abs/2612.26450v1
Category: Muon-Adjacent Theory+Experiments
Paper type: Theory + Experiment
Relevance score: 7.5
Abstract: Identifying co-occurring categories across clients with heterogeneous label distributions remains a key challenge in federated multi-label recognition. Current prompt-based approaches often underutilize frozen visual features, and their optimization is further hindered by strong feature correlations. This paper addressed these limitations by introducing FedCAE, a Curvature-Aware Evidence framework. FedCAE augments prompt-based prediction with an independently supervised evidence branch to establish a direct label-predictive decision boundary. To ensure efficient optimization under fixed communication budgets, we design a shared curvature preconditioner with client-specific spectral step sizes. Furthermore, a decoupled training paradigm and validation-driven probability fusion are proposed to optimally combine the evidence and prompt predictors without compromising their individual objectives. Experimental results show that FedCAE yields state-of-the-art results across standard three benchmarks including VOC2007, COCO2014 and NUS-WIDE. Our code will be released soon.

3. Gradient Orthogonalization: Optimality Thresholds and One-Step Gain Gaps
Authors: Sixian Zeng
Link: http://arxiv.org/abs/2611.35745v2
Category: Muon-Adjacent Theory
Paper type: Theory
Relevance score: 6.0
Abstract: Gradient orthogonalization assigns a common step length to all singular directions. When is this restriction optimal, and how much one-step gain does it forgo? In Su's isotropic model with uniform spherical inputs, we bound the critical slope at a kink up to universal factors using the gradient spectrum. We assume full column rank and zero left slope. At unit nuclear norm, one weak direction can force an exponential threshold even as the gain gap vanishes at a hinge slope equal to the input dimension. For a fixed number of macroscopic blocks of unequal limiting strengths, thin-shell and Gaussian inputs with matching radial means and variances give the same positive limiting gap at diverging subexponential slopes. The shell gap vanishes at and above a critical exponential rate. The Gaussian gap stays positive at every finite rate. Across three final checkpoints, neither calibrated step (polar or two-block) showed a clear held-out gain. Rotations changed sign-averaged costs at fixed displacement lengths. Yet losses on all scaled orthogonal updates need not determine whether the best polar step is globally optimal. In pretrained GPT-2, swapping two step lengths between output subspaces reveals a local curvature contrast invisible to orthogonal probes.

4. Inertial-JEPA: Efficient Object-Centric World Modeling Based on Inertial Residuals
Authors: Tianchi Xu, Yuanxin Zhong, Wenbo Zhao, Zhecheng Wang
Link: http://arxiv.org/abs/2612.26477v1
Category: Not Relevant
Paper type: Experiment
Relevance score: 7.0
Abstract: Object-centric world models learn object-state transitions, but most do not explicitly model how interactions alter them. Routine motion dilutes rare interactions, making learning inefficient. To overcome these challenges, we introduce Inertial-JEPA (In-JEPA), a physics-informed, interaction-aware joint-embedding predictive architecture (JEPA) with an inertial prior and a single future-state objective. Inspired by Newton's law of inertia, In-JEPA linearly extrapolates each latest object representation from earlier history and calculates the deviation from this counterfactual continuation, denoted as "inertial residual". An attention-based residual mixer further relates these residuals across objects to capture interactions. This mechanism enables efficient learning: interaction-aware data sampling focuses training on samples in which motion changes, while stochastic residual-token concatenation provides a random subset of additional cues without altering observed history. With approximately 2% of CLEVRER training samples, In-JEPA matches or exceeds object-centric state of the art on CLEVRER reasoning and Push-T planning. On the more complex MOVi-C benchmark, its final-step rollout error is approximately 20% lower than a comparable object-centric model, alongside consistent gains in scale-independent latent error and decoded foreground mIoU. These results show that inertial residuals provide an explicit inductive bias for efficiently learning object interactions.

5. Learn Your Geometry: Camera Geometry-Aware Multi-View Transformers for View-Robust Robot Imitation Policies
Authors: Momen Khalil, Julia Duerr, Johannes Hechtl, Philipp Schmitt, Benjamin Busam, Slobodan Ilic
Link: http://arxiv.org/abs/2612.26913v1
Category: Not Relevant
Paper type: Experiment
Relevance score: 6.5
Abstract: Vision-based robot imitation policies are often sensitive to changes in camera configuration, limiting generalization beyond the viewpoints observed during training. Existing approaches either rely on the policy to infer geometry from visual observations or incorporate camera calibration through absolute geometric encodings. However, how camera geometry should be represented within a robot policy to support viewpoint generalization remains an open question. We introduce Cam-GRIP (Camera-Geometry-aware Robot Imitation Policy), a method that incorporates Relative Projective Camera Encoding into the multi-view transformer encoder of robot imitation policies. This mechanism leverages calibrated camera intrinsics and extrinsics to modulate self-attention according to the projective relationships among camera frustums, thereby encouraging geometrically coherent feature aggregation across views. We further introduce a controlled evaluation protocol designed to assess robustness to out-of-distribution shifts in camera intrinsics and extrinsics. Cam-GRIP consistently outperforms existing baselines under both nominal and shifted camera configurations, demonstrating the value of relative projective camera conditioning for viewpoint-generalizable robot imitation policies.

## Additional Papers

6. Harmonizing Past and Present: Streaming Video Understanding via Complementary On-Policy Self-Distillation | Not Relevant | Theory + Experiment | Score: 6.0 | http://arxiv.org/abs/2612.26075v1
7. Cardea: Learning How Much Robot Policies Should Rely on Imagination | Not Relevant | Unclear | Score: 5.5 | http://arxiv.org/abs/2612.27229v1
8. InstantProtect: Zero-Shot Facial Privacy Protection via Identity-Anchored Dual Guidance | Not Relevant | Experiment | Score: 5.5 | http://arxiv.org/abs/2612.27171v1
9. Timing Is Not Enough: Mitigating Concurrent Action Omission in Video Generation | Not Relevant | Unclear | Score: 5.5 | http://arxiv.org/abs/2612.26978v1
10. PAWM+: A Policy-Agnostic Plug-in World Model for Generalist Production Scheduling via Latent Action Imagination | Not Relevant | Experiment | Score: 5.5 | http://arxiv.org/abs/2612.26977v1
