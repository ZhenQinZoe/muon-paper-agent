# Daily Muon Paper Digest

No strong matches today. Showing the best available 10 candidates.

## Top Highlights

1. EfficientStream: Towards Real-Time Streaming Video Understanding on Mobile Devices
Authors: Ahmed Heakl, Abdelrahman Elsayed, Rana Zayed, Abdelrahman M. Shaker, Fahad Shahbaz Khan, Salman Khan
Link: http://arxiv.org/abs/2612.17232v1
Category: Not Relevant
Paper type: Unclear
Relevance score: 5.0
Abstract: A video assistant on a phone or smart glasses must keep pace with the camera, retrieve events from long ago, and speak only when it should. Current streaming video LLMs miss at least one of these needs. Rebuilding the context at every step is slower than real time, keeping only recent frames forgets the past, and most models answer before the awaited event and keep answering after it. The fix for all three is to avoid redundant work, which a video assistant pays for at every chunk. We present EfficientStream, a streaming video LLM that does not rebuild its context at every step, stores each chunk once, and is trained to answer once per event. It caches the context and, in hybrid models, evicts old chunks only from the attention layers. Evicted keys and values go to disk, and a question about the past places them back without re-encoding any frame. We trace early and redundant answers to training streams that end at the answer and do not show the model its mistakes. Timing correction extends these streams past the answer and trains on the model's rollouts, relabeling only its wrong answers, which raises OVO-Timing F1 by 7.8%. By avoiding redundant work, EfficientStream sets a new accuracy-latency frontier among streaming video LLMs. On a GPU, caching makes EfficientStream-0.8B 2.6x faster than rebuilding its context, at comparable accuracy. On an iPhone 17 Pro, EfficientStream-0.8B streams live video for an hour on 8% of the battery, with a time to first token of 0.12 s. Code and models will be released. Code: https://github.com/ahmedheakl/EfficientStream

2. AgentOpt v0.2 Technical Report: Cost-Efficient Multi-Objective Client-Side Optimization for LLM Agent Systems
Authors: Yueli He, Haotai Weng, Aavyan Kapoor, Eugene Wu, Nairen Cao, Qian Xie
Link: http://arxiv.org/abs/2612.17228v1
Category: Not Relevant
Paper type: Experiment
Relevance score: 5.0
Abstract: Choosing a model for each role in an LLM workflow requires comparing complete assignments on task quality and deployment cost. Evaluating every assignment becomes expensive as the number of roles and candidate models grows. AgentOpt is a framework-agnostic software package for evaluating and selecting LLM agent configurations. It tracks model usage, cost, and latency while evaluating candidate model assignments. Building on the single-objective search in v0.1, v0.2 adds Pareto recommendations over task quality and deployment cost. The core algorithm for these recommendations, Cost-Coupled Gittins (CC-Gittins), uses the coupling between evaluation and deployment costs to decide which assignments to evaluate next. An interactive interface lets developers follow the search and inspect the recommended configurations before choosing one that fits their deployment budget. Our companion study evaluated CC-Gittins through offline replay on eight benchmarks spanning two to five roles and up to 1,681 candidate assignments. At the checkpoint corresponding to 30% of exhaustive evaluation cost, mean precision against the empirical reference Pareto frontier ranged from 82% to 100%, and mean recall ranged from 65% to 100% across benchmarks. Results for each fixed benchmark matrix were averaged over 20 search seeds.

3. From Coverage to Checking: A Post-Training Recipe for SystemVerilog Testbench Stimulus and Checking
Authors: Cristian Gutierrez-Gomez, Arnau Ayguade, Bernat Homs, Emanuele Parisi, Razine Moundir Ghorab, Gokcen Kestor
Link: http://arxiv.org/abs/2612.17179v1
Category: Not Relevant
Paper type: Experiment
Relevance score: 5.0
Abstract: Design verification is central to hardware development, where creating sufficient tests and closing design coverage remain key challenges. Existing post-training methods for LLM-based design verification pose testbench generation primarily as a stimulus-generation task optimizing for coverage, leaving functional checking largely unexplored. While stimulus generation can be supervised using a golden design and coverage, functional checking also requires a diverse population of faulty design variants to distinguish correct from incorrect behavior. This creates a scaling challenge, as each testbench must be evaluated against multiple variants for rich supervision. To address this, we programmatically generate hidden populations of netlist-level mutations. Building on this, we introduce CheckmateRTL, an end-to-end post-training recipe for SystemVerilog testbench stimulus-generation and functional checking. Our approach combines teacher distillation with reinforcement learning from verifiable rewards (RLVR) across syntax, stimulus, and checking objectives via six verifiable rewards. Applied to 9B and 27B models on CVDP non-agentic tasks, our 27B model surpasses frontier models GLM-5.2-FP8 (753B) and Kimi-K2.5 (1T). Despite non-agentic training, it also transfers to CVDP Heavy Agentic. The largest gain is in functional checking, where our 27B model reaches 36.2% pass@1 on non-agentic CVDP cid013, 12.8% points ahead of frontier and RTL-specialized baselines. Our pipeline uses exclusively open-source tooling. We also port existing design verification benchmarks from commercial EDA tools to open-source alternatives and openly release the benchmark ports, datasets, and trained models.

4. Propagation of chaos for normalized Gaussian attention: noncompact laws and joint limits
Authors: Soumya Ganguly, Anirvan M. Sengupta
Link: http://arxiv.org/abs/2612.16942v1
Category: Not Relevant
Paper type: Theory + Experiment
Relevance score: 5.0
Abstract: We study propagation of chaos for normalized Gaussian attention on R^d in discrete and continuous time. For initial laws with finite first moment, we prove global well-posedness, quantitative Wasserstein stability, and fixed-bandwidth propagation of chaos. We give sharp empirical approximation bounds in truncated Wasserstein distances for laws with bounded first moment. We obtain quantitative propagation of chaos in joint limits where particle number, inverse temperature, and time may grow. Admissible inverse-temperature ranges depend on the initial law and improve for compactly supported and Gaussian laws, certain orthogonal products, and Gaussian mixtures. Results include uniform-in-time convergence for compactly supported laws at fixed bandwidth and for products of uniform laws on positive-dimensional spheres at logarithmic inverse temperatures. For Gaussian laws, we obtain convergence on polynomially growing time intervals and uniform-in-time convergence of the maximum coupled trajectory error under explicit conditions. For atomic, mixed, and singular continuous initial laws, propagation of chaos holds on bounded rescaled time intervals for arbitrary vanishing bandwidths. Conversely, for every such initial law, the maximum particle displacement vanishes in mean and almost surely when inverse temperature grows sufficiently rapidly relative to particle number. We give dimension-dependent conditions for failure of chaos for Gaussian and spherical laws. For empirical Bayes estimation, we prove quantitative reconstruction and posterior-mean bounds for Gaussian priors with arbitrary covariance. We construct data-dependent stopping rules and determine optimal orders of reconstruction error and excess squared risk among common scalar stopping rules for positive-definite anisotropic and intermediate-rank priors, including dependence on the admissible stopping horizon.

5. PRIMA: Plausible Human-Object-Scene Reconstruction with Interaction-Guided Multi-modal Agents
Authors: Yuxuan Xue, Pradyumna YM, Margaret Kostyrko, Shaofeng Yin, Kai Xu, Gerard Pons-Moll
Link: http://arxiv.org/abs/2612.17240v1
Category: Not Relevant
Paper type: Theory
Relevance score: 4.5
Abstract: Reconstructing human activity from a single photograph requires understanding of both scene geometry and the interactions between people and their surroundings. Due to monocular ambiguity, a reconstruction can agree with the source image while leaving a person floating above a seat or reaching past an object in depth. We introduce PRIMA, a system that reconstructs editable holistic 3D scenes with separate objects and articulated people, organized around an interaction scene graph. A multi-modal agent infers person--object relations, each identifying a target entity and regions of the human body surface. These relations provide a shared specification for geometric optimization, agentic editing, and candidate assessment. A contact solver proposes bounded body updates, while an editing agent addresses unresolved checks by revising people, objects, and scene appearance. Candidate scenes are assessed against fixed criteria using geometric contact measurements and system-rendered multi-view evidence. On PROX and HOI-M3, PRIMA achieves contact F1 scores of 0.44 and 0.66, representing relative improvement by 22% and 50% over strongest baselines. Comparisons from a shared initialization show complementary benefits from relation-driven contact optimization and agentic refinement. The resulting scenes support reposing, relighting, material editing, and composition across reconstructions, enabling diverse downstream applications.

## Additional Papers

6. Coarse Learning in Markov Decision Problems | Not Relevant | Experiment | Score: 4.0 | http://arxiv.org/abs/2612.17088v1
7. Can Coding Agents Build Search Engines? | Not Relevant | Experiment | Score: 4.0 | http://arxiv.org/abs/2612.16984v1
8. MedHorizon-SAGE: Sampling Evidence Units and Grounding Answers for Long Medical Video Understanding | Not Relevant | Unclear | Score: 4.0 | http://arxiv.org/abs/2612.16963v1
9. Accessible History, Execution Strategy, and Training Energy of Recurrent Attention | Not Relevant | Theory + Experiment | Score: 4.0 | http://arxiv.org/abs/2612.16925v1
10. Tree-MSA: Eliminating Prefix Recomputation in Production-Scale Agent RL with MiniMax Sparse Attention | Not Relevant | Unclear | Score: 4.0 | http://arxiv.org/abs/2612.16864v1
