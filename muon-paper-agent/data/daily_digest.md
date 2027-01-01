# Daily Muon Paper Digest

## Top Highlights

1. When Momentum Becomes Stale: Avoidable Forgetting in Muon at Language Model Data Switches
Authors: Yanxi Xu, Geng-Ming Jiang
Link: http://arxiv.org/abs/2612.10927v2
Category: Muon Core
Paper type: Theory + Experiment
Relevance score: 20.0
Abstract: Staged pretraining changes the data mixture at known boundaries, but the optimizer's momentum still summarizes the previous mixture. We study what this stale momentum does under Muon when a data source is removed. Its share of the update input decays geometrically, but its effect on the update lasts far longer: ten updates after a web-to-Python switch at width 2048 the stale part is about a third of the input yet changes the update by about the update's full norm, whereas under normalization alone its effect would stay at its input share. In our main configuration Muon also forgets the removed web text more than AdamW at equal progress on code. We trace the persistence to Muon's orthogonalization: finite Newton--Schulz iteration saturates the response to strong stale directions, so the stale contribution stays long while the stale input shrinks, and a proposition for orthogonal blocks makes both regimes precise. Interventions support this: in four models, shrinking the stored momentum is much weaker than shrinking its contribution to the update, and a pre-registered counterfactual that changes only how fast the stale contribution's length decays recovers about 60\% of the benefit of clearing. In practice, clearing only Muon's matrix momentum at the switch, a known zero-cost operation, lowers endpoint web loss by about 0.13 nats per token without hurting code loss and holds on public checkpoints from 360M to 7B parameters, most clearly when a source is removed completely. Lowering $β$ from 0.95 to 0.8 at the switch forgets even less: at no cost on the new source on SmolLM2-360M, and for 0.02 nats in our width-512 model over a whole anneal (under 0.01 if limited to 100 updates). A smaller learning rate does not reproduce this. Automatic switch detection failed, so both remedies need a known boundary. Main claims were pre-registered.

2. Rather Than Enforcing Gaussianity, Optimize Noise with Muon
Authors: Jisung Hwang, Heeyeon Hwang, Minhyuk Sung
Link: http://arxiv.org/abs/2612.50115v1
Category: Muon Core
Paper type: Experiment
Relevance score: 16.0
Abstract: We show that pretrained generators do not need Gaussian noise, and that what does break them leads noise optimization to Muon. Optimizing the initial latent of a diffusion or flow model can raise a reward while degrading the sample, and existing methods counter this by enforcing Gaussianity. Yet across four generators, two-valued noise can work as well as Gaussian noise, while merely rearranging the same token vectors into a coherent pattern can ruin a sample. No known statistic reliably certifies that a latent is free of such patterns. Optimization, however, starts from Gaussian noise, so they can only enter through the updates. There, even an incomplete statistic is useful, because patterns are hard to remove once accumulated but can be weakened one update at a time. We therefore filter each update, not the latent. The simplest such filter, equalizing the update's singular values, turns out to be exactly Muon's orthogonalization, from an entirely different context yet effective here for a new reason. In our experiments across generators and rewards, this drop-in optimizer, named NoiseMuon, improves on prior methods without a Gaussianity penalty or projection.

3. Regret-Minimax Clipping under Unknown Gradient Noise
Authors: Elioth Sanabria
Link: http://arxiv.org/abs/2612.49485v1
Category: Muon Core
Paper type: Theory
Relevance score: 13.5
Abstract: We study how a first-order optimizer should turn noisy observations into bounded coordinate steps when the noise scale is unknown, and give a regret-minimax theory. With a known scale, the one-observation value is $1/2$, attained by clipping; with an unknown scale, it is $1$ for one observation and $3\sqrt{3}/8$ for two i.i.d. observations. The scale-free paired response $(X+Y)/(|X|+|Y|)$ attains the two-observation value and gives $1/2$ under symmetric noise, while the minimax rule is not unique: under heterogeneous symmetric noise the paired response progresses where $\operatorname{sign}(X+Y)$ stalls. An asymmetry barrier holds: every known-scale minimax rule lies in a quadratic band, and a single two-point skew law makes all such rules point uphill for gradients below $(\sqrt{5}-2)σ$, with an odd soft clip attaining the threshold. Extending the regret criterion to spectral constraints, we derive a minimax row-preconditioned polar update under uncertainty about row signs. Scale invariance and monotonicity characterize a family of power-law preconditioners, motivating Rhea, a row-wise RMS-preconditioned Muon optimizer. In a 100M-parameter BPE TinyStories study with three seeds, Rhea reaches 1.2030 at 1B tokens versus 1.2077 for Muon and 1.2450 for AdamW, and is lowest at both the 500M and 1B checkpoints.

4. GRC-DM: Geometry-Robust Conflict-Aware Decision-Making for Unsignalized Intersections
Authors: Ashraful Alam Khan, Ibrahima Mamoudou, Shahriar Hasan, Md Azam Hossain, Abu Raihan Mostofa Kamal
Link: http://arxiv.org/abs/2612.50878v1
Category: Not Relevant
Paper type: Experiment
Relevance score: 9.5
Abstract: Deep reinforcement learning policies for connected and automated vehicles navigating unsignalized intersections often transfer poorly to unseen geometries. One reason is that they learn to map a state to an action, and states based on Cartesian vehicle positions can change with the intersection layout. Moreover, when the states of the surrounding vehicles are concatenated, listing the same vehicles in a different order can change the decision. To address both problems, this pa- per proposes Geometry-Robust Conflict-Aware Decision-Making (GRC-DM), a single-agent framework with a three-stage state representation. First, each potential conflict is described by the Frenet (path-based) distances of the ego vehicle and a neighbor to their shared conflict point, their velocities, and their move- ment intentions. The most relevant neighbors are then selected and aggregated through ego-conditioned cross-attention into a permutation-invariant state. To test the generalization, the policy is trained in simulation on one orthogonal, single-lane four-way intersection and evaluated zero-shot on five unseen geometries under six traffic-demand scenarios. GRC-DM achieves the lowest collision rate of all compared policies on every unseen geometry, with a mean (0.28%) close to that on the training geometry (0.33%). In contrast, with Cartesian positions instead of Frenet distances, the collision rate rises from 0.17% on the training geometry to 5.42% on the unseen ones. However, the safety of GRC-DM comes at the cost of efficiency, with 12.9% timeouts on the unseen geometries. These results indicate that, for this intersection class, generalization can be achieved through the state representation, without training on multiple geometries.

5. TwinRecon: Unposed Generative Reconstruction via Coupled Shape-Pointmap Diffusion
Authors: Jinjian Zhao, Jiahao Chang, Yushuang Wu, Xianzu Wu, Yan-Pei Cao, Zi-Xin Zou
Link: http://arxiv.org/abs/2612.50274v1
Category: Not Relevant
Paper type: Experiment
Relevance score: 6.5
Abstract: Reconstructing 3D objects from sparse, unposed multi-view images requires accurate camera pose recovery grounded in visible pixels and global generative priors to complete unobserved regions. Recent hybrid pipelines condition 3D diffusion models on features extracted from unposed, feed-forward reconstructors. However, treating dense 2D-3D correspondences as decoupled, static conditions leads to inherent coordinate inconsistencies. This separation necessitates brittle, multi-stage alignment processes and precludes deep spatial synchronization between the estimated poses and the generated geometry. We introduce TwinRecon, a generative framework that reformulates sparse, unposed 3D reconstruction as the joint diffusion of 3D canonical geometry and dense pixel-aligned pointmaps. By explicitly modeling view-dependent observations and 3D generation within a shared canonical space, TwinRecon enables a mutually reinforcing generation process. We achieve this via a dual-branch Diffusion Transformer (DiT) equipped with shared self-attention and modality-specific conditioning. Throughout the denoising trajectory, pointmaps anchor the geometry to localized pixel-level evidence, while the global 3D geometry prior provides structural coherence and enforces cross-view consistency. This coupled evolution ensures the recovered geometry is precisely synchronized with the input pixels, yielding robust camera pose recovery via standard PnP optimization. Extensive experiments on OmniObject3D and Dora-bench demonstrate that TwinRecon establishes a new state-of-the-art in both geometric fidelity and pose accuracy. Furthermore, our generated pointmaps serve as a robust primitive for downstream graphics tasks, enabling seamless texture baking and instance-level scene composition from in-the-wild inputs.

## Additional Papers

6. From Pixels to Features: Rethinking Visual Compression for Multimodal Embeddings | Not Relevant | Experiment | Score: 5.5 | http://arxiv.org/abs/2612.50987v1
7. Estimating Chart Difficulty in Vertical Scrolling Rhythm Games: A Case Study of osu!mania | Not Relevant | Unclear | Score: 5.5 | http://arxiv.org/abs/2612.50971v1
8. LoFaR: Understanding RoPE and Extending Models Far Beyond Their Training Length Efficiently | Not Relevant | Experiment | Score: 5.5 | http://arxiv.org/abs/2612.50938v1
9. CATCH: Conservative Analytic Tile Coverage Hierarchy for Nonlinear 3D Gaussian Splatting | Not Relevant | Theory + Experiment | Score: 5.0 | http://arxiv.org/abs/2612.51075v1
10. The Language Model Proposes, the Swarm Refines: Automated Design of Optimization Algorithms | Not Relevant | Experiment | Score: 5.0 | http://arxiv.org/abs/2612.50818v1
