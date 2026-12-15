# Daily Muon Paper Digest

No strong matches today. Showing the best available 10 candidates.

## Top Highlights

1. GeoPilot: Pretrained Geometry Transformers as Endpoint Predictors for Iterative 3D Reconstruction
Authors: Qianliang Wu, Yaqing Ding, Guangwei Gao, Weiping Ding, Jianjun Qian
Link: http://arxiv.org/abs/2612.22227v1
Category: Not Relevant
Paper type: Experiment
Relevance score: 6.5
Abstract: Pretrained geometry transformers learn strong geometric priors for estimating camera poses and scene geometry from multiple images in a single forward pass. Can these same priors guide iterative refinement of the reconstruction? We introduce \textbf{GeoPilot}, which turns a frozen geometry transformer into a camera pose endpoint predictor. At each iteration, we use the current poses to transform local point maps into a common coordinate frame. We encode the resulting 3D coordinates as additional rotations in the positional encoding of cross-view attention. Given the images and this geometric feedback, the transformer predicts target poses. A separate sampler updates the current poses using these predictions. We analyze how geometric feedback and successive endpoint predictions affect pose refinement. We evaluate GeoPilot on camera pose estimation and multi-view reconstruction across multiple benchmarks. We test how Pi3 responds to changes in the input geometry and where to apply feedback in Pi3 and VGGT. With Pi3, we compare seven deterministic and stochastic samplers on uniform and nonuniform time grids and vary the number of predictor calls. Our experiments show that different sampling trajectories can lead to different endpoint predictions, even with the same input images and pretrained weights. These findings suggest that pretrained geometry transformers can serve as endpoint predictors for iterative reconstruction without additional training.

2. AuxGeoWAM: Auxiliary Geometry Denoising for World Action Models
Authors: ZhiYuan Feng, Zhenhua Liu, Yu Deng, Jianfeng Xiang, Sicheng Xu, Qixiu Li
Link: http://arxiv.org/abs/2612.21728v1
Category: Not Relevant
Paper type: Experiment
Relevance score: 6.5
Abstract: World action models (WAMs) learn robotic manipulation through joint visual prediction and action generation. Yet reconstructing scene appearance does not explicitly constrain the relative 3D positions of the gripper, the object, and the placement target. A depth error of just a few centimeters can lead to a missed grasp or a misplaced object. Geometry can provide complementary supervision, but studying it through estimated targets can conflate the effect of supervision with reconstruction errors. We build on high-quality geometric supervision to study its contribution to policy learning while limiting the influence of estimation errors. In simulation, we construct these targets from ground-truth depth. Our method, AuxGeoWAM, adds an auxiliary geometry diffusion transformer that denoises current and future XYZ point maps conditioned on the backbone's visual features. Fixed asymmetric attention allows geometry to read visual features but prevents the policy from reading geometry tokens throughout training. Geometric gradients thereby supervise the backbone without creating a forward dependency on the auxiliary branch. Removing the branch at inference preserves the original inputs and inference architecture, avoiding additional requirements for accurate geometric observations at deployment. AuxGeoWAM achieves 99.25% success on LIBERO and 93.17% on RoboTwin 2.0. On LIBERO-Plus, the LIBERO-trained policy outperforms Fast-WAM-Joint by 6.35 percentage points without adaptation. With Clean-only training on RoboTwin, the gains over the same baseline are 6.80 points on Random and 6.46 on Clean. Across four real-world pick-and-place tasks, AuxGeoWAM achieves 75.0% success, 22.5 percentage points above the strongest evaluated baseline. Ablations compare ground-truth XYZ and teacher features under head-only and three-view supervision.

3. KV-Cheese: Proactive Learned KV Eviction for Long-Horizon Agents
Authors: Wenhui Sun, Ming Zhao, Jianhua Lu
Link: http://arxiv.org/abs/2612.22802v1
Category: Not Relevant
Paper type: Unclear
Relevance score: 5.5
Abstract: In long-horizon tool-using agents, exploratory reasoning and tool observations typically occupy over two-thirds of resident context, exhausting GPU memory and triggering prefix-cache thrashing in local multi-session serving. While architectural compression and quantization reduce per-token KV footprint, attention caches still grow with trajectory length, and training-free eviction heuristics often inflate model turns and tool calls even when final pass rate appears unchanged. We introduce KV-CHEESE, co-designing proactive learned KV eviction with a low-intrusion sparse serving runtime. A lightweight Dual-Delta controller tracks episode history and committed removals in constant-size recurrent memory, while the runtime preserves logical prefix reuse, continues decoding without re-prefill, and asynchronously reclaims freed physical slots. Across SWE-Bench Pro V2 while evicting roughly 60% of the KV cache, KV-CHEESE matches FULL-KV pass rate with modest trajectory overhead, avoiding most of the extra turns, tool calls, and context growth incurred by training-free eviction heuristics. In multi-turn serving, converting evicted KV directly into reusable capacity without re-prefill raises peak throughput by around 40% over an elastically pooled no-eviction baseline, nearly doubling FULL-KV peak throughput, and delivers nearly $3\times$ higher full-batch solved-task throughput than FULL-KV on Hard-51.

4. SOLID: Slot-Oriented Learning with Instance Denoising for Vehicle Routing Problems
Authors: Loc Nguyen, Nguyen Khanh Long, Nguyen Tran Minh Nhat, Pham Vu Tuan Dat, Long Doan, Vu Gia Nam
Link: http://arxiv.org/abs/2612.22716v1
Category: Not Relevant
Paper type: Experiment
Relevance score: 5.5
Abstract: Vehicle Routing Problems (VRPs) arise across many real-world constraint combinations. Recent neural combinatorial optimization approaches perform well on individual variants but often fail to generalize across unseen constraint combinations. We hypothesize that existing neural decoders entangle local feasibility signals (current vehicle state) with global structural signals (spatial organization of the instance), tying learned decisions to the training constraint set. We introduce SOLID (Slot-Oriented Learning with Instance Denoising), which separates these signals through a dual-pointer decoder with capped score-level gating. Node embeddings are compressed into routing-region representations via Slot Attention for global structure, paired with a node pointer for local feasibility. An auxiliary denoising objective regularizes the slots during training and is discarded at inference with no added cost. Across 16 VRP variants, including combinations unseen during training, SOLID consistently outperforms strong baselines, especially out-of-distribution. These results suggest that explicitly separating signals improves the generalization of neural routing models.

5. HyMFU-Net: Fuzzy Uncertainty-Aware Hybrid Feature Fusion for Multispectral Classification
Authors: Kamalesh Panda, Adyasa Patnaik, Soumya Ranjan Nayak
Link: http://arxiv.org/abs/2612.22376v1
Category: Not Relevant
Paper type: Experiment
Relevance score: 5.5
Abstract: Accurate land-use and land-cover classification from satellite imagery supports a range of environmental monitoring tasks. Models that rely on a single feature representation may struggle to capture the diverse spatial and spectral patterns present in multispectral data. We propose a hybrid, multi-branch architecture that addresses this limitation. A ResNet-50 convolutional network and a Swin-Tiny transformer jointly extract global features, which are fused into a joint representation. Three specialized branches process the input in parallel: a morphological branch captures structural patterns, a graph attention network models relationships among SLIC superpixels, and a learnable wavelet branch extracts frequency information. Each specialized branch output is modulated by an independent learned sigmoid gate before being combined with the global representation. Monte Carlo Dropout provides predictive uncertainty estimates, which are passed along with the combined features to a fuzzy classification layer with 32 rules and Gaussian, Sigmoid, and Triangular membership functions. Evaluated on the 13-band EuroSAT multispectral dataset, the proposed model achieves an overall accuracy of 98.42%. These results indicate the potential of combining complementary feature representations with uncertainty-aware classification for satellite image classification.

## Additional Papers

6. HGS-Former: Hodge-Filtered Simplicial Reasoning and 2D Gaussian Splatting for Single-Image Deraining | Not Relevant | Experiment | Score: 5.0 | http://arxiv.org/abs/2612.22742v1
7. ScaleMore: Scaling Object Motion Representations for Robotic Manipulation | Not Relevant | Experiment | Score: 5.0 | http://arxiv.org/abs/2612.22658v1
8. ALiCE: Asymmetric Encoders for Composed Image Retrieval in Locked Spaces | Not Relevant | Experiment | Score: 5.0 | http://arxiv.org/abs/2612.22649v1
9. BCA: Bidirectional Causal Attention | Not Relevant | Unclear | Score: 5.0 | http://arxiv.org/abs/2612.22625v1
10. DriveRSI: Recursive Self-Improvement of World Action Models for End-to-end Autonomous Driving | Not Relevant | Experiment | Score: 5.0 | http://arxiv.org/abs/2612.22613v1
