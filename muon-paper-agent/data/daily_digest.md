# Daily Muon Paper Digest

## Top Highlights

1. AGAM: Alignment-Gated Momentum For Deep Learning Optimization
Authors: Omar AlSuwaidi, Mohamed AlHajri, Yusra Abdulrahman
Link: http://arxiv.org/abs/2612.49043v1
Category: Muon-Adjacent Experiments
Paper type: Experiment
Relevance score: 7.0
Abstract: Momentum-based optimizers underpin modern deep learning training, relying on accumulated past gradients to provide a reliable descent direction. In practice, however, changing local loss geometry and mini-batch noise routinely violate this assumption, causing an optimizer's proposed update direction to become misaligned with the current gradient. We introduce AGAM, a state-preserving, drop-in gating mechanism for momentum-based optimizers, implemented as a two-line modification with minimal computational overhead and no additional hyperparameters. AGAM transiently attenuates the contribution of historical momentum via a tensor-wise, alignment-adaptive gating coefficient. We instantiate AGAM with SGDM, AdamW, and Lion, characterize their exact relationship to quasihyperbolic optimization, and establish a sharp descent certificate for AGAM-SGD. Empirical evaluations across ResNet image classification, MAE ViT pre-training, and LLM fine tuning demonstrate that AGAM-augmented optimizers consistently outperform both their base optimizers and alignment-aware baselines.

2. ResAR: Efficient Residual-Centric Inference for Spacetime Autoregressive Video Generation
Authors: Minghe Li, Yang Sui, Xiao Jin, Yu Cheng, Bo Yuan
Link: http://arxiv.org/abs/2612.48955v1
Category: Not Relevant
Paper type: Unclear
Relevance score: 8.5
Abstract: Spacetime autoregressive video models combine multiscale spatial generation within each clip with temporal autoregression across clips, avoiding repeated full-resolution denoising while enabling previously generated visual states to be reused as context. This design, however, introduces two complementary inference bottlenecks: attention computation becomes concentrated at late, high-resolution scales, while reusable history creates a persistent KV cache. A natural solution is to sparsify attention and compress historical KV, but the two are typically optimized with different proxy objectives. We observe that once omitted attention is replaced by a cheap pooled correction, the relevant quantity is no longer raw attention importance or standalone tensor reconstruction error, but the output residual left unexplained by the approximate attention operator. Based on this observation, we introduce ResAR, a residual-centric inference framework that provides a shared post-correction residual view for compute allocation and cache representation. We instantiate this principle with Output-Sensitive Routing (OSR), which allocates token-level attention using a proxy for post-correction residual risk, and Residual-Interaction Quantization (RIQ), which preserves pooled statistics and fits low-bit history representations to residual K-V interactions. On InfinityStar, OSR achieves up to $1.86\times$ end-to-end acceleration at native 720p/5s, while an orthogonal FFN FP8 optimization increases the complete-system speedup to $2.01\times$. At 480p/10s, OSR+RIQ achieves up to $1.50\times$ speedup and $5.74\times$ retained-history KV compression. Across both settings and tasks, these configurations largely preserve generation quality, with at most $0.31\%$ relative degradation in VBench and VBench-I2V scores.

3. NORA: Non-Orthogonal RoI-Adaptive Waveform Design for Integrated Sensing and Communication
Authors: Fan Zhang, Mingkun Li, Tianqi Mao, Zhaocheng Wang
Link: http://arxiv.org/abs/2612.47660v1
Category: Not Relevant
Paper type: Experiment
Relevance score: 8.0
Abstract: Integrated sensing and communication (ISAC) waveform design adopting random communication signals has drawn growing attention due to its potential to exploit the entire energy of data-bearing signals for sensing, thereby improving resource efficiency and facilitating the reuse of existing communication infrastructure. However, existing orthogonal waveforms, including single-carrier (SC) and orthogonal frequency-division multiplexing (OFDM), rely on unitary modulation matrices, which limit the achievable sidelobe suppression within a prescribed two-dimensional (2D) delay-Doppler region of interest (RoI). This raises a fundamental question: Can we overcome the limitation by relaxing the unitary constraint while preserving communication performance? To answer this question, we first derive a unified ambiguity function for both unitary and non-unitary modulation matrices. Furthermore, a non-orthogonal RoI-adaptive (NORA) waveform design is proposed to maximize the RoI-specific peak-to-sidelobe ratio (RoI-PSLR) by optimizing the modulation matrix subject to a constraint on the degree of non-unitarity. To solve the non-convex problem, we develop a radially constrained Q-step (RCQ) algorithm combining singular-value projection and polar-decomposition-based optimization. Numerical results validate that our proposed NORA waveforms could achieve higher RoI-PSLR than existing waveforms while maintaining favorable communication performance.

4. Towards Generalizable and Explainable End-to-End Sensor Self-Calibration for Safer Vehicle Perception
Authors: Arya Rachman, Jürgen Seiler, André Kaup
Link: http://arxiv.org/abs/2612.49116v1
Category: Not Relevant
Paper type: Experiment
Relevance score: 5.5
Abstract: Vehicle perception sensors require accurate calibration for multi-modal sensor fusion. In practice, such sensors undergo end-of-line calibration. However, mechanical displacement, vibration, and temperature variations can affect their calibration during vehicle operation. Therefore, we consider continuous self-calibration under natural driving conditions. State-of-the-art methods often rely on deep learning, but the training domain can limit their generalization capability. Modeling the risk of such black-box algorithms in terms of a vehicle's operational design domain remains an open question. We propose CaLiCaNet-T, an end-to-end camera-LiDAR self-calibration network using Siamese Vision Transformers and cross-modal attention to jointly estimate intrinsic and extrinsic corrections. We make explainability a design objective alongside calibration accuracy by explicitly supervising camera-LiDAR patch correspondences. Over 12,469 validation windows (KITTI, Waymo, nuScenes), we obtain mean absolute errors of $0.169^\circ$ and 1.15 cm per axis and a mean LiDAR reprojection error of 20.99 px. For the focal lengths and principal point, the average error is 0.64%. Compared to dataset-specific networks trained on the same number of samples per dataset, the combined network reduces mean rotation error by 7.6% to 35.0% and mean translation error by 12.8% to 31.1%. Coherence refinement reduces yaw error from $0.472^\circ$ to $0.228^\circ$ on six Waymo segments with unseen sensor rigs. On PandaSet, zero-shot calibration achieves sub-degree rotation accuracy ($0.886^\circ$). After ten epochs of fine-tuning, we obtain $0.088^\circ$ and 1.49 cm per axis. For extrinsic-only calibration, we obtain lower reprojection errors than BEVCalib on KITTI and nuScenes. Finally, post-hoc attribution shows which camera-LiDAR regions contribute to individual calibration predictions.

5. Shared Weights, Uneven Forgetting: Unlearning in Looped Language Models
Authors: Tongyao Zhu, Wai Hong Teh, Timothy Baldwin, Min-Yen Kan
Link: http://arxiv.org/abs/2612.49111v1
Category: Not Relevant
Paper type: Experiment
Relevance score: 5.5
Abstract: Looped language models scale test-time computation by repeatedly applying a block of transformer layers. Despite weight sharing across loops, we find that a model can recall seemingly forgotten facts by running for fewer or more loops. On TOFU, negative preference optimization (NPO) induces forgetting at whichever loop we supervise in Ouro-2.6B, but not at all four loops. Even when we inject and unlearn facts only at loop 4, some remain accessible at loop 1. We observe uneven forgetting across loops with four different unlearning objectives and in four of the five model families we study. This phenomenon also extends to knowledge acquired during pretraining. Our controlled experiments show that weight sharing facilitates cross-loop transfer. However, on Ouro, forgetting at the final loop builds up over successive applications of the updated block. We propose LoopNPO, which averages NPO losses at selected loops. On Ouro-2.6B, LoopNPO achieves consistent forgetting across all four loops and outperforms last-loop NPO on the TOFU retain set. On Huginn, supervising only loops 1, 2, 4 and 8 induces forgetting across all 64 loops, saving 62% in GPU time compared to NPO at loop 32. We therefore suggest supervising a few early loops and one deeper loop during unlearning, and evaluating forgetting at every loop users can query.

## Additional Papers

6. Learning When to Forget at Long Contexts | Not Relevant | Unclear | Score: 5.5 | http://arxiv.org/abs/2612.49109v1
7. Meta-Rubrics: Learning to Discover Rubrics at Deployment for Efficient Task Adaptation | Not Relevant | Experiment | Score: 5.5 | http://arxiv.org/abs/2612.49083v1
8. How Many Answers Should We Retry: The Limits of Re-optimization after Conformal Calibration | Not Relevant | Theory + Experiment | Score: 5.5 | http://arxiv.org/abs/2612.49050v1
9. Return to the Rules: Black-Box LLMs Synthesizing Self-Evolving White-Box Decision Strategies on AI-Esport Bench | Not Relevant | Theory + Experiment | Score: 5.5 | http://arxiv.org/abs/2612.49047v1
10. Video-as-Code: Compressing Videos into Executable Scene Programs | Not Relevant | Unclear | Score: 5.5 | http://arxiv.org/abs/2612.49045v1
