# Daily Muon Paper Digest

## Top Highlights

1. A Mixed-Integer Optimization Approach for Finite 2D Tiling Problems
Authors: Yossi Daniel, Hillel Kugler
Link: http://arxiv.org/abs/2612.06175v1
Category: Muon-Adjacent Experiments
Paper type: Experiment
Relevance score: 5.5
Abstract: Two-dimensional (2D) polygonal tiling presents challenging optimization tasks due to the combinatorial explosion of valid arrangements. We introduce a mixed-integer second-order cone programming (MI-SOCP) framework that maps the continuous search space to a discrete lattice grid, producing initial approximate solutions with grid-restricted translations. A final Fine-Tuning Optimization (FTO) stage then refines these discrete translations into continuous coordinates. To ensure computational tractability over large variable spaces, an efficient geometric preprocessing pipeline prunes symmetric and redundant topological states prior to optimization. Experiments on benchmark Tangram puzzles demonstrate that this approach efficiently yields high-quality approximate solutions, which are subsequently refined into continuous-coordinate configurations that satisfy a strict numerical geometric criterion. Our method can be generalized to 3D and other 2D tiling problems, with potential applications to DNA computing, to packing structures for advanced manufacturing and to spatial optimization.

2. Cluster-Robust Information Fusion for RGB-D Gaussian Splatting SLAM in Degenerate Scenes
Authors: Gaia Borghi, João Carlos Virgolino Soares, Claudio Semini
Link: http://arxiv.org/abs/2612.06255v1
Category: Not Relevant
Paper type: Theory + Experiment
Relevance score: 8.0
Abstract: Despite its ability to generate photorealistic scene reconstructions, 3D Gaussian Splatting (3DGS) SLAM still faces challenges in reliable camera tracking in scenes with limited texture or poor geometric structure. Recent approaches address degeneracies through Hessian analysis and additional constraints. However, the Hessian reflects how strongly measurements constrain the solution, not necessarily how reliable those constraints are, and may become overconfident when residuals share common errors. We propose CR-GS SLAM, a joint tracker that estimates the camera pose through a Gauss-Newton optimization over robust G-ICP residuals, a map-to-frame photometric term, and a constant-velocity motion prior. Instead of trusting each term's Hessian, we correct its information using a cluster-robust sandwich estimator over image tiles, reducing confidence along directions affected by correlated residuals. Errors shared by the whole frame, which may escape tile statistics, are addressed through innovation tests between the registration estimates and the motion prior. As a result, each source of information contributes constraints according to its estimated directional reliability. Experiments on TUM RGB-D and OpenLORIS datasets show lower ATE RMSE in structureless and self-similar environments compared with several state-of-the-art methods. On OpenLORIS corridors, our method achieves the lowest error among the evaluated methods, with up to 69% reduction compared with GS-ICP SLAM, and 21% compared with Spectral GS-SLAM. The corrected information also reduces the average normalized estimation error squared (ANEES) by approximately a factor of 2.3, while running at 27 FPS on a laptop GPU.

3. One Memory, Three Interfaces: Aligned Latent Codes for Shared World Memory and the Capacity-Interference Limit
Authors: Haoxuan Jia, Yang Liu, Yingguang Yang, Feiyu Han, Shang Luo, Kefu Xu
Link: http://arxiv.org/abs/2612.05638v1
Category: Not Relevant
Paper type: Theory + Experiment
Relevance score: 6.5
Abstract: World models now keep persistent, geometry-consistent latent memory, but each consumer rebuilds its own copy: a latent cache for video generation, a rendered snapshot for language queries, a token bank for action policies. The same opened drawer is stored three times, and the copies can disagree. Recent "unified" models share a backbone, attention or an action vocabulary, not the memory itself. We propose BindGram, an alignment representation that makes one latent memory readable and writable by a generative, a language-query and an action interface while every backbone stays frozen. The test is cross-interface transfer: memory written through one interface must be read correctly through another. Two results delimit when this is possible. A capacity-interference lower bound shows that below a critical code budget no encoder can drive all three interface distortions to zero; interference is moved, never removed. A transfer bound shows that cross-interface error is at most the adapter's Lipschitz constant times the write-alignment residual, and is tight. In a controlled synthetic domain, constraining the write side raises cross-interface consistency from chance to 0.94, while an unconstrained shared store reaches only 0.43. We also evaluate on embodied generation, question answering and manipulation benchmarks.

4. ControlEarth: Controllable Ultra-High-Resolution Image Generation for Earth Observation
Authors: Ziqi Ye, Zepeng Xin, Zhen Zou, Danfeng Li, Ziyang Gong, Hongruixuan Chen
Link: http://arxiv.org/abs/2612.06315v1
Category: Not Relevant
Paper type: Experiment
Relevance score: 5.5
Abstract: Training models to interpret Earth observation (EO) imagery requires diverse images paired with reliable annotations, motivating controllable synthesis as a scalable source of supervision. Useful synthetic EO scenes require radiometric realism, accurate semantic layouts, and long-range spatial context, yet pixel-aligned control at $4096\times4096$ poses substantial spatial-conditioning and attention-memory bottlenecks. We introduce ControlEarth, a framework for direct 4K EO image generation guided by semantic layouts, injecting regional category prompts and structural conditions into a pretrained multimodal flow-matching Transformer. Its Memory-Efficient Regional Hybrid Attention (MERHA) decouples unmasked global visual context from spatially restricted regional text access, fusing both branches exactly via online log-sum-exp partition statistics without materializing dense joint masks. We also construct ControlEarth-4K, a dataset of 161,012 $4096\times4096$ EO images paired with dense semantic maps. Against 26 competing methods, ControlEarth achieves the best results on 10 of 12 generation metrics. With fixed real training sets, adding four times as many synthetic images improves all six evaluated downstream tasks under both in-domain and few-shot settings, and improves segmentation across four domain transfer directions. These results establish controllable 4K synthesis as an effective data augmentation resource for Earth observation. Our project homepage is available at https://conquer997.github.io/ControlEarth/.

5. ScaleTok: How Should Latent Token Budgets Scale for Diffusion Transformers?
Authors: Yusuf Dalva, Arpit Bansal, Ashwini Pokle, Peyman Milanfar, Mauricio Delbracio
Link: http://arxiv.org/abs/2612.06314v1
Category: Not Relevant
Paper type: Theory
Relevance score: 5.5
Abstract: Training generative vision models natively across multiple resolutions and aspect ratios is costly with standard patch-based tokenizers. The visual token count grows linearly with image area, while the cost of computing self-attention scores in a diffusion transformer (DiT) grows quadratically with token count. We introduce ScaleTok, a continuous visual tokenizer that decouples latent sequence length from the patch grid. Its Continuous Aspect-Aware Positional Embeddings (CAPE) crop a shared coordinate grid to each aspect ratio before interpolation, enabling us to compare fixed, square-root, and linear allocation while training a single tokenizer per configuration jointly across four ImageNet-1K geometries. To distinguish the capacity available inside the tokenizer from the visual budget passed to the generator, we vary the number of padded text positions while holding the class name and visual budget fixed. With a ViT-B/16 backbone, these additional positions improve reconstruction FID under fixed and square-root allocation at larger image sizes but worsen it under linear allocation, suggesting a register-like role when the visual budget is constrained. We show that the visual budget can grow with the square root of image area while retaining both reconstruction fidelity and generation quality. At 512x512 with 256 text-token positions, square-root allocation approaches linear reconstruction fidelity with half as many visual tokens and yields comparable generation FID at roughly half the estimated DiT-XL cost per denoising step.

## Additional Papers

6. Not All Tokens Are Worth Seeing: The Role of Background Tokens in Object-Centric Video Reasoning | Not Relevant | Theory + Experiment | Score: 5.5 | http://arxiv.org/abs/2612.06293v1
7. Not Every Token Deserves Softmax | Not Relevant | Unclear | Score: 5.5 | http://arxiv.org/abs/2612.06276v1
8. GLANCE: Global-Local Alignment of Neural and Contextual Embeddings for Brain-Language Sentence Retrieval | Not Relevant | Unclear | Score: 5.5 | http://arxiv.org/abs/2612.06225v1
9. WAX: Grounding World-Action Representation for Cross-Embodiment Robot Learning | Not Relevant | Experiment | Score: 5.5 | http://arxiv.org/abs/2612.06185v1
10. NetHack+: A Configurable Environment for Long-Horizon Agent Research | Not Relevant | Experiment | Score: 5.5 | http://arxiv.org/abs/2612.06161v1
