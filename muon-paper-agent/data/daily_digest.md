# Daily Muon Paper Digest

## Top Highlights

1. NePO: Matrix-Free Multilevel Preconditioning and Learned Optimization for Injective Surface Parameterization
Authors: Leyi Zhu
Link: http://arxiv.org/abs/2612.29053v1
Category: Muon-Adjacent Theory
Paper type: Theory
Relevance score: 4.0
Abstract: Standard low-distortion surface parameterization solvers such as SLIM and Composite Majorization rely on CPU sparse direct factorizations, whose fill-in scales superlinearly with mesh resolution (O(N^1.5-N^2)). Matrix-free GPU alternatives---including diagonal Newton steps, L-BFGS, and 1-hop graph neural optimizers---execute in O(N) time per iteration, but converge slowly on curved surfaces because Tutte-collapsed triangles create severe local stiffness jumps (~10^16) while 1-hop stencils diffuse low-frequency error slowly across large mesh diameters. We study a matrix-free multilevel framework built around two complementary components: (1) a seam-triangle diagonal Galerkin BPX preconditioner, and (2) NePO (Neural Parameterization Optimizer), an unsupervised learned multigrid optimizer trained solely on small synthetic grids (14x14 to 38x38, <= 2.7K faces). Under piecewise-constant cluster prolongation, translation invariance of finite-element gradients cancels every interior triangle, so the exact 2x2 block diagonal of P^T H_FEM P across all hierarchy levels reduces to O(F) scatter additions over seam triangles alone, reusing fine-level SVDs with zero sparse matrices and zero interior cluster shear. Paired with median-scale H^{-1/2} whitening, radial asinh compression, SO(2)-equivariant V-cycle blocks, per-vertex inversion truncation (Local-LIT), and directional boundary truncation (Planar-DAT), a 113.7K-parameter model trained in 823 s generalizes zero-shot across unseen real meshes, ARAP distortion, and foldover untangling. Project page and interactive demo: https://zlyfunction.github.io/nepo/ . Code: https://github.com/zlyfunction/nepo . Developed in collaboration with Google Gemini.

2. From Relevance to Utility: Yuanbao Search for LLM Agents
Authors: Yu Lu, Lixin Zou, Jane Xi, Kailin Jiang, Haiming Xu, Dujun Qing
Link: http://arxiv.org/abs/2612.29115v1
Category: Not Relevant
Paper type: Theory
Relevance score: 4.0
Abstract: Yuanbao Search is a Tencent-built search engine designed for LLM agents rather than human browsing. Conventional search systems primarily optimize human-centric relevance and interaction signals, which are not directly aligned with the utility of retrieved documents for downstream LLM generation. To bridge this gap, we unify retrieval, ranking, and document selection under a single Query-Specific Rubric. The rubric is produced by a coarse-to-fine pipeline at scale and defines utility for individual documents and for document sets. A Labeler predicts document utility for retrieval and ranking. A fixed evaluator uses the same rubric to score sets during training of an offline selection teacher, whose selections supervise the online Gist Selector through distillation. Alignment alone is not sufficient, because long-document ranking and set selection must also fit the serving budget. FineGist compresses each document into a segment-level Gist memory that is computed offline, frozen after multi-task pre-training, and reused across queries, and hierarchical KV reuse substantially reduces document-side storage. The Gist Selector compresses each candidate into a few Gist states and reads a compact candidate pool before choosing a set. Both stages stay within the production latency budget, and the compressed ranker remains close to the uncompressed upper bound. Deployed in Yuanbao Search, the pipeline improves end-to-end answer quality by 11.30% over the online production baseline.

3. Your Large Vision-Language Model Already Knows How to Localize Changes
Authors: Jae-Woo Kim, Hyeongbeom Kim, Ue-Hwan Kim
Link: http://arxiv.org/abs/2612.28977v1
Category: Not Relevant
Paper type: Experiment
Relevance score: 4.0
Abstract: Visual change understanding necessitates both seeing and saying. However, existing approaches typically realize only one of these capabilities: LVLMs excel at saying changes but struggle to precisely see them, whereas localization-only methods can accurately see changes but lack the semantic capacity to say what those changes represent. To fill this gap, we endow LVLMs with the ability to reliably see changes. By investigating the attention head representations in frozen LVLMs, we find that a small subset of attention heads ($\leq$$0.7\%$ of all attention heads) already encodes change-informative spatial evidence. We excavate these heads by measuring their attention sum deviation from an unchanged self-reference baseline and their spatial consistency across both image directions. Despite being selected without pixel-level supervision, these heads produce responses that closely align with the ground truth. Furthermore, we diffuse their attention through semantic affinities extracted from the frozen vision encoder---rendering stable maps for effective SAM refinements. Extensive experiments across diverse change localization benchmarks demonstrate that our training-free framework substantially surpasses LVLM-based baselines and matches dedicated localization-only approaches. Our results suggest that LVLMs encode an innate spatial understanding of changes via distinct attention patterns, which, combined with their world knowledge and strong descriptive capabilities, enables comprehensive and generalizable change understanding.

4. ARGO: A Regional-Global Joint Method for Region-Flexible Weather Forecasting
Authors: Yifei Ding, Jindong Tian, Ronghui Xu, Chenjuan Guo, Bin Yang
Link: http://arxiv.org/abs/2612.28822v1
Category: Not Relevant
Paper type: Experiment
Relevance score: 4.0
Abstract: Regional weather forecasting is crucial for many domains such as transportation, energy and disaster prevention. Existing data-driven methods typically perform global forecasting directly or build weather forecasting systems tailored to specific regions. However these paradigms present two key limitations: (1) generalization across regions with different geographical locations and spatial extents, and (2) filtering relevant global information to guide regional prediction. To address these challenges, we propose ARGO, a regional--global joint method for region-flexible weather forecasting. To support regions with varying locations and spatial extents, ARGO combines Geo-aware Position Encoding (GaPE), random regional sampling, and an auxiliary alignment loss to learn transferable forecasting patterns and compatible geographical representations. To filter global information, a Global Token Router (GTR) selects relevant nearby and remote tokens while retaining broad global context, followed by latent-space cross-attention for regional--global fusion. Experiments at 0.25° resolution show that ARGO outperforms state-of-the-art baselines in regional forecasting and generalizes across different regions without retraining from scratch.

5. Lossless but Meaningless: A Diagnostic for Latent Communication in Multi-Agent LLMs
Authors: Qinglin Zeng, Jusheng Zhang, Luozhang Xu, Jiangqi Huang, Ningyuan Liu, Jin Jiang
Link: http://arxiv.org/abs/2612.28783v1
Category: Not Relevant
Paper type: Experiment
Relevance score: 4.0
Abstract: A growing line of work lets large language model (LLM) agents communicate through latent signals such as KV-caches, hidden states, embeddings, or fused caches, rather than text, reporting large speedups and accuracy gains over text-based multi-agent systems (MAS) and single agents. The case rests on a "lossless" intuition: passing continuous state preserves information that text serialization discards, so it should escape the information bottleneck of language. We ask whether, under matched configurations, latent communication actually buys accuracy. We answer with a reusable diagnostic, Latent Channel Utility (LCU), which reads three probes (causal ablation, decodability, and attention utilization) through a $\mathcal{V}$-usable-information lens, together with a short principle that makes the intuition precise: Shannon-losslessness does not imply usable information. Across four channel types, two model families, and seven tasks, LCU reveals two regimes. Training-free channels are inert: ablating or shuffling them leaves accuracy unchanged, their contents decode to question-independent placeholders, and the receiver barely attends to them, so latent collaboration reduces to an expensive single agent. The only channel that carries decodable information is a trained one, and even it is fragile: within a single model pair its effect flips sign across tasks, it never beats simply using the stronger model, and its apparent gains vanish once the baseline is allowed a chain of thought. A single predictive law explains both regimes: latent communication helps only when the channel is trained to be decodable in the receiver's space and the donor supplies the information the receiver lacks. Lossless transmission of activations is not transmission of meaning.

## Additional Papers

6. Where Do Spatial Answers Come From? Tracing Utility Across the Visual Scene | Not Relevant | Experiment | Score: 4.0 | http://arxiv.org/abs/2612.28669v1
7. TRACE: Temporal Relevance Attribution for Clinical Explanations | Not Relevant | Experiment | Score: 4.0 | http://arxiv.org/abs/2612.28628v1
8. SightLine: What a Vision-Language Model Reads From an Image Is Not What It Answers From | Not Relevant | Experiment | Score: 4.0 | http://arxiv.org/abs/2612.28565v1
9. Let It Go: Reliable Online Evolution of System Policies with Humans Out of the Loop | Not Relevant | Unclear | Score: 4.0 | http://arxiv.org/abs/2612.28558v1
10. Injecting Flashback-Style Spatio-Temporal Signals into Self-Attention for POI Recommendation | Not Relevant | Theory + Experiment | Score: 4.0 | http://arxiv.org/abs/2612.28530v1
