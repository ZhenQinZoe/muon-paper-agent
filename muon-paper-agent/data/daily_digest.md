# Daily Muon Paper Digest

## Top Highlights

1. ReAdam: Reformulating Adam for Low-bit Quantization
Authors: Darshan Prabhu, Dan Jurafsky, Preethi Jyothi
Link: http://arxiv.org/abs/2612.29311v1
Category: Muon-Adjacent Theory+Experiments
Paper type: Theory + Experiment
Relevance score: 5.0
Abstract: Adaptive optimizers like Adam are very effective for model training, adaptively adjusting the learning rate for each learnable parameter using first- and second-order gradient statistics. However, storing these moments substantially increases the memory footprint. Existing memory-efficient optimizers aim at preserving Adam's optimizer state representation and quantizing the first- and second-order moments independently. However, these raw moments are unbounded and prone to outliers, thus requiring more elaborate and memory-intensive quantization schemes. We pose a different question: instead of improving how Adam's existing optimizer state can be quantized, can the optimizer state itself be reparameterized to be more amenable to quantization? To this end, we derive a new scale-normalized reformulation of Adam in ReAdam by separating the optimizer state into (i) a gradient scale and (ii) a normalized quantity corresponding directly to Adam's effective update. We establish that the square root of the second moment is a particularly effective choice for the scale. ReAdam is an equivalent reformulation of Adam using these two new optimizer coordinates, that are much more compression-friendly compared to the raw moments of Adam. ReAdam performs on par with existing low-bit optimizers across multiple benchmarks and modalities (text, speech, and vision), while also reducing optimizer-state memory usage by 5.3% (relative). Code for ReAdam is available here: https://github.com/Darshan7575/bitsandbytes.

2. Optimal Transport, Signaling Structure and Global Bounds for Witsenhausen's Counterexample
Authors: Thanin Quartz, Ivan O. Shevchenko, Hans De Sterck, Jun Liu
Link: http://arxiv.org/abs/2612.29310v1
Category: Muon-Adjacent Theory
Paper type: Theory
Relevance score: 5.0
Abstract: In Witsenhausen's counterexample, one controller (the sender) moves the state and the other (the receiver) estimates it from a noisy observation. The receiver's estimation problem depends only on the distribution of the state after the sender acts. While optimal transport determines the minimum control cost for any prescribed distribution, choosing the distribution itself is more difficult because even a small change can alter the receiver's best estimate at every observation. To study such changes, we develop a variational framework based on a calculus for Gaussian mixtures. At its core is a bilinear form that quantifies how perturbations in different parts of the sender's policy interact when the receiver refits its estimator. Combining this form with an exact transport identity, we show that refitting cannot fully offset the second-order cost of moving any finite set of thresholds at which an optimal sender's action jumps. From the tradeoff between a single estimator's errors at different actions, we derive lower bounds on the cost without assuming symmetry or limiting the number of thresholds. At Witsenhausen's original parameters $k=1/5$ and $σ=5$, we use these bounds in a Bellman comparison to show that every optimal sender has a version with gently rising steps separated by large upward jumps near the origin. Comparing the costs on either side of each jump then certifies a global lower bound of $0.1669091$, placing the cost of an explicit policy within $0.01\%$ of the minimum.

3. Training Thermodynamic Language Models for Code by Semantic Mutational Learning
Authors: Sai T. Reddy, Evangelos Stamkopoulos, Théo Schifferli, Thomas Bikias
Link: http://arxiv.org/abs/2612.29391v1
Category: Not Relevant
Paper type: Theory
Relevance score: 5.0
Abstract: Code large language models (LLMs) learn single-sequence (one-body) distributions of syntactic plausibility, yet token likelihood cannot separate specification-satisfying programs from fluent hallucinations, just as protein language models score foldability without predicting antigen binding. Softmax attention has the form of the Boltzmann distribution and sequence negative log-probability has the form of a free energy: a convergence defining computational thermodynamics and prescribing Thermodynamic Language Models (TLMs) for pairwise (two-body) semantic specificity. Here we report codeTLM, coupling a frozen LLM (Qwen2.5-Coder-7B) with 40.2M trainable parameters (6.3M Global Pair Head, 6.3M Per-Test Head, and 27.6M Cross-Attention Decoder) trained in 99.8 GPU-hours by semantic mutational learning across 11,065 Python problems (verifier false-pass error <1%), 1.24M candidate programs, 78.2M single-token deep mutational scanning variants, and 12.9M combinatorial variants under cluster-disjoint splits. On held-out problems, codeTLM lifts same-generator pass-versus-fail accuracy from 56.8% (frozen cosine) and 50.3% (1-body log-likelihood ratio) to 65.2%, outperforming CLIP-, CLM-, JEPA-, and EBT-like objectives. Without execution (0.019 GPU-s/program), codeTLM lifts first-call solving from 20.0% to 56.2%, compounds top-5% enrichment 24.0-fold with two sample tests, prunes 43% of frontier LLM-judge calls without accuracy loss, and predicts single-token (AUROC 0.896) and multi-token (0.806) edit survival and broken tests (0.773). Trained on 6,222 problems, the decoder generates 95.1% non-copied solutions at 8.9-fold higher verified hits/GPU-s than Qwen-7B and scales without saturation, motivating a testable path toward frontier coding performance within ~$5 \times 10^4$ GPU-hours.

4. WISP: Dexterous Manipulation Policies from Scratch via Weight Space Programming
Authors: Ziqian Wang, Haoyang Wu, Fan Yang, Dmitry Berenson
Link: http://arxiv.org/abs/2612.29333v1
Category: Not Relevant
Paper type: Experiment
Relevance score: 5.0
Abstract: Can a vision-language model (VLM) use its knowledge of a task to control a dexterous hand without being queried at every control step? We introduce WISP (Weight-space Iterative Synthesis of Policies), in which a VLM designs a small neural network and writes its weights from scratch. During each rollout, the network controls the hand using joint and tactile feedback. Between rollouts, the VLM reviews camera images and sensor traces to revise the policy without gradients, demonstrations, rewards, or success labels. In simulation, WISP used at most 32 rollouts per task and achieved success rates within 2.5 percentage points of those of proximal policy optimization on all three tasks, which required tens of thousands of rollouts. On real hardware, WISP developed policies for six tasks in 2--13 rollouts (3.3--20 minutes) per task, with three policies succeeding in all 30 evaluation runs.

5. Expert-Reviewed Benchmark and Domain-Specialized LLM for Subsurface Well-Log Interpretation
Authors: Sambal Shikhar, Lee Ming Xiang, Zhaksylyk Kabashev, Jean Lahoud, Sandesh Bharadwaj, Sunil Kumar Sahu
Link: http://arxiv.org/abs/2612.29327v1
Category: Not Relevant
Paper type: Experiment
Relevance score: 5.0
Abstract: Well-log interpretation requires reasoning over long, multivariate, depth-indexed measurements. The oil and gas industry relies on it to identify hydrocarbon-bearing zones, estimate reserves, and plan well completions. Although large language models (LLMs) could accelerate this process, how well they handle it is largely unknown. We introduce WellLogBench, the first expert-reviewed benchmark for this task, built with over 1,000 hours of expert review: 1,075 validated QA pairs across six petrophysical categories and three reasoning levels, from single-formation interpretation to cross-formation and multi-well synthesis. To make raw LAS logs usable by LLMs, we develop Petrophys, a Python petrophysics library that turns million-token depth-indexed logs into compact, lithology-aware structured contexts with reproducible calculations; Dynamic Feature Selection (DFS) then cuts the context supplied to the model by up to 70%. We also present WellLog-LLM, a domain-specialized model family built on three open backbones: K2-Horizon-3.7B, K2-Horizon-7B, and Qwen3.5-27B. Each backbone is post-trained with DPO and GRPO, then refined through inference-time Group Relative Context Optimization (GRCO). On the full benchmark, GPT-5.6 Luna (high) leads with an Overall score of 71.4. WellLog-LLM-27B reaches 66.9, on par with one of the strongest open-weight models, the 763B DeepSeek V4.1 Flash, with 28x fewer parameters, and WellLog-LLM-7B comes within one point of it with 109x fewer. Both surpass the 1T-parameter Kimi-K2.6 and are on par with or better than the closed-source Gemini 2.5 Pro, and WellLog-LLM-3.7B is on par with Kimi-K2.6. Post-training raises the Overall score of every backbone by 9 to 11 points. Project page: https://welllogbench.com/ Petrophys: https://welllogbench.com/petrophys/ Hugging Face: https://huggingface.co/datasets/EnergyAI-MBZUAI/WellLogBench

## Additional Papers

6. AMoMo: The Future as a Query for World Motion Models | Not Relevant | Unclear | Score: 4.5 | http://arxiv.org/abs/2612.29449v1
7. SC-KAN: Selective Conditional Injection for Pansharpening with Kolmogorov-Arnold Networks | Not Relevant | Experiment | Score: 4.5 | http://arxiv.org/abs/2612.28920v1
8. KeySpec: Weight-Internalized Dual-Key Covert Channels in Open-Weight LLMs via Mid-Spectrum Coding and Attention Relay | Not Relevant | Unclear | Score: 4.5 | http://arxiv.org/abs/2612.28786v1
9. Iditarod: What Makes a Good Distributed Trace Representation? | Not Relevant | Experiment | Score: 4.0 | http://arxiv.org/abs/2612.29133v1
10. Beyond Training in Human Activity Recognition: Weight-Space Programming with LLMs | Not Relevant | Experiment | Score: 4.0 | http://arxiv.org/abs/2612.29121v1
