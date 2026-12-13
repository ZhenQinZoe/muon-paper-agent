# Daily Muon Paper Digest

No strong matches today. Showing the best available 10 candidates.

## Top Highlights

1. Mitigating Numerical Hallucinations in LVLMs via Counting-Sensitive Visual Enhancement
Authors: Yaying Chen, Kelu Yao, Zhenxin Qin, Junxiao Xue, Chenghui Lv, Yekai Huang
Link: http://arxiv.org/abs/2612.16722v1
Category: Not Relevant
Paper type: Theory + Experiment
Relevance score: 4.0
Abstract: Large Vision-Language Models (LVLMs) rely on visual counting across many vision-language tasks, such as chart understanding, geometric reasoning, and multi-step visual reasoning. However, LVLMs still suffer from numerical hallucinations, generating quantities that are inconsistent with the visual input. Existing studies have primarily focused on mitigating object hallucinations, but they cannot effectively address the more complex numerical hallucinations that require quantity aggregation beyond object recognition. In this work, our attention analysis suggests that visual counting is not reducible to object recognition, but requires quantity aggregation from count-relevant visual evidence in middle-to-late layers. Motivated by this finding, we propose a training-free framework that identifies count-relevant image regions and enhances the LVLM's attention toward them. Specifically, we define the Counting-Relevant Sensitive (CRS) score with SAM-derived instance masks to identify attention heads most sensitive to counting cues, thereby localizing key counting evidence. We further introduce Counting-Sensitive Visual Enhancement (CSVE) to enhance the LVLM's attention to these regions during inference. Experiments across counting benchmarks and LVLM architectures show that CSVE can improve counting accuracy without additional training.

2. Training-Free Agent-Object Interaction Video Generation via Target Grounding and Frequency-Selective Guidance
Authors: Jaehyun Lee, Nojun Kwak
Link: http://arxiv.org/abs/2612.16660v1
Category: Not Relevant
Paper type: Experiment
Relevance score: 4.0
Abstract: Recent advances in Image-to-Video (I2V) models have expanded their applicability beyond general video generation, including agent-object interactions directly from a single image. Using learned motion priors, these models can infer how an embodied agent approaches and manipulates a target object without predefined trajectories. However, general I2V models struggle to identify a specific target instance from text alone. To address this, recent target-aware methods rely on costly fine-tuning on curated datasets, yet they mainly focus on locating the target and still often fail to complete the prompted actions. To bridge this gap without costly model retraining, we propose a training-free framework that guides a frozen pretrained I2V model at inference time. Specifically, we introduce Attention-Mass Guidance (AMG) to optimize early video latents and locate the intended object, while Blended Low-Pass Guidance (BLG) improves interaction motion through selective frequency blending. Extensive experiments demonstrate that our method outperforms the training-based baseline in sustained contact and manipulation while maintaining strong temporal consistency and visual quality.

3. GeoFocus: Reallocating Visual Tokens to Where MLLMs Look for Training-Free Ultra-High-Resolution Remote Sensing VQA
Authors: Yuzeng Chen, Pengyu Dai, Junjue Wang, Hongruixuan Chen, Jian Song, Junshi Xia
Link: http://arxiv.org/abs/2612.16608v1
Category: Not Relevant
Paper type: Experiment
Relevance score: 4.0
Abstract: For multimodal large language models (MLLMs), visual question answering on ultra-high-resolution (UHR) remote sensing images is a challenge not only of resolution but also of how a fixed token budget is allocated, as resizing leaves only a few tokens for tiny evidence and a crop drops the scene around it. A pilot study suggests that the MLLM already knows much of where the evidence lies, yet attention sinks mask this signal, as raw attention peaks in the evidence for only 1.6% of held-out questions against 55.5% for relative attention. Inspired by human perception, which resolves fine detail where the eye fixates while peripheral vision keeps the surrounding scene in view, this work presents an Attention-Guided Geospatial Focusing framework (GeoFocus), which reallocates the token budget toward where the model looks. In GeoFocus, sink-suppressed relative attention divides the question attention by its question-independent default and averages the middle layers into a fixation map of where the model looks. Context-preserving focus warping then gives the fixated regions more of the same budget through a continuous warp that keeps the whole scene in view and its objects in order, and scene-anchored native zoom anchors native detail to its place in this focused view, with confidence arbitrating between their answers. Spending a fixed budget where the model looks, GeoFocus resolves small evidence in fine detail while keeping its geospatial context. Training-free and plug-and-play, GeoFocus achieves leading average accuracy among the compared methods on four UHR remote sensing benchmarks and improves a variety of MLLMs. Code and models will be released at https://github.com/YZCU/GeoFocus.

4. TesserOn: Synchronized Multi-View Video Virtual Try-On from a Single Video
Authors: Xiangyu Sai, Loc-Phat Truong, Hugo Bertiche, Alberto Garcia-Garcia, Thabo Beeler, Sergio Orts-Escolano
Link: http://arxiv.org/abs/2612.16588v1
Category: Not Relevant
Paper type: Unclear
Relevance score: 4.0
Abstract: Judging a garment means seeing it on a moving person from every side. Current virtual try-on (VTON) delivers only part of this: video VTON is tied to the camera that filmed the person, multi-view VTON is frozen in time, and chaining the two lets the errors of the first stage spread to every generated view. We present TesserOn, which generates synchronized multi-view try-on videos from a monocular video, a garment image, and view-specific body conditions with one unified network. TesserOn tiles the views of a time instant on a canvas and stacks canvases along time, so that editing the garment in the observed view and synthesizing the unobserved views become a single inpainting problem, solved by a pretrained image DiT without new view or temporal layers. NCS-PosMap, a new dense body representation, combines invariant anatomical colours with view-dependent normal shading to condition generation and guide correspondence routing in Structured Cross-View Attention (SCVA), without requiring camera parameters as network inputs. A role-conditioned training scheme with noise-perturbed context enables the network to autoregressively extend its outputs across time and viewpoints spanning $360^\circ$. Area-weighted flow matching up-weights supervision on the regions to be generated. As a video VTON model on our ViViD test subset, TesserOn lowers FVD from 74.6 to 47.0 and LPIPS from 0.063 to 0.038 against the best competing result for each metric; on MV-Fashion, the complete TesserOn reduces paired novel-view FVD from 456.0 to 29.7 and LPIPS from 0.112 to 0.055 against a retrained Eevee + MV-Adapter cascade, evaluated across nine generated viewpoints. Code is available at: https://github.com/locphattruong/TesserOn

5. Fill in the Blanks: Efficient Cloze-Based User Profiling for Personalized Recommendation
Authors: Hongren Wang, Tianjun Wei, Yingpeng Du, Jie Zhang
Link: http://arxiv.org/abs/2612.16498v1
Category: Not Relevant
Paper type: Experiment
Relevance score: 4.0
Abstract: Utilizing LLMs to profile users has emerged as a promising paradigm for accurate recommendations. However, most existing methods rely on free-form profiling, which incurs massive computational cost and latency in both the training and inference phases. Specifically, exploring user profiles with reinforcement learning (RL) increases computational overhead across repeated rollouts, while the token-level autoregression of LLMs over millions of users further compounds these costs. Notably, we observe that user profiles summarized by LLMs are essentially \emph{form-free} rather than semantic-free, they can be covered by a finite set of templates with cloze blanks. Motivated by this, we propose ClozeRec, a cloze-based personalized user profiling framework that enhances both effectiveness and efficiency across training and inference for recommendation. Specifically, our framework operates in two stages. First, we design an iterative process to distill a domain-aware template base from effective free-form profiles, comprehensively covering available profile attributes. Second, we use reinforcement learning to train a lightweight policy that selects a personalized subset of templates for downstream recommendation tasks. By exploiting the shared structure of template filling, we introduce a tree-attention rollout mechanism to accelerate training, as cloze-based templates share common prefixes across parallel profile generation while requiring shorter inputs. At inference, profiles are efficiently instantiated by populating the selected templates, avoiding costly autoregressive generation and its excessive high-bandwidth memory communication overhead. Extensive experiments on standard benchmarks demonstrate that ClozeRec not only drastically reduces computational cost but also outperforms state-of-the-art recommendation methods.

## Additional Papers

6. Causal Decomposition of Loyalty Expression and Concealment in Language Models | Not Relevant | Experiment | Score: 4.0 | http://arxiv.org/abs/2612.16482v1
7. Beyond the Headers: Execution-Tested Hardware Documentation for Coding Agents | Not Relevant | Experiment | Score: 4.0 | http://arxiv.org/abs/2612.16421v1
8. IRSTD-Agent: From Visual Perception to Interactive Cognition of Infrared Small Targets | Not Relevant | Theory + Experiment | Score: 4.0 | http://arxiv.org/abs/2612.16212v1
9. Point or Abstain: A Benchmark and Training-Free Method for Part Grounding with LVLMs | Not Relevant | Experiment | Score: 4.0 | http://arxiv.org/abs/2612.16058v1
10. CanonSparse: Replaying Sparse Computation Patterns for Efficient Long-Context Reinforcement Learning | Not Relevant | Experiment | Score: 4.0 | http://arxiv.org/abs/2612.16055v1
