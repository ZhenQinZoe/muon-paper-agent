# Daily Muon Paper Digest

## Top Highlights

1. Muon-LoGo: Local Orthogonalization with On-Demand Global Corrections
Authors: Jiarun Shen, Xiao Li
Link: http://arxiv.org/abs/2611.39929v1
Category: Muon Core
Paper type: Theory + Experiment
Relevance score: 22.0
Abstract: Muon orthogonalizes matrix updates, but full distributed orthogonalization requires full-matrix communication when matrices are sharded across devices. Blockwise Muon avoids this communication by orthogonalizing each shard independently, but ignores cross-shard structure. The missing cross-shard structure is especially relevant to sparse mixture-of-experts (MoE) models, where MoE token routing changes update statistics across experts and training steps. We present Muon-LoGo (Muon with on-demand LOcal-to-Global Orthogonalization), a method that chooses blockwise or full orthogonalization for each matrix. Muon-LoGo monitors the coefficient of variation of spectral norms across tensor-parallel shards. Muon-LoGo normalizes each observation using recent statistics for the same matrix and performs full orthogonalization only when the normalized score exceeds a threshold. We establish norm control, endpoint recovery, and per-matrix convergence for adaptive geometry switching. Under an explicit score-calibration assumption, we derive a threshold-dependent reference-error bound. We also give exact communication accounting for independent matrix-level decisions. Experiments on 0.4B-parameter dense and MoE language models show that Muon-LoGo improves over Blockwise Muon. On the MoE model, Muon-LoGo achieves a final validation loss within 0.5% of Full Muon while reducing full-orthogonalization communication by 65.0%.

2. When and Why Muon Wins: A Complexity-Theoretic Separation from SGD
Authors: Hongyi Tao, Dingzhi Yu, Difan Zou, Lijun Zhang
Link: http://arxiv.org/abs/2611.41906v1
Category: Muon Core
Paper type: Theory + Experiment
Relevance score: 18.0
Abstract: Matrix-sign optimizers such as Muon show strong empirical gains in LLM pretraining, yet a theoretical explanation for their superiority over standard Stochastic Gradient Descent (SGD) remains elusive. A fundamental barrier is that under classical Euclidean smoothness and finite variance assumptions, SGD is already minimax optimal, leaving no room for any worst-case complexity improvement. We show that a strict complexity separation emerges once the optimization framework aligns with the matrix structure of neural network parameters. Specifically, we study smooth matrix optimization under the operator norm, measure stationarity via the nuclear norm, and bound the covariance of stochastic gradient noise by a positive semidefinite matrix $Σ^2$. Under this formulation, we establish matching upper and lower complexity bounds for Muon without explicit dimension factors. By contrast, we prove matching upper and lower bounds for both vanilla SGD and SGD with momentum (SGDM), showing that Euclidean updates inevitably suffer dimension penalties. In particular, SGD and SGDM incur an order-$m$ slowdown in the deterministic term and an order-$mχ(Σ)$ slowdown in the stochastic term, where $m$ is the smaller matrix dimension and $χ(Σ)=m\|Σ\|_F^2/\|Σ\|_*^2\in[1,m]$ characterizes the spectral concentration of the gradient noise. Consequently, Muon achieves a provable complexity speedup over SGD and SGDM ranging from $Θ(m)$ under isotropic noise to $Θ(m^2)$ under spectrally concentrated noise. Extensive experiments across CNNs and LLMs up to 7B scale confirm that LLM layers exhibit strong spectral noise concentration, where Muon substantially accelerates pretraining, whereas CNN layers remain nearly isotropic, where the performance gap indeed vanishes. Together, we provide a rigorous theoretical and empirical characterization of when and why Muon outperforms SGD.

3. Klein Neural Networks++
Authors: Ying Zhang, Nicu Sebe, Ziheng Chen
Link: http://arxiv.org/abs/2611.40824v1
Category: Muon-Adjacent Experiments
Paper type: Experiment
Relevance score: 7.0
Abstract: Hyperbolic neural networks (HNNs) have shown significant advantages in representing hierarchical and tree-structured data through their exponential volume growth. However, existing methods rely almost exclusively on the Poincaré ball and Lorentz hyperboloid, while the Klein model, another classical representation, has long been unexplored. The Klein model has Euclidean line-segment geodesics and a closed-form Einstein midpoint, which hyperbolic attention already uses and which, like the Lorentzian centroid, avoids the iterative Fréchet mean required for batch normalization. In this work, we systematically explore its modeling potential and build a Klein neural network framework of closed-form operators, namely Klein MLR, Klein Busemann MLR, Klein fully connected layer, Klein Busemann fully connected layer, and Klein GyroBN. Klein demonstrates strong training stability under feature clipping and curvature settings where the Poincaré and Lorentz reference implementations diverge. The closed-form Einstein midpoint in Klein GyroBN offers a favorable trade-off between computational efficiency and performance against iterative Fréchet means. Across image classification and graph node classification, the proposed Klein layers match their Poincaré, Lorentz, and PV counterparts. Klein MLR heads further achieve the fastest runtime among hyperbolic counterparts, 1.13-1.20x ahead of the next fastest head. A fully hyperbolic Klein-ResNet trains 4.0x faster than the reference HCNN implementation on CIFAR-100 with a third of its GPU memory.

4. Exceeding Structural Pruning for Diffusion Transformers without Training
Authors: Peizhen Zhang, Ziang Wu, Yang Li, Shuai Shao, Miles Yang, Zhao Zhong
Link: http://arxiv.org/abs/2611.40797v1
Category: Muon-Adjacent Experiments
Paper type: Experiment
Relevance score: 6.5
Abstract: Modern generative models are getting better, which is normally accompanied by parameter up-scaling that gradually increases the deployment difficulty. Structural pruning is an effective solution to mitigate this issue but it often requires costly post-pruning recovery training (distillation or even further fine-tuning). To this end, we present XSP, a very efficient diffusion transformer-based structural compression framework. In this framework, we utilize a low-rank approximation to significantly reduce the AdaLN module parameters by 98.2%. We propose a dynamic programming-based heterogeneous pruning architecture determination for FFNs. We devise a local least-squares reconstruction-based weight recovery for lightning-fast parameter adaptation for pruned attention heads and FFNs. Without regular gradient-descent-based recovery training which is necessary in existing methods, our method achieves the most competitive results under a pruning ratio of up to 50%. On the Qwen-Image 1.0 pruning task, XSP ranks first on three out of five benchmarks. We also apply it to the recently open-sourced MiniMax-H3-Image (33B), where we obtain a 50%-pruned 16B model with negligible quality drop and no performance degradation according to the benchmarks. We hope XSP establishes a strong baseline for the pruning research community.

5. Scaling Mixture-of-Experts Image Generators with Better Representations
Authors: Junchen Liu, Wei Xiong, Ruofan Liang, Xuanchi Ren, Zian Wang, Yifan Lu
Link: http://arxiv.org/abs/2611.41781v1
Category: Not Relevant
Paper type: Unclear
Relevance score: 11.5
Abstract: Sparse mixture-of-experts (MoE) architectures let language models grow to trillions of parameters while activating only 3-10% of them per token. Visual generators have not followed: most state-of-the-art models remain dense, and when experts are added while each token activates the same number of them, the gains eventually plateau. We call this the Sparsity Ceiling. The experts remain utilized, so routing collapse does not explain this plateau; instead, we argue that it stems from the semantically weak representations learned from reconstruction or denoising alone, which leave the experts little to specialize on. We introduce Repr-MoE, which grounds the generator in pretrained visual knowledge, either by aligning the denoiser's intermediate features with a frozen vision encoder or by generating in a semantic latent space, while retaining standard top-K routing. With stronger representations, Repr-MoE breaks the Sparsity Ceiling: on ImageNet 256x256, increasing the expert count from 256 to 1024 reduces unguided FID by up to 23%. Paired with multi-head latent experts and the MuonH optimizer, Repr-MoEs match the guided FID of dense models with about half the per-image FLOPs, reach the final FIDs of PixelDiT and RAE in 4.1x fewer epochs, and achieve state-of-the-art FIDs of 1.32 without guidance and 0.98 with guidance after 80 epochs. In text-to-image generation, a pixel-space Repr-MoE that activates only 10% of its 11.2B parameters outperforms strong pixel-space baselines on GenEval, DPG and Qwen-Image-Bench (QBench) at both 512 and 1024 resolution, and is comparable on GenEval and QBench to latent-space models that activate 2-18x as many parameters.

## Additional Papers

6. From Overhead to Memory: Consolidating Visual Evidence into Timestamps for Temporal-Aware Token Compression in Streaming Video LLMs | Not Relevant | Unclear | Score: 5.5 | http://arxiv.org/abs/2611.41777v1
7. Fast to Start, Slow to Finish: Revisiting Position-Independent Caching for Reasoning Models | Not Relevant | Experiment | Score: 5.5 | http://arxiv.org/abs/2611.41720v1
8. Training-Time Partial Visual Evidence in World-Action Models: An Empirical Study | Not Relevant | Experiment | Score: 5.5 | http://arxiv.org/abs/2611.41666v1
9. Scaffold3D: SfM-Conditioned Pointmap Prediction for Multi-View 3D Reconstruction | Not Relevant | Experiment | Score: 5.0 | http://arxiv.org/abs/2611.41905v1
10. Terrain-Grounded Imagination: A Recipe for Training Perceptive Legged Locomotion through a World Model | Not Relevant | Unclear | Score: 5.0 | http://arxiv.org/abs/2611.41771v1
