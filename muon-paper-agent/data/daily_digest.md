# Daily Muon Paper Digest

## Top Highlights

1. Optimizer State as Implicit Protection Against Catastrophic Forgetting
Authors: Pegah Golestaneh, Simon Lucey, Hemanth Saratchandran
Link: http://arxiv.org/abs/2612.16785v1
Category: Muon-Adjacent Theory+Experiments
Paper type: Theory + Experiment
Relevance score: 12.5
Abstract: Continual learning methods typically limit forgetting through explicit mechanisms such as replay, regularization, or gradient projection. Many optimizers, however, already keep a state built from past gradients. We ask whether this state can itself provide memory across tasks. We revisit Shampoo in its original form, which sums matrix-valued gradient statistics over all steps and applies the preconditioned step without rescaling it to match another optimizer. We call it Ungrafted Shampoo. Practical Shampoo later replaced the sum with an exponential moving average (EMA) and added this rescaling, known as grafting, for faster single-task training. Using a first-order analysis of old-task outputs, we show that the accumulated statistics of Ungrafted Shampoo suppress updates along directions that received much gradient energy in the past. Under sum accumulation, this protection cannot weaken over time, whereas an EMA gradually loses it. We also derive a lower bound on first-order progress, which shows that this protection does not freeze learning: Shampoo can still make progress along directions with little accumulated energy. Across multilayer perceptrons, a Vision Transformer, a ResNet, and a pretrained GPT-2 model, Ungrafted Shampoo consistently forgets less than Muon and AdamW. By modifying Shampoo's state directly, we show that both the overall size of its updates (scale) and their direction-dependent weighting (geometry) contribute to retention. These results suggest that, in continual learning, the original form of Shampoo keeps a protection that later heuristics weaken, and that accumulated optimizer state can act as an implicit cross-task memory.

2. The Nature of Optimization in Deep Learning
Authors: Yiheng Zhang, Kaiyan Zhao, Yiming Wang, Leong Hou U
Link: http://arxiv.org/abs/2612.12284v3
Category: Muon-Adjacent Theory
Paper type: Theory
Relevance score: 11.0
Abstract: Consider a setting that isolates optimization dynamics from generalization and data distribution shifts. Classical optimization theory treats training as a local convergence problem near a stationary minimum. In this work, we argue and demonstrate that a defining regime of deep learning optimization is instead stability-constrained traversal: preserving net progress along a hidden, persistent descent path buried inside violent transverse canyon oscillations under a strict step budget. We formalize this principle as Output-Space Descent Shaping, seeking parameter updates that maximize a relative descent floor ($Z_{\mathrm{YH},φ}$) across all identifiable output directions. This formulation directly resolves the mechanism of Muon: under isotropic inputs at zero signal scale and identical step budgets, exact Muon emerges as the unique optimum, delivering a quantifiable descent speedup over normalized SGD even when the persistent downhill direction is unaligned with any singular axis and the singular basis rotates at every step. Lifting the isotropic-input assumption leads to a Sylvester equation whose unique solution defines a new optimizer family, YHO, unifying normalized SGD and exact Muon as its isotropic endpoints. Crucially, rather than inheriting the Newtonian paradigm of inverting local curvature, YHO uses the input feature second-moment matrix solely to measure how parameter-space budgets translate into output-space displacements.

3. PipeTempo: Stagewise Accumulation for Asynchronous Pipeline-Parallel Training
Authors: Artavazd Maranjyan, Philip Zmushko, Dan Alistarh, Volkan Cevher
Link: http://arxiv.org/abs/2612.17260v1
Category: Muon-Adjacent Theory+Experiments
Paper type: Theory + Experiment
Relevance score: 9.5
Abstract: In GPU-rich language-model pretraining, large concurrent batches can improve hardware utilization, but synchronous training combines them into large batches per optimizer update, leaving fewer optimizer updates within a fixed token budget. We show that asynchronous training can improve model quality with smaller update batches at the same concurrent batch size and token budget, despite stale gradients. We introduce PipeTempo, which sets each pipeline stage's accumulation interval from its local delay. Later stages use smaller batches and update more often, enabling more frequent updates than PipeDream-2BW while limiting local staleness to one update and retaining at most two weight versions per stage. We generalize the convergence analysis of stochastic conditional-gradient updates with momentum to coupled pipeline stages with arbitrary fixed accumulation intervals. Under an expected $μ$-Kurdyka-Łojasiewicz condition, we prove convergence for both PipeTempo and PipeDream, preserving the synchronous method's leading $\widetilde{O}(\varepsilon^{-3})$ stochastic complexity for expected loss gap $\varepsilon$. Language-model pretraining experiments with Muon on FineWeb-Edu show lower validation loss than synchronous training, PipeDream, and PipeDream-2BW at matched token budgets and large concurrent batch sizes.

4. Marc: Compressing Residuals While Preserving Weighted Residual Energy
Authors: Kai Hu, Syed Sadaqat Ali Shah, Hua Huang
Link: http://arxiv.org/abs/2612.16710v1
Category: Muon-Adjacent Theory+Experiments
Paper type: Theory + Experiment
Relevance score: 9.0
Abstract: AdamW stores full-resolution first and second moments for every parameter, creating a major memory bottleneck at scale. Factorized optimizers shrink this footprint by compressing the entire second moment, but discard fine-grained coordinatewise scale information. Building on the common-decay decomposition of the second moment into squared momentum and accumulated prediction-error variance, retaining dense momentum and factoring only this residual error requires just $mn+m+n$ state entries for an $m\times n$ matrix. We further prove that a weighted residual energy is uniquely determined by row and column means if and only if its weights are additive across axes. This yields Marc (Marginally additive residual correction), which pairs a dense historical direction with a clipped innovation scaled by an additive squared gain whose historical energy budget is provably bounded. Across Pythia-1B continued pretraining, 550M and 225M WSD language pretraining, 8-task downstream benchmarks, and Vision Transformers (ViT-S/16 and ViT-S/4), Marc matches or outperforms AdamW at half the optimizer state while running $2.18\times$--$2.49\times$ faster per optimizer step in single-pass Triton execution, and its mechanism transfers effectively to Adam-mini, Adafactor, and Muon.

5. SHD-MEIS: When to Limit and When to Debunk an Online Rumor
Authors: Jun Zhang, Xiao-Kun Wu, Tong Qian
Link: http://arxiv.org/abs/2612.16489v1
Category: Muon-Adjacent Theory+Experiments
Paper type: Theory + Experiment
Relevance score: 7.5
Abstract: Containing an online rumor requires deciding when to limit its visibility and when to rebut it. Models that treat the discussion as one stream of messages do not show which part of it an intervention changes. This paper views the discussion as Fourier analysis views a waveform, as a weighted superposition of components, and proposes SHD-MEIS, which estimates the components and schedules interventions on them. SHD-MEIS has three parts. The spectral-Hawkes decomposition (SHD) writes the intensities of spreading and doubting messages as the response to the original post plus waves triggered by earlier messages, multiplied by a daily rhythm whose logarithm is a Fourier series, with spreading suppressed by visible doubt. On the fitted decomposition, a throttling window lowers the weights of the spreading components and a debunk post injects a wave of doubt, so containment becomes a scheduling problem under operational limits. The matrix-based evolutionary intervention scheduler (MEIS) encodes a schedule as a channel-by-time matrix, starts from a leverage map that measures when each action pays, and evolves schedules with operators that keep windows and posts intact. The schedules found act at once, follow the rhythm of attention and debunk sparingly and early. On held-out Weibo rumor cascades, MEIS approaches an exhaustive search of throttling windows at a small fraction of its evaluations and outperforms greedy, rule-based and general-purpose optimizers; given its leverage-guided start, differential evolution reaches the same level, so the leverage map carries over to other optimizers.

## Additional Papers

6. Weighted Copula-Veto for Robust and Efficient Layer Pruning of Large Language Models | Muon-Adjacent Theory+Experiments | Theory + Experiment | Score: 7.0 | http://arxiv.org/abs/2612.17189v1
7. TFPP-LLM: Temporal-Frequency Poly-Scale Patching for LLM-Based Topology-Agnostic Mobile Traffic Forecasting | Not Relevant | Unclear | Score: 7.5 | http://arxiv.org/abs/2612.16676v1
8. Code as Pixels: Language Model Programs for Better Image Diffusion | Not Relevant | Experiment | Score: 7.0 | http://arxiv.org/abs/2612.17346v1
9. Lifting 2D Stylizers to 3D: Plug-and-Play Style Transfer for Gaussian Splatting | Not Relevant | Theory + Experiment | Score: 6.5 | http://arxiv.org/abs/2612.16687v1
10. Reduced order modeling of parameterized problems with discontinuities via spline-based learning | Not Relevant | Experiment | Score: 6.0 | http://arxiv.org/abs/2612.17053v1
