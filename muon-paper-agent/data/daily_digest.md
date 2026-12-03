# Daily Muon Paper Digest

## Top Highlights

1. TorchTangents: An Accessible Bridge for Architecture-Preconditioned Optimizers
Authors: Joshua DeOliveira, Elke Rundensteiner
Link: http://arxiv.org/abs/2612.03000v1
Category: Muon-Adjacent Experiments
Paper type: Experiment
Relevance score: 13.5
Abstract: Standard gradient descent operates natively in parameter space, remaining mathematically blind to a neural-network's particular architecture or to intra-layer parameter interactions. Recent optimization strategies, such as Muon, have demonstrated success by altering this dynamic and enforcing layer-wise spectral constraints to enable the early amplification of weak signals that would otherwise be dominated by batch noise. In this paper, we aim to go beyond Muon and further posit that explicit architecture-preconditioned optimization is an intriguing frontier for stabilizing wide minima. However, there exists currently a gap between how to extract meaningful architectural biases useful for preconditioning training. We propose NTK-related architectural properties could serve as a promising family of signals to utilize as a training preconditioner. To achieve this, we introduce TorchTangents, a PyTorch-native engine designed to bridge infinite-width neural tangent kernel theory with finite-width empirical optimization. The library introduces an API to dynamically convert standard network layers into their mathematically exact infinite-width kernels without requiring architectural rewrites, and in turn, serves as a new foundation upon which architecturally-preconditioned optimizers can be built from. We empirically demonstrate TorchTangents' parity within $0.01\%$ of the existing JAX-based neural-tangents NTK library, as well as superior performance in uncompiled execution. TorchTangents is available at: https://github.com/deoliveirajoshua/torchtangents

2. Native Autoregressive Few-step Video Diffusion Model
Authors: Haoyu Wu, Weiyang Jin, Sijin Chen, Jun-hao Zhuang, Yaowei Li, Zihan Su
Link: http://arxiv.org/abs/2612.04334v1
Category: Muon Core
Paper type: Theory + Experiment
Relevance score: 9.5
Abstract: We study whether we can train a native autoregressive video generation model without bidirectional pretraining. Video is a causal visual representation for temporal evolution, yet the common practice of training autoregressive video generators starts from a bidirectional pretrained model, requiring an additional ODE-init stage to bridge the gap between bidirectional and AR models, yielding suboptimal performance. Our method introduces (1) multi-step autoregressive video pretraining with an independent KV writer and Decoupled Muon optimizer for faster convergence and better performance; and (2) Causal Score Distillation (CSD) that removes the need for a bidirectional score model in few-step distillation. For image-to-video generation on UCF-101, our NAR consistently outperforms the bidirectional model by 21.5% and bidirectional-teacher-forcing training by 24.2% in FVD. Evaluated on VBench text-to-video generation, our NAR outperforms Wan2.1-1.3B and MAGI-1-4.5B, and is comparable to Causal Forcing. To the best of our knowledge, we present the first complete native autoregressive video pipeline from pretraining to few-step distillation, achieving high-quality, few-step video generators.

3. U-MVP: Encode Locally, Decode Globally for Feed-Forward 3D Gaussian Splatting
Authors: Seungkwon Yang, Gyeongjin Kang, Hwasik Jeong, Byeongjin Kang, Hyeongbhin Cho, Eunbyung Park
Link: http://arxiv.org/abs/2612.04098v1
Category: Not Relevant
Paper type: Theory + Experiment
Relevance score: 6.5
Abstract: Multi-view transformers for feed-forward 3D reconstruction must jointly solve two tasks. They need to extract precise per-view features and reason about cross-view geometric correspondences. Existing architectures distribute cross-view attention across the network without distinguishing the roles of individual layers, leaving each layer to handle both objectives together. We revisit this design through a layer-wise probing analysis of feed-forward geometry transformers and observe that trained models tend to divide these two roles across layers. Early layers tend to specialize in per-frame feature extraction, while spatial cognition and cross-view reasoning emerge predominantly in later layers. This suggests that separating the two roles across the network can allocate compute more effectively. Building on this observation, we propose U-MVP, a U-shaped multi-view transformer for feed-forward 3D Gaussian Splatting that reflects this structure in the architecture itself. The encoder applies frame-wise attention to preserve per-view detail, the decoder introduces multi-view attention for cross-view geometric reasoning, and skip connections fuse the two streams so that appearance and geometry are recombined at decoding time. To scale to dense view regimes, we replace several global interaction blocks at the bottleneck with a grouping and swapping scheme that preserves cross-view information flow at lower cost. U-MVP performs competitively with feed-forward and optimization-based baselines across a wide range of view settings, generalizes to unseen datasets, and achieves strong results on 3D reconstruction and novel view synthesis. Project page: https://yang-gwon2.github.io/UMVP/

4. Where to spend scene tokens in 3D large multimodal models
Authors: Guofeng Mei, Qinfeng Xiao, Wentao Qu, Zanxi Ruan, Chenhan Jiang, Bo Yang
Link: http://arxiv.org/abs/2612.03825v1
Category: Not Relevant
Paper type: Experiment
Relevance score: 6.5
Abstract: 3D large multimodal models compress dense point clouds into a limited number of scene tokens. Geometry- and objectness-based tokenizers allocate these tokens independently of the instruction, although different instructions require detail in different regions. Inspired by foveal vision, we introduce Fovea3D, an instruction-conditioned scene tokenizer that preserves fine detail in relevant regions while retaining the surrounding scene as coarse context. A lightweight steering stream estimates region relevance from the instruction and frozen multiscale 3D features. This relevance guides the merging of whole superpoints along a Hilbert curve, adapting the spatial extent of scene tokens to the instruction within a fixed budget. During training, object annotations supervise both relevance prediction and the language model's attention to tokens containing the related objects, with targets computed from the superpoints grouped into each token. Experiments on six benchmarks show that Fovea3D achieves superior performance in referring segmentation, dense captioning, and question answering. Detailed ablations validate the efficacy of our designs, demonstrating that under a fixed token budget, Fovea3D retains more instruction-relevant scene information, with gains widening as the budget shrinks.

5. Inferring cognitive profiles with cognition-conditioned deep inverse planning
Authors: Sounak Banerjee, Deepak Edakkattil Gopinath, Bonnie Yang, Emily Sumner, Guy Rosman, Eugene Vinitsky
Link: http://arxiv.org/abs/2612.04336v1
Category: Not Relevant
Paper type: Theory + Experiment
Relevance score: 5.5
Abstract: Bounded rationality proposes that humans think and act as best they can given limited cognitive resources. For example, to solve complex problems, people routinely engage in subtasking, in which they chain together solutions to simpler subtasks. But the boundedly rational solution to a task depends on a person's cognitive profile, the individual factors that determine what they find rewarding or cognitively effortful. This makes it hard to use bounded rationality to analyze human behavior in naturalistic tasks, as it requires computing optimal solutions under many different candidate profiles. Our method, cognition-conditioned deep inverse planning (CCDIP), addresses this by training a single hierarchical policy that takes cognitive parameters as input and yields tractable action likelihoods. By inverting this forward model, we can then recover people's subtasking strategies and cognitive profiles from their behavior. In simulation, CCDIP recovers parameters of agents with known profiles. On a new dataset of participants performing a driving task (N = 39, ~345,000 timesteps), CCDIP shows that attentional factors are needed to explain behavior and reveals stable individual differences in cognitive parameters. CCDIP thus offers a route to theory-driven, interpretable cognitive modeling in naturalistic tasks where traditional approaches do not scale.

## Additional Papers

6. Who Should Share a Scale? Correction-Aware Token Regrouping for Multimodal KV Cache Quantization | Not Relevant | Experiment | Score: 5.5 | http://arxiv.org/abs/2612.04275v1
7. SparkStreamer: A unified acceleration framework for streaming audio-visual generation | Not Relevant | Unclear | Score: 5.5 | http://arxiv.org/abs/2612.04263v1
8. Synchro: Learning a Unified Video World Model with View-Time Autoregression | Not Relevant | Unclear | Score: 5.5 | http://arxiv.org/abs/2612.04228v1
9. LoP3R: Long Sequence Panoramic 3D Reconstruction | Not Relevant | Experiment | Score: 5.0 | http://arxiv.org/abs/2612.04356v1
10. Fast and Adaptive Visual Memory for Video and World Models | Not Relevant | Experiment | Score: 5.0 | http://arxiv.org/abs/2612.04174v1
