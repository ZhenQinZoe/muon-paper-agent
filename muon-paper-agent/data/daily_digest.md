# Daily Muon Paper Digest

No strong matches today. Showing the best available 10 candidates.

## Top Highlights

1. StageGate-RSI: Stage-Decoupled Attribution and Statistically Gated Recursive Self-Improvement for Agentic Vulnerability Discovery
Authors: Jingyang Lu, Jingwei Zhang, Jialin Yu, Ting Liu, Huang Xia, Ke Huang
Link: http://arxiv.org/abs/2612.06134v1
Category: Not Relevant
Paper type: Theory + Experiment
Relevance score: 5.0
Abstract: Autonomous vulnerability discovery agents powered by large language models (LLMs) hold promise for auditing production codebases, yet enabling them to recursively self-improve (RSI) from their own execution trajectories faces three obstacles: (i) historical benchmark contamination that leaks ground-truth labels or inverts pre/post-fix polarity; (ii) a post-fix specificity collapse, where end-to-end agents achieve high pre-fix recall (74.84%-76.96%) but near-random post-fix specificity (39.22%-43.12%); and (iii) high-variance stochastic optimization, where a 14%-15% per-sample trajectory flip rate causes naive reflective evolution to overfit validation noise or trade recall for specificity. We introduce StageGate-RSI, a framework for evaluating and recursively self-improving such agents. First, we construct two zero-leakage paired benchmarks (PairVuln-Multi, 203 commit pairs; PairVuln-Single, 1,241 commit pairs) via a five-stage automated curation pipeline. Second, we decouple Stage-1 hypothesis generation from Stage-2 agentic verification using Teacher-Forced Hypothesis Cards. Third, we design a seven-slot RSI outer loop featuring four-quadrant contrastive pair reflection and a pre-registered multi-gate statistical defense protocol. Stage-decoupled attribution reveals that 56.9% of end-to-end post-fix false positives on PairVuln-Single stem from Stage-1 post-fix topic shift; pre-fix hypothesis forcing lifts post-fix specificity by 32.36 percentage points to 75.48% and paired accuracy by 14.25 points to 73.23%. Under location-only cards, about 70% of Stage-2 post-fix false alarms pivot to unrelated secondary code smells. Finally, our gated RSI outer loop neutralizes the Winner's Curse and threshold shifts, achieving a confirmed 2.26 percentage point search gain and a 1.83 point held-out validation gain (6.67 points specificity) via section-bounded base rubric evolution.

2. Emergent Symbols or Reasoning Shortcuts?
Authors: Xin Zhang, Victor S. Sheng
Link: http://arxiv.org/abs/2612.06114v1
Category: Not Relevant
Paper type: Experiment
Relevance score: 5.0
Abstract: Can large language models truly form symbolic representations on their own during reasoning? Recent research provides a positive answer on a simple task. A model continues "cat dog cat sun moon" with "sun" and "cat dog dog sun moon" with "moon". Internally, a variable recording whether each token is A or B in an ABA or ABB pattern is considered an emergent symbol. It is unclear whether the network reads the role from the pattern or from the token itself, the latter being a known reasoning shortcut in neuro-symbolic learning. We prove when the training data cannot distinguish between these two approaches, for example, when "cat" and "sun" always appear as A, and "dog" and "moon" always appear as B. Even the common test of swapping all token roles can be fooled by a false solution. Semantic loss, fixed symbolic programs, and training with swapped internal states cannot completely eliminate these solutions, but adding training prompts with various role swaps or using an architecture that only considers which tokens are equal can eliminate them. In experiments with fixed roles and a large vocabulary, a 6-layer transformer trained from scratch initially reads the pattern, then, while maintaining training accuracy, switches to remembering the role of each token. This demonstrates the known transience of in-context learning, while standard interventions on this variable remain successful. With the same training amount, 12-layer transformers mostly keep reading the pattern. Pre-trained Gemma 2 and Llama 3.1 still read the pattern after fine-tuning with fixed roles.

3. E8Q: Near-Optimal Low-Bit Vector Quantization Leveraging E8 Lattice Geometry for Fast Vector Search
Authors: Shuhang Lu, Yitong Song, Pengcheng Zhang, Minghui Jiang, Jianliang Xu, Xuanhe Zhou
Link: http://arxiv.org/abs/2612.06162v1
Category: Not Relevant
Paper type: Theory + Experiment
Relevance score: 4.5
Abstract: Vector quantization is widely used in vector search systems to reduce storage and computation costs by encoding high-dimensional vectors into compact representations. However, existing quantizers fail to simultaneously provide (1) training-free joint multi-dimensional codebooks, (2) high quantization similarity with strong optimality guarantees, (3) unbiased and FastScan-friendly distance estimation with tight error bounds, and (4) native sub-bit compression. In particular, they are mainly designed for high-accuracy vector quantization using multiple bits per dimension (bpd) and generally cannot operate below 1 bpd. To address these limitations, we propose E8Q, a low-bit directional quantizer based on the roots of the E8 lattice that addresses all four aspects. For codebook design, it uses a geometrically well-distributed E8 root codebook to quantize each 8D subvector, enabling high-quality 1-bit quantization without training. For theoretical guarantees, we prove that its expected quantization similarity reaches 0.825, the highest known for 1-bit quantizers and at least 95.26% of the global optimum. For search performance, E8Q provides unbiased distance estimates with a provably tight error bound. We further develop E8Q-FS, a FastScan-friendly variant enabling parallel lookups on SIMD-register-resident tables. For compression, E8Q uses block-wise codeword selection to natively support bit rates as low as 0.5 bpd while limiting quantization-quality loss. Experiments show that E8Q can improve query throughput by up to 77.8% over the strongest baselines at 99.07% recall. At 0.5 bpd, E8Q improves the achievable recall by up to 10.83%.

4. Multi-Camera for Multi-Illuminant White Balance
Authors: Sara Lumbreras-Navarro, David Serrano-Lozano, Michael S. Brown, Maria Vanrell, Javier Vazquez-Corral
Link: http://arxiv.org/abs/2612.05766v1
Category: Not Relevant
Paper type: Experiment
Relevance score: 4.5
Abstract: Multi-illuminant white balance from a single image remains challenging because recovering per-pixel illumination is highly ill-posed. The rear cameras on most smartphones offer an opportunity to address the problem with multiple images of the same scene. The extra views provide two complementary cues: wider fields of view that reveal light sources outside the primary view, and different spectral sensitivities that yield distinct responses to the same surface under the same light. We introduce a multi-view transformer that fuses all views with one joint attention block and performs per-pixel white balance of a designated primary view. The model needs no registration and handles any number of views at a fixed parameter count of just 164K, independent of the number of input views. Lacking multi-camera data with per-pixel ground truth, we simulate such data from an existing mixed-illuminant dataset. On simulated and real multi-illuminant camera pairs, our method reduces mean angular error by 25--35\% over the best multi-camera baseline. Code and data will be released upon acceptance.

5. Multi-Hop Attention Graph Sampling for Masked Diffusion LLMs
Authors: Harel Mendelman, Shaked Brody, Roi Ronen, Tsachi Blau, Niv Nayman, Shai Mazor
Link: http://arxiv.org/abs/2612.06029v1
Category: Not Relevant
Paper type: Experiment
Relevance score: 4.0
Abstract: Masked Diffusion LLMs can accelerate language generation through parallel decoding, but unmasking incompatible token combinations can degrade quality. Recent attention-based dependency-aware samplers construct a graph where the masked positions are nodes and the edges correspond to direct attention map weights. Though achieving impressive acceleration, these consider only direct or single-hop relations in the graph, disregarding multi-hop connectivity. We introduce GRID -- Graph Resistance Independent Decoding -- a training-free sampler that replaces the direct-edge coupling score with effective resistance, a parameter-free connectivity measure that aggregates both direct and indirect routes between masked positions. To analyze how samplers perform on complex multi-hop graph structures, we introduce Dep-Bench, a controlled benchmark with five datasets spanning four graph structures and known dependencies at varying depths. On Dep-Bench, GRID's advantage over direct-edge methods grows consistently with depth. On ParallelBench, a public benchmark focused on parallel decoding, GRID achieves up to 2x decoding-step speedup over the fastest competing sampler, for a given quality threshold of 95% of the category-level top-1 score. Finally, across 16 leading model and LLM reasoning benchmark combinations, GRID achieves 3-10x speedup over top-1 decoding and 7-11% improvement over the fastest competing sampler, at comparable accuracy. The combined results validate that multi-hop connectivity is a valuable and underutilized signal for dependency-aware parallel decoding.

## Additional Papers

6. Next-WAM: Any-to-any World Action Model for Robotic Manipulation | Not Relevant | Experiment | Score: 4.0 | http://arxiv.org/abs/2612.05971v1
7. KeyLoc: Keypoints, Not Gaussians, as Landmarks for Visual Relocalization | Not Relevant | Experiment | Score: 4.0 | http://arxiv.org/abs/2612.05821v1
8. SiblingAttention: Efficient Prefill-Decode Attention Parallelism via Tensor-Vector Specialization | Not Relevant | Experiment | Score: 4.0 | http://arxiv.org/abs/2612.05716v1
9. LOON: Efficient Self-Speculative Decoding for Looped Language Models on Mobile NPUs | Not Relevant | Experiment | Score: 4.0 | http://arxiv.org/abs/2612.05572v1
10. Instance-Annotated Pseudo-Neuron Image Synthesis via GAN-Diffusion model for Superior Instance Segmentation | Not Relevant | Experiment | Score: 4.0 | http://arxiv.org/abs/2612.05552v1
