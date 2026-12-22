# Daily Muon Paper Digest

## Top Highlights

1. Muse: Representation Geometry of Muon Beyond Normalized Momentum
Authors: Da Chang, Qiankun Shi, Lvgang Zhang, Di He, Yaoshuai Ma, Ganzhao Yuan
Link: http://arxiv.org/abs/2607.14536v2
Category: Muon Core
Paper type: Theory + Experiment
Relevance score: 20.0
Abstract: Muon applies a spectral transformation to matrix momentum, whereas normalized SGD with momentum (nSGDM) normalizes its vectorized form. We introduce \method{} to isolate what matrix representation contributes beyond vector normalization by varying matrix shape and entry organization while keeping parameters and momentum in their native coordinates. In 130M and 600M language-model pretraining, order-preserving reshaping retains Muon's validation-loss advantage over nSGDM, whereas fixed-shape entry shuffling eliminates it and degrades performance below nSGDM. To explain this dichotomy, we establish unified stationarity bounds for exact polar and fixed-coefficient five-step Newton--Schulz updates and show that under heterogeneous native row-block curvature, spectral constraints cap row-group update energy and replace nSGDM's worst-block curvature cost with weighted-average curvature. Comparing nSGDM, row-normalized momentum (RMNP), and Muon in 600M pretraining further decomposes Muon's gain into two layers: row-energy control already captures nearly half of the validation-loss gap on weakly coupled attention blocks, while cross-row spectral coupling additionally suppresses directional curvature on strongly coupled MLP blocks where row normalization stalls. Shared-state energy-exchange and Hessian curvature-relocation interventions confirm that aligning spectral energy constraints with native curvature blocks causally lowers second-order costs, yielding a concrete principle for choosing tensor-to-matrix layouts in spectral optimizers.

2. Angle-Scheduled Muon: Replacing Implicit Step Decay with an Explicit Schedule
Authors: Chengxiang Huang, Haopeng Zhang, Rui Dai, Kaikui Liu, Xiangxiang Chu, Piotr Koniusz
Link: http://arxiv.org/abs/2612.34357v1
Category: Muon Core
Paper type: Experiment
Relevance score: 18.0
Abstract: Muon orthogonalizes momentum so that the norm of each matrix update is fixed by the learning rate and the matrix shape. However, we observe that weight norms keep growing during training while update norms remain nearly constant, so each update moves the weights by a shrinking fraction even at a constant learning rate. We refer to this as implicit step decay: the angular step, i.e., the update norm relative to the weight norm, decays at a rate dictated by weight growth rather than by the learning-rate schedule. Based on this insight, we propose Angle-Scheduled Muon (ASM), which replaces implicit step decay with an explicit schedule. ASM keeps Muon's orthogonalized update direction and sets each update's length to a prescribed fraction of the current weight norm, so that every weight matrix follows the same angular-step schedule. Crucially, ASM is a drop-in modification of Muon that adds only norm computations, requiring no additional orthogonalization or gradient evaluations. Experiments on language modeling and image classification show that ASM consistently improves over Muon and recent Muon variants with limited overhead.

3. Hyperparameter Transfer for Muon under CompleteP: Width, Depth, and Training Length at Small Scale
Authors: Shane Tarlton
Link: http://arxiv.org/abs/2612.32809v1
Category: Muon Core
Paper type: Experiment
Relevance score: 14.5
Abstract: CompleteP extends the Maximal Update Parameterization (muP) to depth so that hyperparameters tuned on a small model transfer to wider and deeper ones, but it was derived for AdamW. We test whether its transfer survives a switch to a Muon/AdamW hybrid, using 1,242 runs of GPT-style models (1.5M-59M parameters) on FineWeb-edu. With Kimi-style RMS scaling of Muon's update, the AdamW muP width rule transfers the learning rate from width 128 to 1024 (drift +0.03 octaves per width doubling; regret at most 0.008), while the spectral rule (hidden learning rate proportional to 1/sqrt(m)) drifts by -0.35 at 1k steps. CompleteP's alpha=1 with no depth factor on Muon's learning rate transfers from 4 to 32 layers; alpha=1/2 drifts and its blocks become lazy. Training length matters: the optimal learning rate falls about 0.86 octaves per doubling of steps, and the spectral rule's tuned-loss deficit (0.037 nats at 1k steps) vanishes by 4k and slightly reverses by 8k-11k, within seed noise. This may explain part of why longer-run studies prescribe the spectral rule; decoupling weight decay does not, at 1k steps. Tuned NorMuon beats Muon by about 0.01 nats at depths 8-16 but not at depth 4. We fit a transfer law for width and training length and test it, with predictions registered in advance, on IBM's synthetic TabFormer credit-card transactions: 3 of 8 predictions held. The registered metric, held-out-user loss, was nearly insensitive to the learning rate because models memorize training users; on an exploratory metric (training users' mostly unseen windows), width transfer at 1k-4k steps and depth transfer resemble the text results, while the training-length coefficients do not. Code, including the cpmuon PyTorch library, and all run results are released.

4. TABS: A Dual-Track Training Algorithm Benchmark Suite across Classical and Foundation Models
Authors: Da Chang, Cheng Chen, Chunhao Han, Yaoshuai Ma, Qiankun Shi, Lvgang Zhang
Link: http://arxiv.org/abs/2612.34407v1
Category: Muon-Adjacent Theory+Experiments
Paper type: Theory + Experiment
Relevance score: 9.0
Abstract: The choice of optimizer directly governs the convergence rate, compute cost, and final quality of deep neural networks, yet existing training benchmarks focus largely on small- to medium-scale GPU workloads. We introduce TABS (Training Algorithm Benchmark Suite), an open-source, 11-task dual-track benchmark spanning the Classical Model Track (ResNet-50, ViT-B/32, WMT18 En-Zh Transformer, Conformer ASR, GCN molecular prediction, and Matbench crystal regression) and the Foundation Model Track (Qwen3 with 1.7B/30B-A3B scaling, Qwen2 MoE 7B-A1.5B, CodeParrot-small, Stable Diffusion v2, and Qwen2-VL-2B alignment). Separating fixed task boundaries from the replaceable optimizer space, TABS combines Time-to-Target and Fixed-Budget evaluation and reports normalized relative time scores separately per track and timing scope. On Huawei Ascend 910C NPU clusters (1 to 64 NPUs), we benchmark seven optimizer families (AdamW, NAdamW, NAG, SGDM; Muon variants, AdamW, LAMB, SignSGD). First, rankings shift with evaluation criteria: across five pure-training Classical Track tasks, AdamW and NAdamW average 96.94 and 73.52, leading ResNet-50 at Top-1 >= 65.60%, whereas only SGDM and NAG satisfy Top-1 >= 76% and Top-5 >= 93% within 90 epochs (77.193% vs. 74.906% final Top-1). Second, step efficiency trades off against step latency: across two Foundation Track target tasks, the Muon family averages 96.32 vs. 82.29 for AdamW; on Qwen2 MoE, Muon reaches loss <= 2.90 in fewer steps (2,500 vs. 3,000) but takes longer in wall time due to 29.3% higher step cost (13,743 vs. 12,731 s), while on Stable Diffusion v2, saving 2,000 steps cuts wall time by 35.4% (6,231 vs. 9,649 s). Third, WMT18 sweeps, 3,200 Matbench runs (1.28% divergence), and Qwen2-VL-2B paired seeds quantify sensitivity and multi-seed variance.

5. Block-Sparse Gauss--Newton Optimization of Finite Basis Physics-Informed Neural Networks via Sparse Automatic Differentiation
Authors: Denis Korolev, Adrian Hill, Jeeeun Lee
Link: http://arxiv.org/abs/2611.13231v2
Category: Muon-Adjacent Experiments
Paper type: Experiment
Relevance score: 8.0
Abstract: In this work, we develop an efficient Gauss--Newton optimization approach for finite basis physics-informed neural networks (FBPINNs) by exploiting the sparsity of the Gauss--Newton system. The key ingredient is the overlapping domain decomposition architecture of FBPINNs, which localizes the influence of each subnetwork and induces block sparsity in both the residual Jacobian and the corresponding Gauss--Newton matrix. We characterize this structure and exploit it through sparse automatic differentiation, using graph coloring to partition structurally orthogonal Jacobian columns or rows. This reduces differentiation costs and memory requirements while preserving all structurally nonzero derivative information. The resulting compressed Jacobian representations allow us to assemble the Gauss--Newton system directly in block-sparse form, enabling the use of sparse direct solvers and preconditioned iterative methods. In this way, the otherwise expensive second-order optimization problem is reduced to scalable sparse linear algebra. We demonstrate the approach on multiscale PDEs, where accurate approximation requires rich neural network parametrizations and large numbers of collocation points. Numerical experiments show that our block-sparse Gauss--Newton method attains high accuracy and substantially accelerates optimization relative to first-order baselines while remaining computationally tractable for large problem sizes.

## Additional Papers

6. Anticipating Domain Shifts via Geometry-Guided Functional Probing | Muon-Adjacent Theory+Experiments | Theory + Experiment | Score: 7.0 | http://arxiv.org/abs/2612.35338v1
7. Vision Fluxer with Dynamic Global Receptive Field | Not Relevant | Theory + Experiment | Score: 7.5 | http://arxiv.org/abs/2612.35230v1
8. CPTFNet: Category-Prototype Guided Attention and Task-Feedback Correction Network for HSI-LiDAR Classification | Not Relevant | Experiment | Score: 7.5 | http://arxiv.org/abs/2612.35077v1
9. View4D: Synchronized Multi-View Video Generation in the Open World | Not Relevant | Experiment | Score: 6.5 | http://arxiv.org/abs/2612.35197v1
10. Exploring PEPS as a Classical Tensor-Network Approach to FFT-Based Homogenization: Opportunities and Limitations | Not Relevant | Theory + Experiment | Score: 6.5 | http://arxiv.org/abs/2612.33555v1
