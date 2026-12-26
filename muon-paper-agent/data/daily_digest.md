# Daily Muon Paper Digest

## Top Highlights

1. AXEL: Axial Attention with Centered Linear Compensation for Efficient Video Diffusion
Authors: Junbo Niu, Zhongyue Shi, Pengyiang Liu, Yifei Xia, Jiepeng Zhou, Bohan Zeng
Link: http://arxiv.org/abs/2612.41284v1
Category: Muon-Adjacent Theory
Paper type: Theory
Relevance score: 4.5
Abstract: Sparse attention reduces diffusion latency in long-sequence generation, but existing methods often cannot achieve very high sparsity at practical video sequence lengths, while their computational cost still scales quadratically. Some approaches further reduce computation by restricting attention to local windows, but the resulting artificial boundaries introduce visible grid-like artifacts and substantially degrade generation quality under resolution extrapolation. In this paper, we present AXEL, a lightweight dual-branch attention mechanism that achieves near-linear computational cost while preserving the generation quality and resolution extrapolation capability of full softmax attention. Its WHT branch factorizes three-dimensional self-attention into sequential one-dimensional softmax attention along the width, height, and temporal axes for video-wide information propagation, while a parallel Centered Linear branch provides direct low-rank global interactions to compensate for the expressiveness constraints of axial factorization. Additionally, to overcome the quality limitations of few-step models obtained by directly applying DMD after SFT, we introduce Short-Rollout Distillation (SRD), which aligns student and teacher denoising predictions at states visited during short student rollouts. This low-cost intermediate stage provides a stronger initialization for DMD and improves final generation quality. Finally, AXEL achieves up to a $92\times$ end-to-end denoising speedup over the 50-step dense-attention baseline while preserving generation quality and resolution extrapolation capability, and can denoise a Wan 2.1-14B-480p video in under 5 s on a single H800 GPU.

2. DaCapo: Unified Real-Time Character Replacement for Minute-Scale Videos
Authors: Shengrong Gu, Peiyan Guan, Yequan Bie, Duo Li, Quande Liu, Xi Chen
Link: http://arxiv.org/abs/2612.41409v1
Category: Not Relevant
Paper type: Unclear
Relevance score: 5.0
Abstract: Video character replacement swaps people in a source video for reference identities while preserving motion, lighting, bystanders, and lip sync. Existing methods typically operate on short clips of 5-10 s and struggle to scale due to costly bidirectional attention, scarce paired long-video training data, and exposure bias in autoregressive generation. To address these challenges, we present DaCapo, an end-to-end, mask-free, and pose-free framework built around sparse anchoring and streaming synthesis, achieving minute-scale replacement from short-clip training. Within a single DiT adapted by one unified IC-LoRA, reference-guided anchoring establishes target identity anchors on keyframes, while source-guided temporal synthesis propagates the edit across successive video chunks conditioned on the anchor, the unmasked source stream, and its own history. Task-specific 3D RoPE layouts support this decoupled design, allowing target identity editing and background preservation to be coordinated without masks or pose skeletons. To bridge short-clip training and long-horizon inference, we combine reverse-paired real supervision, history corruption, and periodic anchor refresh to improve supervision quality and alleviate exposure bias. Finally, we pair four-step DMD with stage-aligned history conditioning and wavefront scheduling to emit one chunk per concurrent forward round after pipeline fill, reaching real-time 768p generation.

3. RSI-Galaxy: Evolve, Scale and Internalize Harness for General Agents
Authors: Yingxin Li, Mingqiao Liu, Kaiyu Jiang, Yiyang Fan, Muxi Diao, Lele Yang
Link: http://arxiv.org/abs/2612.41368v1
Category: Not Relevant
Paper type: Theory + Experiment
Relevance score: 5.0
Abstract: Reliable execution of long-horizon LLM agents in complex tool-use environments depends decisively on the surrounding agent harness - the scaffold governing prompts, planning, tools, memory, and context engineering. We address this in RSI-Galaxy (Evolve, Scale and Internalize Harness for General Agents), a recursive self-improvement framework unifying three coupled stages. First, Evolve pins invariant mechanics in a plug-and-play Fixed Main Loop and optimizes five selectively activated modules - Prompt, Plan, Tool, Memory, and Compact - per task via a bounded Generate $\to$ Analyze $\to$ Evolve loop. Second, Scale aggregates 1,000+ open-source Model Context Protocol (MCP) services into the verifiable RSI-Task Galaxy (10,000+ tasks) and grows a combinatorially diverse RSI-Harness Galaxy. Third, Internalize performs train-time harness distillation, converting diverse, high-efficiency passing traces - including hard cases unreachable by static retries - into one general agent via supervised fine-tuning. At test time on DeepSeek-V4.1-Flash-1017, plug-and-play evolution atop ReAct lifts AutomationBench (+6.33 pp), MCPMark Verified (+5.51 pp), and SkillsBench (+4.79 pp), and reproduces gains on Codex (avg. +4.48 pp), concentrated on non-Easy tasks. At collection scale, bounded evolution lifts training-pool coverage from 52.4% at $h_0$ to 79.5% (+27.1 pp across $h_1$--$h_5$, vs. 47.8% for static harness pass@4; 65.4% on 0/4 hard cases), cutting median turns 1.67$\times$ (40 $\to$ 24) and SFT length (155.9k $\to$ 126.6k). Internalized into Qwen3.6-27B, task-by-harness scaling beats Static Pass@4 across all three benchmarks - MCPMark 79.53 (vs. 73.23), AutomationBench 52.33 (vs. 47.17), and SkillsBench 62.92 (vs. 49.26; avg. 64.93 vs. 56.55) - under native harnesses.

4. Allo3DLM: Video-Free Motion Captioning in the Context of Environment
Authors: Dominik Hollidt, Christian Holz
Link: http://arxiv.org/abs/2612.41351v1
Category: Not Relevant
Paper type: Experiment
Relevance score: 5.0
Abstract: Understanding user motion in its environmental context is essential for wearable assistants that guide users through tasks or detect mistakes. Recognizing what a user is doing requires understanding their motion in relation to the environment to distinguish, for example, raising an arm from opening a cabinet. We introduce the task of environment-aware motion captioning using motion data situated in a pre-scanned, static 3D environment, without egocentric video at inference time. Our method Allo3DLM takes motion and a static environmental point cloud as input and answers questions about the user's movements and interactions. A motion-environment encoder models the spatial and semantic coupling between user motion and the surrounding environment. Our claim-accounted pair selection in judge-based direct preference optimization improves caption correctness and reduces hallucinations. It prefers sampled captions that contain claims that are supported by other sampled captions. Despite operating without egocentric video, Allo3DLM performs comparably or better, outperforming video-based baselines on language metrics by up to 5.9% on BERT-F1, 5.3% on CIDEr, and achieving the highest LLM judge scores. A human evaluation further demonstrates a 4.8% improvement in human annotator ratings over competing baselines.

5. Leveraging Generative Uncertainty Modeling for Distributionally Robust Offline Reinforcement Learning
Authors: Jiaqi Wen, Xi Chen, Laixi Shi, Jianyi Yang
Link: http://arxiv.org/abs/2612.41298v1
Category: Not Relevant
Paper type: Theory + Experiment
Relevance score: 4.5
Abstract: Distributionally robust offline RL addresses the challenge of distribution shift of deployment environment by optimizing policies against an uncertainty set of environment dynamics. The uncertainty-set design is critical: it should capture diverse distribution shifts for robustness while excluding unrealistic shifts that lead to overly pessimistic policies. Existing methods often assume rectangular uncertainty, which can combine locally worst-case transitions that cannot coexist in a single environment. Many also rely on standard distribution discrepancy measures:Φ-divergences ignore support-space geometry, while Wasserstein sets can be computationally challenging in high-dimensional continuous settings. To capture non-rectangular, diverse yet plausible shifts, we construct a generative uncertainty set using flow models which can generate diverse and plausible trajectories. The proposed set captures temporally coupled dynamics shifts through shared model parameters while maintaining consistency with offline data via a tractable flow-matching constraint that implies a Wasserstein bound. Building on this uncertainty model, we develop Generative Uncertainty-Augmented Robust Offline RL (GURO-RL), which addresses value evaluation and adversarial optimization under flow-based uncertainty and finite offline data. Experiments across multiple applications demonstrate that GURO-RL improves policy robustness under diverse distribution shifts.

## Additional Papers

6. Reversing the Matthew Split in KV Retention | Not Relevant | Experiment | Score: 4.0 | http://arxiv.org/abs/2612.41245v1
7. DuetQ: Jointly Optimizing Codebooks and Assignments for Low-Bit Post-Training Quantization | Not Relevant | Theory + Experiment | Score: 4.0 | http://arxiv.org/abs/2612.41241v1
8. SAT: A SOM-Attention Transformer for Topology-Preserving and Interpretable Student Orientation Prediction | Not Relevant | Experiment | Score: 4.0 | http://arxiv.org/abs/2612.41157v1
9. Plan Where You Can Predict: Continuous Visual Semantics for Video Generation | Not Relevant | Unclear | Score: 4.0 | http://arxiv.org/abs/2612.41068v1
10. Nesterov Policy Optimization | Not Relevant | Experiment | Score: 4.0 | http://arxiv.org/abs/2612.41057v1
