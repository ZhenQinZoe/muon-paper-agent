# Daily Muon Paper Digest

No strong matches today. Showing the best available 10 candidates.

## Top Highlights

1. StreamViT-Prune: Causal Token Reduction Inside Vision Transformers for Efficient Streaming Video-LLMs
Authors: Jialong Xue, Junhao Du, Xuan Huang, Guo Lu
Link: http://arxiv.org/abs/2612.05508v1
Category: Not Relevant
Paper type: Experiment
Relevance score: 4.0
Abstract: Streaming video large language models (Video-LLMs) encode every arriving frame through all ViT layers, making visual encoding a bottleneck in online inference. Recent methods reduce this cost inside the ViT by reusing features from earlier frames, but a reused feature may no longer match the current frame. We introduce StreamViT-Prune (SVP), a training-free framework that performs causal token pruning inside the ViT. Since visual information from previous frames is already maintained in the streaming context, only tokens that are important within the current frame or novel relative to recent frames require further encoding. At selected ViT layers, SVP therefore scores tokens by attention importance and temporal novelty, retaining the top-scoring ones and progressively shortening the sequence processed by later layers. After the multimodal projector, spatial-aware weighted pooling reduces the retained candidates to the final LLM token budget while preserving spatial coverage. Across five benchmarks and two Video-LLM backbones, SVP achieves state-of-the-art average accuracy among training-free token compression methods at every tested budget. At a 10% token budget on LLaVA-OneVision-7B, it reduces visual GFLOPs by 23.5% and ViT encoding latency by 18.4%.

2. Padding Picks a Corner: Understanding and Mitigating the Corner Sink in Hierarchical Vision Transformers
Authors: Ziang Fu, Yanbin Liu, Xiaolin Zhang, Bao Trung Nguyen, Xin Yu, Ling Chen
Link: http://arxiv.org/abs/2612.05489v1
Category: Not Relevant
Paper type: Unclear
Relevance score: 4.0
Abstract: High-norm outliers and attention sinks in plain ViTs have been well studied and motivated register-based approaches. Hierarchical ViTs (HViTs) improve efficiency through progressive spatial reduction and convolutional operators, but how these architectural choices shape sink behavior remains less understood. In this paper, we uncover a distinct phenomenon, the Corner Sink: HViTs with padded downsampling consistently develop a high-norm token at the top-left corner across inputs and architectures. To understand this behavior, we conduct a controlled study of PVTv2 and trace its lifecycle from corner-feature formation to attention-sink selection. We find that asymmetric padding exposure induces padding-sensitive convolutional responses that progressively form and amplify a shared corner component. A learned query bias then selects this component as a persistent attention sink. We further show that corner-feature formation and sink selection are distinct but connected. Based on this insight, we introduce two complementary training-free interventions. Dual-Padding Register (DPR) separates the sink from spatial features, while Informative Value Readout (IVR) makes its readout image-dependent. DPR suppresses corner dominance across diverse HViTs and yields cleaner spatial representations. Combined with IVR, it improves frozen-backbone segmentation and depth estimation while largely preserving classification accuracy.

3. Reading Point Tracks from Frozen Video Diffusion Transformers
Authors: Luca Scharr, Paolo Favaro
Link: http://arxiv.org/abs/2612.05472v1
Category: Not Relevant
Paper type: Experiment
Relevance score: 4.0
Abstract: We show that readout design substantially improves point tracking from frozen video diffusion transformers, without training a tracking network. Our readout combines confidence-weighted attention heads, bilinear source sampling, local position decoding and visibility estimation from one transformer block. All settings are selected on 20 labelled synthetic clips and transferred unchanged to real videos. CogVideoX-2B reaches 45.21 average Jaccard (AJ) on TAP-Vid DAVIS and 44.00 on Kinetics. Evaluating released HeFT on the same videos, queries and checkpoints with the official TAP-Vid first-query metric establishes gains on both benchmarks for CogVideoX and Wan, including +18.62 and +12.77 AJ on Kinetics. Controlled ablations on both backbones show why localisation improves: bilinear source sampling and local decoding reinforce each other, and most of the local-decoding gain comes from predicting positions between token centres. On CogVideoX, confidence weighting further improves head aggregation, whereas tested block combinations give no clear gain on the synthetic selection set. Across six checkpoints from three generator families, larger models do not consistently improve tracking under this readout. Our readout improves zero-shot correspondence estimation while keeping the video generator frozen.

4. When Action History Overrides Vision: Understanding and Mitigating Late-Layer Copying in Multimodal Game Agents
Authors: Zhecheng Hu, Yuanyi Xu, Siyu Li, Zhixu Li, Wei Wang
Link: http://arxiv.org/abs/2612.05412v1
Category: Not Relevant
Paper type: Unclear
Relevance score: 4.0
Abstract: Vision-language-action (VLA) agents in 3D games condition each step on recent video frames and their own past actions to sustain motion across occlusions. When the scene changes abruptly, however, those past actions can override current vision: in Minecraft, an agent can note that a target vanished and still emit repeated attack commands. Studying three open VLA backbones from 2B to 9B parameters, we find that late hidden states still linearly encode visual target direction, yet a small set of late Softmax attention heads drives stale-action repetition. On identical camera-turn clips in fine-tuned OpenHA-7B, swapping those heads' outputs from a conflicting history induced 19 of 20 wrong-way turns, while the reverse swap restored all 20 turns. To suppress stale copying without freezing other action channels, we train LoRA adapters on paired histories with counterfactual loss masked to the changing channel. Under matched budgets, transition accuracy improves across all three backbones, and OpenHA-7B solves 21 of 27 closed-loop Minecraft worlds versus 12 for authentic-history training. In ViZDoom, a Minecraft-trained GameScaling-2B adapter cuts empty-air firing from 51.1% to 4.6% without Doom fine-tuning.

5. Graph2Road: Remote Sensing Image Generation in Overpass Scenes Guided by Road Graphs
Authors: Pan Yin, Haotong Cai, Shuai Yang, Datao Tang, Yuntao Shou, Hao Wang
Link: http://arxiv.org/abs/2612.05330v1
Category: Not Relevant
Paper type: Experiment
Relevance score: 4.0
Abstract: Overpasses are among the most complex structures in road networks, yet paired satellite imagery and road graphs of overpass scenes remain scarce, as multilevel occlusion makes road graph annotation costly. Generating satellite imagery from road graphs offers a scalable alternative, but existing remote sensing generators rely on two dimensional conditions such as masks and edge contours, which cannot distinguish a crossroad from an overpass sharing the same footprint. In this paper, we propose Graph2Road, a framework that generates remote sensing imagery of overpass scenes guided by road graphs, whose explicit connectivity resolves this topological ambiguity. First, we construct RoadGen, a dedicated dataset centered on overpasses that pairs satellite images with road masks, local road graphs, and captions. Second, we design the Graph Spatial Encoder (GSE), which encodes local road trajectories and crossing connectivity into edge and relation tokens that participate in the joint attention of a diffusion transformer. Third, since road graphs do not specify which road passes above, we propose Overpass Structure Optimization (OSO), a crossing weighted preference optimization method that steers the generator toward physically plausible overpass structures. Experiments show that Graph2Road generates more realistic overpass-scene imagery and preserves road-network topology more faithfully than state-of-the-art methods.

## Additional Papers

6. Look Again, Then Trust: Question-Conditioned Zooming for Low-Resolution VLM Inference | Not Relevant | Unclear | Score: 4.0 | http://arxiv.org/abs/2612.05322v1
7. Continual Concept Erasure and Restoration of Diffusion Models | Not Relevant | Experiment | Score: 4.0 | http://arxiv.org/abs/2612.05275v1
8. Adaptive Synchronous Text Stream Refinement via Monotonic Latency-Aware Training | Not Relevant | Experiment | Score: 4.0 | http://arxiv.org/abs/2612.05245v1
9. Belay That Token: Free Spatial Priors for Semi-Supervised Hierarchical Multi-Label Classification | Not Relevant | Experiment | Score: 4.0 | http://arxiv.org/abs/2612.05239v1
10. GaussPilot: Querying Gaussian Futures for End-to-End Autonomous Driving | Not Relevant | Experiment | Score: 4.0 | http://arxiv.org/abs/2612.05215v1
