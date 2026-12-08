# Daily Muon Paper Digest

## Top Highlights

1. When Momentum Becomes Stale: Avoidable Forgetting in Muon at Language Model Data Switches
Authors: Yanxi Xu, Geng-Ming Jiang
Link: http://arxiv.org/abs/2612.10927v1
Category: Muon Core
Paper type: Theory + Experiment
Relevance score: 20.0
Abstract: Staged pretraining changes the data mixture at known boundaries, but the optimizer's momentum still summarizes the previous mixture. We study what this stale momentum does under Muon when a data source is removed. Its share of the update input decays geometrically, but its effect on the update lasts far longer: ten updates after a web-to-Python switch at width 2048 the stale part is about a third of the input yet changes the update by about the update's full norm, whereas under normalization alone its effect would stay at its input share. In our main configuration Muon also forgets the removed web text more than AdamW at equal progress on code. We trace the persistence to Muon's orthogonalization: finite Newton-Schulz iteration saturates the response to strong stale directions, so the stale contribution stays long while the stale input shrinks, and a proposition for orthogonal blocks makes the linear and saturated regimes precise. Interventions support this account. In four models, shrinking the stored momentum is much weaker than shrinking its contribution to the update, and a pre-registered counterfactual that changes only how fast the stale contribution's length decays recovers about 60% of the benefit of clearing. In practice, clearing only Muon's matrix momentum at the switch, a known zero-cost operation, lowers endpoint web loss by about 0.13 nats per token without hurting code loss and holds on public checkpoints from 360M to 7B parameters, most clearly when a source is removed completely. Automatic detection of the switch failed, so the remedy applies at known boundaries. The main claims rest on pre-registered tests; Appendix A lists every registered decision, including the failed ones.

2. NS-ATTENTION: Newton-Schulz Transformations of Attention Outputs in Vision Transformers
Authors: Xiaohe Jiang, Guoqiang Zhang, Tianjin Huang, Ronghui Mu
Link: http://arxiv.org/abs/2609.27735v4
Category: Muon Core
Paper type: Theory + Experiment
Relevance score: 17.5
Abstract: Newton-Schulz (NS) iteration has recently been used in the Muon optimizer to transform update matrices during the training of large language models. Motivated by its spectral effect, we investigate applying NS directly to Transformer attention representations. We introduce Newton-Schulz Attention (NS-Attn.), a parameter-free transformation applied to the output of each attention head. Each head output is arranged as a feature-by-token matrix and normalized by its Frobenius norm. We then apply a finite NS polynomial step and restore the original norm. The objective is to reduce spectral concentration and increase effective rank before standard head merging and output projection. Across ViT and Swin on CIFAR-10 and CIFAR-100, NS-Attn. improves final-epoch accuracy in all 12 matched-seed comparisons, with mean gains of 0.25--0.83 percentage points. In a preliminary single run on ImageNet-1k, NS-Attn. improves JiT-B validation accuracy from 73.25% to 74.17%. ViT ablations show higher mean accuracy with one iteration than with two. Spectral analysis further shows reduced leading-eigenvalue concentration and increased effective rank. These gains incur additional inference latency.

3. Muon can fail silently on small blocks
Authors: Jinhua Wang, Leo Brunswic, Biswa Sengupta
Link: http://arxiv.org/abs/2612.08388v1
Category: Muon Core
Paper type: Theory
Relevance score: 17.0
Abstract: We identify silent failures of the Muon optimizer on small blocks, such as single attention heads or experts; these failures can pose as architectural effects. Muon orthogonalizes each update with a few polynomial steps, often in bfloat16, and on small blocks rounding can exceed the iteration's safety margin and make it diverge. Unguarded, the iteration failed in 6 of 8 pre-registered runs of a hybrid linear-attention model with per-head blocks. Half of the failed runs ended with a normal loss: normalized queries and keys can hide a blown-up block. No pre-registered run with a more precise fp16 iteration or a slightly wider margin failed. In our runs, Muon on whole matrices removed the failure from attention heads, whose blocks then merge into one large matrix, but not from experts, which stay small. Orthogonalizing a layer's expert output matrices jointly did not make failures detectably rarer in a pre-registered test. One such failure made our architecture search wrongly conclude that a linear-attention layer needs a lower bound on its decay; we give a checklist against such failures.

4. Towards a new topological stopping criterion for Neural Networks using Ricci Flow: The Gap Rule
Authors: Alexandre Caro, Spiros Georgakopoulos, Sotiris Tasoulis, Vassilis Plagianakos
Link: http://arxiv.org/abs/2612.11657v1
Category: Muon-Adjacent Experiments
Paper type: Experiment
Relevance score: 7.0
Abstract: Knowing when to stop the training of a neural network is an important problem in deep learning. Most early stopping methods use only loss-related metrics for the optimal stopping of a neural network. We introduce the Gap Rule, a topologically-grounded early stopping criterion for neural network training utilizing the stabilization of the Ricci Correlation. The Ricci Correlation is a scalar variable that measures the Pearson Correlation between metric tensors and Ricci curvature tensors of feature manifolds. We analyze how the Ricci Correlation stabilizes and how this stabilization process is a marker of Ricci flow through training time in the feature manifolds of a neural network. We benchmark the Gap Rule with loss-related stopping criteria such as Early Stopping and Correlation-Driven Stopping Criterion (CDSC) for the MNIST, Fashion-MNIST, and CIFAR-10 datasets. The Gap Rule achieves competitive performance with these classical methods while at the same time improves the interpretability of neural network training by enabling the visualization of the topological evolution of the feature manifolds through a single scalar variable and revealing the different phases of training. As the Gap Rule method does not need labels as input, but only a sample of test data points, it can potentially be applied on both supervised and unsupervised learning tasks, where data labels are absent, as it is a purely topological stopping criterion.

5. LLMs Hallucinate by Construction: The Neuroscience of Confabulation, Cortical Mitosis and Strange Dreams
Authors: Frederick von Rönge
Link: http://arxiv.org/abs/2612.11563v1
Category: Not Relevant
Paper type: Unclear
Relevance score: 16.5
Abstract: Standard autoregressive language models bind memory, reasoning, and speech inside a single residual stream terminated by final layer normalization. In this paper we show that hallucination is not a memory-storage defect: even with 100%-accurate associative memory, confabulation is manufactured by single-stream normalized geometry. Curbing it requires pre-readout resonance and surround gating, surgical division into two asymmetric hemispheres, and offline chimeric dreams. Across 33 multi-seed ($n=3$) 4,000-step WSD runs (11 arms, 34M params) and 7 baselines in a 512-token, 10-session world with zero [IDK] token, LayerNorm erases the 21% to 48% radial norm deficit on unseen entities (post-LN 0.995 to 0.999) despite $99.96 \pm 0.04$% to $100.00 \pm 0.00$% Kanerva recall, inflating noise $1.29\times$ to $1.92\times$ and driving $69.4 \pm 10.0$% median false confidence ($85.8 \pm 1.7$% stolen attributes). Weight-space orthogonalization (Muon NS-5) is the spectral dual: flattening singular spectra $3.0\times$ to $5.5\times$ lifts $34\times 34$ math (7.06% to 9.09%) while inflating $1 - \mathrm{AUROC}_{\mathrm{unk}}$ by $2.5\times$ to $3.4\times$. Surgical Cortical Mitosis cleaves a parent into $M=2$ asymmetric lobes (PKM left lobe on $16\times 24$D Kanerva cells; GeGLU/$\mathrm{ReLU}^2$ right lobe on a $4\times 96$D lens learning negative Mexican-Hat surround in 21/21 runs, $\tanh(γ_{\mathrm{hol}}) = -0.511$ to $-0.584$) under PMAX-2026 + PMIN and Strange Dreams, beating 8-expert ApexMoE 3-for-3 on $34\times 34$ math ($9.09 \pm 1.38$% vs. $7.28 \pm 1.16$%), cutting collision-perplexity SD $14.6\times$ ($11.67 \pm 0.45$), preventing $436\times$ to $802\times$ JEPA collapse, and reproducing callosal disconnection cliffs.

## Additional Papers

6. DRL for Joint UAV Trajectory, Active RIS Configuration, and Power Control in CoMP Networks | Not Relevant | Theory + Experiment | Score: 9.0 | http://arxiv.org/abs/2612.11640v1
7. Exact Hessian-Commutant Learning of Orthogonal Multi-Head Softmax Attention | Not Relevant | Theory + Experiment | Score: 8.5 | http://arxiv.org/abs/2612.11244v1
8. Just Point Transformers | Not Relevant | Experiment | Score: 6.5 | http://arxiv.org/abs/2612.11389v1
9. UniScene: A Unified Generative Scene Model for Jointly Predicting Appearance, Geometry, and Semantics from Sparse Views | Not Relevant | Unclear | Score: 6.5 | http://arxiv.org/abs/2612.10796v1
10. SparCity: Grounding 3D Generative Priors with Sparse Satellite Observations for Training-Free City-Scale Gaussian Splatting | Not Relevant | Experiment | Score: 6.5 | http://arxiv.org/abs/2612.10655v1
