# Daily Muon Paper Digest

No strong matches today. Showing the best available 10 candidates.

## Top Highlights

1. StreamFork: Ultra-Fast Parallel Streaming Video Reasoning
Authors: You Qin, Bobo Li, Roger Zimmermann, Hao Fei
Link: http://arxiv.org/abs/2612.41453v1
Category: Not Relevant
Paper type: Theory + Experiment
Relevance score: 2.0
Abstract: Streaming video assistants decide at every update whether to stay silent, record or reply, but replies are rare, so their cost is dominated by waiting. Common proactive designs call the answer generator for each waiting decision, and separate monitors for concurrent requests re-encode the same frames. We present StreamFork, a dual-system framework for parallel streaming video reasoning. A lightweight monitor scores each decision without decoding and calls a frozen responder only when needed. Each update is encoded once into a bounded cache shared by all requests, and AV-Fork Attention gives each request a private branch that matches a separate pass in exact arithmetic. A cumulative-sum rule and episode tuning time the first alert. With a visual 4B monitor, StreamFork improved all four proactive benchmarks with 41.4% to 99.4% fewer calls to OneStreamer-4B and raised OmniMMI-PA first-alert accuracy from 50.5% to 64.0%. It cut service time per update by 3.53$\times$ on ProactiveVideoQA, and shared encoding made monitoring 8.36$\times$ faster with 16 concurrent requests.

2. Strongly Language-Centric Causal World Models
Authors: Shengqu Cai, Jiuhai Chen, Zhiyang Xu, Hansheng Chen, Boyang Deng, Ceyuan Yang
Link: http://arxiv.org/abs/2612.41447v1
Category: Not Relevant
Paper type: Unclear
Relevance score: 2.0
Abstract: World models predict how a scene progresses given actions, instructions, or goals. Much of this progression can be effectively modeled in text, yet today's video world models mostly use language as a shallow prompt or a plan written once per clip. We define language centricity along two dimensions: language granularity, measured by text tokens per frame and text update frequency, and language integration, how closely the language model and video generator work together. Arguing that language is a more effective way than pixels for a world model to handle cause and effect, we push language centricity along both dimensions: every few frames, a language model generates the next dense state, a fine-grained description that tries to capture as much as possible, and a flow-matching video generator acts only as a renderer for whatever the text leaves out. The two share attention over the interleaved history and are trained jointly, narrowing the information gap between text and video. We evaluate on the two central challenges of world models, rollout stability (drifting) and memory, and find that this strongly language-centric design greatly improves both.

3. Rethinking Multimodal Assessment of Anxiety: A Pilot Study on Binaural Beats Embedded in Classical Music
Authors: Sarah S. Jo, Yuxuan Liu, Youngjun Cho
Link: http://arxiv.org/abs/2612.41333v1
Category: Not Relevant
Paper type: Experiment
Relevance score: 2.0
Abstract: Low-cost, non-invasive auditory interventions such as music listening and binaural beat stimulation have been widely explored for their potential to alleviate state anxiety, and a growing number of studies combine the two. Given that the benefit of adding beats to music is likely to be subtle, an important question is how to interpret the findings when subjective, behavioural and physiological measures of the same intervention show different results. Here, we report an exploratory pilot study ($n=24$, between-subject) on 10 Hz binaural beats embedded in classical music, compared with the same music alone and with no intervention, and examine how far the different measures agreed. Music with beats showed the largest reductions in self-reported anxiety (Profile of Mood States) and eye-blink rate, followed by music alone. However, only blink rate offered emerging evidence that beats add to music ($p=0.021$), whereas self-report did not ($p=0.317$), and reaction time and lip stretcher (AU20) intensity did not differ significantly between the groups. Three existing studies with a comparable design show a similar pattern, as the measure that best distinguished music with beats from music alone was different in each of them. We discuss what may have limited each measure in the pilot, possibly a floor effect in self-report, visual attention during the facial recordings, practice effects in reaction time, and very few lip stretcher movements. We then recommend that future studies report the agreement between measures, test the sensitivity of each measure beforehand, and have sufficient statistical power to compare music with and without beats. The raw data of the pilot are no longer available, and the findings should therefore be interpreted as exploratory. We aim to inform future research on scalable mental wellbeing interventions and more robust evaluation frameworks.

4. A Progressively Compensated Linear Indexer for Sparse Attention
Authors: Gramsci Li, Heng Xu, Lele Yang, Zhu Meng, Fei Su, Zhicheng Zhao
Link: http://arxiv.org/abs/2612.41318v1
Category: Not Relevant
Paper type: Experiment
Relevance score: 2.0
Abstract: A few index heads can identify which keys deserve full scoring even when those heads cannot reliably select the final attention set. We exploit this difference in the Progressively Compensated Linear Indexer (PCLI). A linear scan uses activation rates from completed query blocks. The variant PCLI$^\dagger$ restores nonlinear responses on successively smaller pools, prioritizing heads whose residuals varied most across keys in the preceding block. On 24 held-out LongBench v2 contexts with GLM-5.3, PCLI$^\dagger$ lowers mean relative attention output error from 0.162% to 0.035% at the same estimated scoring budget as direct reranking. Freezing the first head order gives 0.036% error. These results suggest that a small subset of heads can guide pruning even when final selection still requires all heads.

5. HyLin: Modality-Aware Hybrid Attention for Efficient Long-Context Vision-Language Models
Authors: Xuerui Qiu, FangZhi Zhong, Shaowei Gu, Jianing Liu, JiaKui Hu, Jiabo Tong
Link: http://arxiv.org/abs/2612.41283v1
Category: Not Relevant
Paper type: Theory + Experiment
Relevance score: 2.0
Abstract: While large vision-language models scale to ultra-long sequences, the quadratic complexity of softmax attention becomes a severe bottleneck for both multimodal understanding and video generation. Existing inter-layer hybrids retain expensive full-attention layers, uniform intra-layer hybrids ignore modality-specific structure, and sparse video methods often preserve the full KV cache. We argue that efficient attention must combine global context compression with exact token-level retrieval. Our analysis reveals substantial heterogeneity across modalities, heads, and depth: visual rows are often diffuse and compressible, whereas text rows motivate exact token-level retrieval, and heterogeneous cross-modal mass makes universal replacement unsafe. We therefore propose HyLin, a Hybrid Linear architecture centered on a modality-routed hybrid attention module, HLWA. In replaceable VLM layers, HLWA routes visual queries through a constant-state global Linear Attention stream and applies causal softmax attention over the full text prefix, and then restores multimodal row order. Theory-guided calibration and downstream sensitivity identify high-risk layers, with 25% retained as full attention. A four-stage curriculum performs operator alignment, layer selection, vision-language distillation, and supervised fine-tuning. For video DiTs, we instantiate the principle of combining global compression with exact retrieval with a distinct bidirectional operator. HyLin-7B closely tracks its full-attention teacher on numerous benchmarks while delivering $2.1\times$ prefill and $3.6\times$ decode speedup together with $3.4\times$ memory reduction at 64K tokens; the video-DiT variant accelerates HunyuanVideo-13B by $1.94\times$ with competitive VBench quality.
