# Daily Muon Paper Digest

No strong matches today. Showing the best available 10 candidates.

## Top Highlights

1. PanPipe: Generalized Sequence Pipeline Parallelism across Attention Mechanisms for Long-Context LLM Training
Authors: Lingyun Zhang, Shixi Yang, Kaige Mao, Henghua Zhang, Shilei Gu, Shiyong Li
Link: http://arxiv.org/abs/2612.40826v1
Category: Not Relevant
Paper type: Theory
Relevance score: 4.0
Abstract: Sequence pipeline parallelism (SPP) improves the efficiency of long-context LLM training by scheduling sequence chunks as pipeline micro-batches. Most existing SPP methods target dense attention models, modeling chunk cost with a single function and balancing it across chunks. However, as modern LLMs adopt sparse, linear, and hybrid attention mechanisms, cost heterogeneity across attention operators, passes, and pipeline stages breaks the single-function assumption and can shift forward and backward cost peaks to different chunks, inflating the one-forward-one-backward (1F1B) slot-duration bound even under cost-balanced partitions. We present PanPipe, a generalized SPP framework across attention mechanisms that addresses all three dimensions of heterogeneity. At its core, PanPipe directly minimizes the 1F1B slot-duration bound via budget-decoupled bi-level solving over a unified yet heterogeneity-aware cost model with throughput-calibrated, pass- and stage-dependent coefficients, and executes the resulting partitions with an attention-mechanism-agnostic chunk scheduler. Compared with Megatron across three LLM architectures up to 1M tokens, PanPipe achieves up to $1.45\times$ speedup and up to $2.15\times$ peak memory reduction, while enabling training in 18 configurations where Megatron runs out of memory. Compared with uniform splitting, PanPipe delivers up to $1.30\times$ speedup, leading across all 24 runnable 256K-1M settings.

2. Does Sparse Attention Fail the Heads That Copy?
Authors: Rivujit Das, Srirupa Datta
Link: http://arxiv.org/abs/2612.40731v1
Category: Not Relevant
Paper type: Unclear
Relevance score: 4.0
Abstract: Sparse attention makes long inputs cheaper by letting each token read only a small number of earlier tokens. DeepSeek Sparse Attention (DSA), used in recent large open models, chooses these tokens with a small network, the indexer, trained to mimic the model's full attention. All attention heads in a layer then read the same chosen tokens. However, a few heads do specialised jobs, such as induction heads, which copy a pattern seen earlier in the text. Tokens chosen to suit all heads together can miss the ones these heads need, and perplexity, the usual check, cannot detect this. We propose a test that compares the indexer's choices with the best possible choices, and measures how much accuracy is lost to the small budget, to sharing one set across heads, and to imperfect mimicry. On DSA indexers trained on Qwen3 models following DeepSeek's first training stage, sharing and imperfect mimicry each cost a copying task 20--30 points when many planted look-alike sequences compete for the budget, while perplexity barely changes. The loss comes from a small group of copying heads whose needed tokens the indexer misses. Letting only these heads add a few dozen of their own tokens to the shared set improves accuracy by 13 points over spending the same extra reads on a larger shared set.

3. Compact and Unified Feed-Forward 4D Gaussian Splatting
Authors: Minseo Lee, Joonhyuk Park, Byeonghyeon Lee, Minhyeok Roh, Bongho Lee, Joonsoo Kim
Link: http://arxiv.org/abs/2612.40687v1
Category: Not Relevant
Paper type: Theory
Relevance score: 4.0
Abstract: 4D Gaussian Splatting (4DGS) enables high-fidelity reconstruction and real-time rendering of dynamic scenes. Despite advances in feed-forward methods that avoid costly per-scene optimization, producing compact, spatiotemporally consistent representations of long multi-view sequences remains challenging. We present a pose-free, feed-forward framework that reconstructs a unified, compact 4D Gaussian representation from unposed videos captured by static, synchronized cameras. First, we introduce an autoregressive reconstruction scheme that combines efficient chunk-wise processing with reference and previous-chunk memories maintained in a key--value (KV) cache. These memories promote spatial and temporal consistency without the computational overhead of global attention across the entire sequence. Second, inspired by the predict-and-correct principle of video compression, we reuse previously reconstructed Gaussians and allocate new ones only where reconstruction errors indicate they are needed, reducing redundancy within and across chunks. Applying this strategy during autoregressive training encourages Gaussians to persist across chunks. Our method achieves higher PSNR than NoPo4D with 93--95% fewer Gaussians on N3DV and ExoRecon and reduces chunk-boundary jitter on N3DV.

4. EQ-ICS: Efficient and High-Quality Training-Free In-Context Segmentation
Authors: Chaofan Ma, Jiale Cao, Jin Xie, Aiping Yang, Yanwei Pang
Link: http://arxiv.org/abs/2612.40684v1
Category: Not Relevant
Paper type: Experiment
Relevance score: 4.0
Abstract: In-context segmentation (ICS) aims to segment a specified concept in a target image according to an annotated reference example. To improve segmentation performance, existing training-free methods usually combine vision foundation model with an additional heavy segmentor SAM or complex clustering and aggregation pipeline. In this paper, we propose an efficient and high-quality training-free framework, named EQ-ICS, which does not require such heavy or complex processing by exploiting intrinsic feature and attention information in DINOv3. Our EQ-ICS contains three components, including reference-target dual-branch contrast (RefDC), reference-guided attention propagation (RefAP), and target-similarity foreground recovery (TarFR). RefDC and RefAP jointly exploit the information from reference image to improve segmentation. Specifically, RefDC leverages patch-level and global-level reference-target contrastive information to adaptively generate the target mask logits, while RefAP dynamically selects the most effective attention heads to improve target mask logits according to their performance on occluded reference masks. Complementing these reference-guided modules, TarFR further exploits patch-level similarity map within target image to recover some missed foreground patches from background. Extensive experiments across nine datasets, covering one-shot semantic, part, and personalized segmentation, demonstrate the effectiveness and efficiency of our EQ-ICS. For example, our EQ-ICS achieves an average mIoU score of 60.0%, outperforming the existing training-free approach INSID3 by 4.9% while operating at 2.94 times inference speedup. Our source code:https://github.com/nano-fly/EQ-ICS

5. Text-to-SQL, Chain-of-Thought, graph-based reasoning, semantic parsing
Authors: Tianyu Cheng, Qun Chen
Link: http://arxiv.org/abs/2612.40646v1
Category: Not Relevant
Paper type: Experiment
Relevance score: 4.0
Abstract: Chain-of-Thought (CoT) prompting has significantly advanced Text2SQL parsing by eliciting step-by-step reasoning. However, typical approaches for Text2SQL model the parsing process as a strictly linear text sequence, which is unfortunately not well aligned with the relational, non-linear nature of database schema. Such misalignment may lead to severe error propagation, where an initial mistake compromises subsequent SQL generation. Meanwhile, existing graph-based Text2SQL models essentially encode static database schema, remaining largely agnostic to ad-hoc reasoning process. To enable ad-hoc structured parsing, this paper presents a novel approach of internalized Chain-of-Thought for Text2SQL (iCoT-SQL). It first constructs a heterogeneous CoT graph that explicitly models parsing steps as active nodes alongside the natural language query and database schema. By defining structural edges that capture logical flow and schema linking, it implicitly reformulates the task from generating a linear reasoning sequence to structured routing within a CoT graph. iCoT-SQL leverages a routing-driven attention mechanism in the phase of model training to dynamically supervise structured parsing process. To empirically validate the efficacy of iCoT-SQL, we have implemented it based on the encoder-decoder architecture of T5 model. {Our extensive experiments on Spider, its two robustness variants, and BIRD show that iCoT-SQL achieves consistent performance gains over the existing linear and graph-based alternatives, with the biggest gains concentrated on Hard and Extra-Hard queries. Furthermore, the rigorous controlled experiments, in which we compare iCoT-SQL against the same backbone receiving the same rationale as plain text, confirm the benefit of internalizing CoT.

## Additional Papers

6. eTorch-QNN: An Open and Extendable Low-Bit LLM Deployment Framework with ExecuTorch and QNN on Qualcomm NPUs | Not Relevant | Theory | Score: 4.0 | http://arxiv.org/abs/2612.40642v1
7. Certifying Multiple Instance Learning under Sparse Attention Score Perturbations | Not Relevant | Theory + Experiment | Score: 4.0 | http://arxiv.org/abs/2612.40613v1
8. PlateauTree: Hardware-Tile-Aligned Draft-Tree Speculative Decoding on Ascend NPUs | Not Relevant | Unclear | Score: 4.0 | http://arxiv.org/abs/2612.40521v1
9. Attending Yet Hallucinating: Inhibitory Evidence Deficits in Vision-language Models | Not Relevant | Theory + Experiment | Score: 4.0 | http://arxiv.org/abs/2612.40377v1
10. SIEVE: Estimate-Aware Clustering in the Query-Induced Space for Sparse Attention | Not Relevant | Experiment | Score: 4.0 | http://arxiv.org/abs/2612.40324v1
