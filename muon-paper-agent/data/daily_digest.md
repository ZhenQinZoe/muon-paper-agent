# Daily Muon Paper Digest

## Top Highlights

1. Training-Loss Guarantees for Muon with Finite-Step Newton--Schulz Orthogonalization
Authors: Anirbit Mukherjee, Amartya Roy
Link: http://arxiv.org/abs/2610.03306v3
Category: Muon Core
Paper type: Theory + Experiment
Relevance score: 20.5
Abstract: Existing convergence analyses of Muon either assume exact orthogonalization or analyze classical Newton--Schulz polynomials, and guarantee only stationarity, so it is unresolved what Muon's five tuned Newton--Schulz steps preserve and whether that suffices to reach a prescribed neural-network training loss. We establish a finite-time training guarantee that accounts for both momentum accumulation before orthogonalization and the tuned finite-step update. For full-batch training of a sufficiently wide two-layer ReLU network with fixed random output weights and a positive-definite limiting neural tangent kernel, we prove that Muon reaches any target empirical squared loss $\varepsilon>0$ with high probability over initialization. For every momentum parameter $μ\in[0,1)$, a target-dependent constant learning rate proportional to $(1-μ)\sqrt{\varepsilon}$ yields a hitting-time bound of $O((1-μ)^{-1}\varepsilon^{-1/2})$, with other problem parameters fixed. The sufficient width is independent of both target accuracy and momentum. The analysis shows that the tuned Newton--Schulz map preserves alignment with the momentum buffer while bounding the update's spectral norm. Control of gradient variation near initialization transfers this alignment to the current gradient, ensuring descent until the target is reached without requiring exact orthogonalization. Numerical experiments support these mechanisms at widths below the sufficient theoretical threshold: gradient-update alignment remains above the analytical reference, and all 30 runs across six widths and five student initializations on a fixed teacher-student dataset reach the target loss while maintaining kernel positivity.

2. Toner: Improving Muon and AdamW with Input Geometry
Authors: Mohamad Amin Mohamadi, Kaiyue Wen, Tianhao Wang, Zhiyuan Li
Link: http://arxiv.org/abs/2612.47176v1
Category: Muon Core
Paper type: Experiment
Relevance score: 19.5
Abstract: In transformers, layer inputs are strongly anisotropic: they have much larger components along a few directions than along the rest. Yet standard pretraining optimizers such as Muon and AdamW do not explicitly account for this input geometry. We introduce Toner, a lightweight preconditioning rule that uses each layer's running input second moment to construct updates in transformed coordinates where layer inputs are better conditioned and map them back to the original weights. Applied to Muon (MuonT), this places inverse powers of the input second moment before and after orthogonalization, paired with weight decay shaped by the outer factor. Although the coordinate derivation uses equal exponents on both sides, the inner and outer factors play distinct roles: the inner factor primarily reorients the update, while the outer factor rescales output changes along each input direction. Decoupling the two exponents to use stronger inner than outer preconditioning works markedly better in practice. The same preconditioning rule extends to AdamW (AdamT) with equal exponents. Across Marin and modded-nanoGPT pretraining, MuonT (up to 1.2B parameters) and AdamT (up to 520M) match or improve on their base optimizers, with larger gains at larger batch sizes. At 1.2B, MuonT saves an estimated 13.0% of tokens at a 4M-token batch while adding under 2% to training time, and 22.5% at an 8M-token batch; at 130M, it beats Muon using one-third fewer updates at the same token budget.

3. Demystifying Maximum Attention-Logit Dynamics in Muon Training
Authors: Tianyu Ruan, Fengzhuo Zhang, Shenggui Li, Shuche Wang, Tianwei Zhang, Shihua Zhang
Link: http://arxiv.org/abs/2612.46356v1
Category: Muon Core
Paper type: Experiment
Relevance score: 15.0
Abstract: Muon has been widely adopted in language-model training due to its superior efficiency, yet the origin of its excess late-stage attention-logit growth remains unclear. Our work systematically investigates the maximum attention-logit dynamics in Muon training. First, by comparing different attention implementations and numerical precisions, we show that excess late-stage growth appears only with FlashAttention (FA) in Brain Floating Point 16 (BF16), indicating that it is not intrinsic to the optimizer design but originates from numerical errors. We further find that, after an early transient, the resulting gradient errors become persistently rank-one, with stable directions and consistent signs, causing them to accumulate coherently rather than cancel and producing structured high-logit heads. Second, motivated by this structure, we analyze a representative retrieval task with additive rank-one gradient errors and prove that the precision-induced logit gap is negligible in the early stage but becomes dominant later, directly linking the observed errors to the two-stage logit growth. Finally, we identify the FA intermediate quantities most responsible for this growth and mitigate it by selectively increasing their precision. Experiments show that these interventions provide a new trade-off between training performance and logit magnitude relative to existing methods.

4. Optimizer Choice at Fixed Token and Time Budgets in Small Transformer and Mamba-2 Language Models
Authors: Kavin Ravi
Link: http://arxiv.org/abs/2612.45397v1
Category: Muon-Adjacent Experiments
Paper type: Experiment
Relevance score: 12.0
Abstract: Optimizer comparisons for language-model pretraining depend on the tuning protocol, the training budget, and whether cost is counted in tokens or in time. We compare AdamW, Muon, Shampoo, and sampled-Fisher K-FAC on Transformer and Mamba-2 language models with about 150M and 300M parameters. Each advanced optimizer acts on the same hidden linear matrices, and an AdamW fallback updates the remaining parameters. The protocol was frozen before the final runs: 376 calibration runs select configurations at 67.1M training tokens, and 48 final runs train on 536.9M FineWeb-Edu tokens with three paired seeds. Under this protocol no advanced arm has lower validation loss than AdamW at AdamW's completion time. K-FAC's mean Mamba-2 validation loss is lower by 0.0010 and 0.0055 nats/token at 1.98 and 2.85 times the training time, with test differences of mixed sign. Muon leads AdamW by 0.87 nats/token on both Transformers at the selection budget and finishes 0.2233 behind on the 300M Transformer. Nine post hoc runs examine Muon's weight decay. Decoupled decay is multiplied by the learning rate, so the untuned coefficient of 0.1 shrinks Muon's matrices 7 to 200 times as fast per update as AdamW's. Rescaling Muon's coefficient to equalize that rate, with nothing else retuned, puts Muon 0.1186 nats/token ahead of AdamW on the 300M Transformer over three seeds, and 0.0715 ahead at AdamW's completion time. On one seed each, the same change puts Muon 0.1564 ahead on the 150M Transformer and within 0.02 of AdamW on both Mamba-2 models. The frozen protocol's Muon result therefore reflects its decay setting and its short selection budget. Calibration consumed 35% of the 658 recorded GPU-hours.

5. A Square Law for Directional Curvature in Deep Linear Networks
Authors: Yiheng Zhang, Jiayu Chen, Leong Hou U
Link: http://arxiv.org/abs/2612.46266v1
Category: Not Relevant
Paper type: Unclear
Relevance score: 12.5
Abstract: Optimizers such as Muon and Adam are widely used to train deep neural networks, yet their update geometry is often studied one matrix at a time. In a deep network, first-order descent adds across layers, but curvature couples every pair. Can the same feature of an update predict both? We compare gradient, entrywise sign and polar updates of equal length in each layer of a deep linear network under squared loss. For each rule we compute a coefficient $q$ from the projection of the update onto the leading gradient mode. In a joint limit of depth and width, we prove that with high probability at Gaussian initialization, first-order descent relative to the gradient is asymptotic to $q$ and relative curvature to $q^2$. In particular, the gradient-to-polar curvature ratio is asymptotic to the network width. The dominant interactions each multiply two projections, one from each layer. Their common sign preserves the square law when we sum over all pairs.

## Additional Papers

6. Sensing Privacy in ISAC: A General Design Framework Based on Misspecified CRB | Not Relevant | Theory + Experiment | Score: 6.0 | http://arxiv.org/abs/2612.46737v1
7. SLIM-Q: Empirical Analysis of Tied-Embedding Compression, Vocabulary Pruning, and Asymmetric Quantization for Edge SLMs | Not Relevant | Theory + Experiment | Score: 6.0 | http://arxiv.org/abs/2612.46551v1
8. Bio-MATR: Rhythm-Aware Spectral Encoding and Sensitivity-Guided Reconstruction for EEG Representation Learning | Not Relevant | Theory + Experiment | Score: 5.5 | http://arxiv.org/abs/2612.46472v1
9. Democratizing AI Safety Training: A Framework for Federated Inference Guardrail Deployed on Language Models | Not Relevant | Unclear | Score: 5.0 | http://arxiv.org/abs/2612.47121v1
10. False Witnesses: When Irrelevant Facts Change Transformer Answers | Not Relevant | Experiment | Score: 5.0 | http://arxiv.org/abs/2612.47085v1
