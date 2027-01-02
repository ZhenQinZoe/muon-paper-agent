# Daily Muon Paper Digest

No strong matches today. Showing the best available 10 candidates.

## Top Highlights

1. PolarFlow: World-Guided Reinforcement Learning via Attraction and Repulsion for One-Step Driving Policies
Authors: Yuhao Wei, Ze Xu, Delin Ouyang, Chen Yang, Rende Cheng, Yingchen Wang
Link: http://arxiv.org/abs/2612.50734v1
Category: Not Relevant
Paper type: Unclear
Relevance score: 4.0
Abstract: World-action models (WAMs) leverage scenario prediction to provide flow-matching action experts with rich spatiotemporal priors for end-to-end autonomous driving. However, existing WAMs entangle scene conditioning and policy exploration with action-level noise and stochastic transitions, yielding redundant, noise-sensitive world features and limited, inefficient exploration for one-step planners. We train PolarFlow, a one-step planner, with world-guided RL that combines attraction and repulsion in control space. It aggregates multi-view dynamics into compact scene registers and injects these world representations into action generation via asymmetric joint attention and adaptive layer normalization. During training, ExploreNet queries the same registers to guide joint sampling of longitudinal acceleration and yaw rate sequences, generating a group of candidate trajectories per scene for RL. One-step reinforcement flow distillation maps signed advantages derived from intra-group reward differences to a single velocity target. This target jointly updates the world model and planner, steering the policy toward higher-reward maneuvers and away from lower-reward ones. Trained solely on NAVSIM, PolarFlow generates a single trajectory in one step, scoring 93.76 PDMS and 93.00 EPDMS on navtest. It also sets the state of the art in zero-shot planning on nuScenes and in closed-loop driving on HUGSIM and WorldEngine. Code is available at https://github.com/wyh-autonomy/PolarFlow.

2. Beyond Homogeneity: A Classification of Conservation Laws in Neural Networks
Authors: Alexandru Crăciun, Debarghya Ghoshdastidar, Harish Guruprasad Ramaswamy
Link: http://arxiv.org/abs/2612.50600v1
Category: Not Relevant
Paper type: Theory
Relevance score: 4.0
Abstract: A conservation law is a function of the parameters that remains constant along gradient flow, irrespective of the training data and the loss function. For homogeneous activations, one such law is known for each hidden neuron. We determine when nonconstant conservation laws exist, and whether the neuron laws account for all of them. For fully connected networks of any depth and width with biases and a non-affine real-analytic activation, a nonconstant law exists if and only if the activation is a shifted power or an exponential. In both cases every conservation law is, near a generic parameter, a function of the neuron laws. Without biases only monomials remain, and we count all laws for scalar output. The proof reduces the question to a single neuron. The gradient of a law acts on each hidden neuron through one number, and perturbing the neuron shows that this number vanishes unless the activation is a power or an exponential. The same idea classifies the laws of a recurrent layer, and it shows that deep convolutional networks have no laws for activations such as softplus, GELU, and $\tanh$. We also describe how the laws behave when attention, convolutional, and fully connected blocks are composed, and we bound the drift of the neuron laws when they are not exact. All theorems and propositions of the main text are formalized in Lean 4.

3. Beyond Dataset Boundaries: Attention-Guided Brain Tumor Analysis with Nature-Inspired Fuzzy Optimization and Anatomical Feature Fusion
Authors: Pranshu Jena, Umesh C. Pati, Pankaj Kumar Sa
Link: http://arxiv.org/abs/2612.50407v1
Category: Not Relevant
Paper type: Theory + Experiment
Relevance score: 4.0
Abstract: The two-stage segmentation and classification frameworks often yield crisp-boundary predictions that limit the ability of CNNs to address inter-class similarity and intra-class variability, as well as morphological feature-based tumor-class overlap, in brain tumor MRI. This remains susceptible to majority-class bias and dataset-specific overfitting, which collectively undermine its generalizability in clinically heterogeneous scenarios. To address this gap, our work proposes a morphologically fused Hand-Crafted (HC) deep feature classification task using a rule-based Fuzzy Classification Layer (FCL) and a nature-inspired Adam Leopard Hunting Optimization (ALHO) mechanism. An attentive segmentation-guided tumor RoI expansion strategy facilitates this framework, which is trained, evaluated, and tested, emphasizing cross-dataset-based generalization performance to overcome the poor generalizability of traditional two-stage frameworks, which lead to high failure rates. The proposed two-stage framework achieves an overall accuracy of 97.82%, improving on the baseline model by 2.33%. The inclusion of the HC block reduces the number of misclassified samples by 14, 59, and 10 on Figshare (Whole MRI), Sartaj, and Figshare (Segmented), respectively, compared to traditional deep feature extraction. These results demonstrate the feasibility of the two-stage framework for effectively addressing inter-class and intra-class issue, as well as bias towards the majority class.

4. From Adjacency to Similarity: Mitigating Periodic Weak Spots in Compressed Sparse Attention Indexers
Authors: Zecheng Tang, Peijie Diao, Jiaye Fu, Xinyao Rao, Liuxuan Sun, Minjun Yu
Link: http://arxiv.org/abs/2612.50290v1
Category: Not Relevant
Paper type: Theory + Experiment
Relevance score: 4.0
Abstract: Recent large language models (LLMs) use sparse attention for efficient long-context inference, with lightweight indexers selecting relevant keys for each query. Compressing adjacent keys into a single index key further reduces indexing cost, but it might introduce periodic weak spots: model performance can vary systematically as critical information shifts within a chunk and degrade substantially near chunk ends. We hypothesize that signal dilution accounts for this phenomenon and derive two-sided bounds relating within-group logit variance to signal dilution. To mitigate periodic weak spots, we introduce Spark-Regroup, which groups keys by query-aware similarity rather than positional adjacency. Spark-Regroup employs nested temporal and feature-space bisections to construct equal-sized groups within fully visible query--key rectangles, allowing groups to span original chunk boundaries. We evaluate Spark-Regroup against contiguous chunking using a training-free sparse-attention adaptation of Qwen3.6-35B-A3B. In a needle-in-a-haystack evaluation at a context length of 256K tokens, the contiguous baseline yields a best-to-worst phase gap of 28.71 percentage points, compared with 0.78 for Spark-Regroup. Overall, our results show that grouping keys by query-aware similarity mitigates periodic weak spots in compressed sparse attention indexers.

5. Cache Complete Cone Prefill for Local-Attention Decoders
Authors: Zhaoyun Chen, Kehan Liu, Li Ao, Yiyang Liu, Xianquan Yan
Link: http://arxiv.org/abs/2612.50232v1
Category: Not Relevant
Paper type: Unclear
Relevance score: 4.0
Abstract: Prefill processes a prompt before generation begins and contributes directly to the time to first token. In decoders with local attention, part of this work affects neither the next token nor any later one. We propose Cache Complete Cone Prefill (C3P), a training- and calibration-free accelerator for local-attention decoders that retains pretrained weights and the native decoding interface. C3P traces dependencies backward from the requested logits and the cached state read by later decoding, then executes only the resulting cone. We prove that it reproduces both exactly in real arithmetic and is minimal among schedules that only delete original operations. We derive closed-form expressions for how many token positions each layer must process, explaining how prompt length, attention window size, and model depth determine the available savings. On an A100, C3P reduces BF16 Mistral-7B prefill latency by up to 10.6% over a FlashAttention-2 baseline that already uses final-layer slicing, and the gain holds inside the vLLM serving engine. It carries over to current hybrid models, including mixture-of-experts models, where it grows with prompt length. We further ask whether an exact method could keep less by storing the cached state in another form, and establish conditions under which the information in the cone's inputs cannot be discarded. In sum, C3P combines training-free, plug-and-play prefill acceleration with rigorous guarantees on exactness and computational minimality.

## Additional Papers

6. MAGE: Matrix-Weighted Attention Graph Energies for LLM Family Fingerprinting | Not Relevant | Theory + Experiment | Score: 4.0 | http://arxiv.org/abs/2612.50197v1
7. Mask Fields in Video Diffusion Transformers: Diagnosing and Calibrating Internal Localization for Training-Free Editing | Not Relevant | Unclear | Score: 4.0 | http://arxiv.org/abs/2612.50053v1
8. TTT-Scene: Persistent Scene Memory for Real-Time Interactive 4D Scene Generation | Not Relevant | Experiment | Score: 4.0 | http://arxiv.org/abs/2612.50049v1
9. LDIS: Efficient Long-Context Training Data Synthesis via Interleaved Study | Not Relevant | Experiment | Score: 4.0 | http://arxiv.org/abs/2612.49969v1
10. DraftFormer: Drawing-wide Attention for Panoptic Symbol Spotting in CAD Drawings | Not Relevant | Experiment | Score: 4.0 | http://arxiv.org/abs/2612.49911v1
