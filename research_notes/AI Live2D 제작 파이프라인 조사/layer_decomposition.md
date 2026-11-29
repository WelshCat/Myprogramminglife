# Single-image anime character layer decomposition and inpainting for Live2D-ready PSDs (state as of late Nov 2026)

Research notes. Method: GitHub raw READMEs and source files were fetched directly. arxiv.org, huggingface.co, docs.live2d.com, bunraku-live2d.github.io, lilting.ch and wpnews.pro could **not** be fetched from this session (DNS blocked), and GitHub API metadata (stars, last push) was also blocked. Facts about those sources come from search-engine summaries and are marked "(search summary)". Treat them as lower confidence than the README and source quotes.

## 1. See-through (shitagaki-lab/see-through, SIGGRAPH 2026, arXiv 2602.03749)

### Takeaway
See-through is the most mature open-source option. It is Apache-2.0, SIGGRAPH 2026, takes one image and outputs a PSD of up to 23 semantic, fully inpainted, depth-ordered layers, needs about 8-16 GB VRAM, and has an active community ecosystem. Its granularity is semantic-part level, about 20-30 layers after left/right and depth splits. The authors themselves say this is not Image-to-Live2D: they cite finer artistic splitting, rigging and artistic intent as missing.

### Cited Findings
- **Authors and venue:** Jian Lin, Chengze Li (corresponding author), Haoyun Qin, Kwun Wang Chan, Yanghua Jin, Hanyuan Liu, Stephen Chun Wang Choy and Xueting Liu. Affiliations are Saint Francis University (HK), UPenn, Spellbrush and Shitagaki Lab. The paper is published in *ACM SIGGRAPH 2026 Conference Papers*, DOI 10.1145/3799902.3811209. Earlier README versions said "conditionally accepted". — [README](https://github.com/shitagaki-lab/see-through)
- **What it does:** "decomposes a single image into fully inpainted, semantically distinct layers with inferred drawing orders — up to **23 layers** including hair, face, eyes, clothing, accessories". — [README](https://github.com/shitagaki-lab/see-through)
- **Architecture, from the README model table:**
  - "LayerDiff 3D", a diffusion-based transparent layer generator built on SDXL. HF repo: `layerdifforg/seethroughv0.0.2_layerdiff3d`.
  - A fine-tuned Marigold pseudo-depth model for anime (`24yearsold/seethroughv0.0.1_marigold`), which supplies the drawing order.
  - A SAM-based body-parsing model (`24yearsold/l2d_sam_iter2`, 19 parts).
  - The README credits LayerDiffuse, Marigold, SAM, Grounding DINO, LaMa and AnimeInstanceSegmentation.

  — [README](https://github.com/shitagaki-lab/see-through)
- **Training data:** The arXiv abstract describes "a scalable engine that bootstraps high-quality supervision from commercial Live2D models" (search summary). The data-preparation repo is [CubismPartExtr](https://github.com/shitagaki-lab/CubismPartExtr). Training was done on 8x NVIDIA H200. — [README](https://github.com/shitagaki-lab/see-through); [search summary of arXiv abstract](https://arxiv.org/abs/2602.03749)
- **Exact V3 tag list (23 classes)**, quoted from `common/live2d/scrap_model.py` `VALID_BODY_PARTS_V3`: 'front hair', 'back hair', 'headwear', 'face', 'irides', 'eyebrow', 'eyewhite', 'eyelash', 'eyewear', 'ears', 'earwear', 'nose', 'mouth', 'neck', 'neckwear', 'topwear', 'handwear', 'bottomwear', 'legwear', 'footwear', 'tail', 'wings', 'objects'.
  - V1 and V2 had about 19-20 classes, with a single 'hair' and a single 'eyes' and no iris/white/lash split.
  - Note that 'mouth' is a single class (no interior/teeth/tongue split), and there is no eye-highlight class and no upper/lower lash split.

  — [scrap_model.py](https://raw.githubusercontent.com/shitagaki-lab/see-through/HEAD/common/live2d/scrap_model.py)
- **Post-processing:** `heuristic_partseg.py` supports depth-based splitting (`seg_wdepth`) and left-right splitting (`seg_wlr`) of chosen tags, for example handwear. — [README](https://github.com/shitagaki-lab/see-through)
- **Head and body passes:** "the separation for head and body are in two continuous stages", which takes longer than the model described in the paper. — [README](https://github.com/shitagaki-lab/see-through)
- **Hardware:**
  - Default bf16 needs about 12-16 GB VRAM at 1280 px.
  - `--group_offload` brings that to about 10 GB at about 1.5x the time.
  - The NF4 quantized pipeline needs about 8 GB, with PSNR about 30 dB and SSIM about 0.96 against bf16.
  - The block-swap pipeline needs about 8 GB at bf16.
  - CUDA 12.8 with torch 2.8 is the pinned setup; ROCm and aarch64 notes are included.

  — [README](https://github.com/shitagaki-lab/see-through)
- **Online demos:** A HF ZeroGPU Space allows about 1-2 PSDs per day, about 2-3 min each at 1280 px. A ModelScope demo is free and supports "slightly higher resolution". — [README](https://github.com/shitagaki-lab/see-through)
- **License:** The code is Apache License 2.0 (LICENSE file fetched). I could not verify the license on the HF model weights. — [LICENSE](https://raw.githubusercontent.com/shitagaki-lab/see-through/HEAD/LICENSE)
- **Activity:**
  - 2026-04-02: memory optimizations.
  - 2026-04-14: training scripts, configs and data pipeline released for all models (V3, 23 tags).
  - The README now also lists five community integrations.

  — [README changelog](https://github.com/shitagaki-lab/see-through)
- **Limitations stated by the authors**, from the section "Is this Image-to-Live2D? We don't think so — at least, not yet":
  1. "Finer artistic decomposition. Live2D models demand layers designed with specific deformation behaviors in mind… a Live2D artist would make different artistic choices about how to split layers".
  2. Rigging (deformation mesh, physics, motion curves) is "not covered".
  3. Artistic intent: layer structure, inpainting style and rigging are designed together in professional work.

  They position the output as "a useful starting point… eliminating… manual segmentation and occluded region inpainting". — [README](https://github.com/shitagaki-lab/see-through)
- **Scam warning:** The authors say they run no paid service, and any site charging for this functionality is not theirs. — [README](https://github.com/shitagaki-lab/see-through)
- **Community ecosystem (listed in README):**
  - [ComfyUI-See-through](https://github.com/jtydhr88/ComfyUI-See-through): "up to 24" layers, L/R split of eyes, ears and handwear, front/back hair via depth KMeans, browser PSD export via ag-psd, depth PSD, and integration with ComfyUI's layer editor.
  - PachiPakuGen: generates blink and lip-sync materials from See-through PSDs.
  - StretchyStudio: in-browser auto-rig of See-through PSDs.
  - Anime2.5DRig: in-browser 2.5D VTuber avatar that follows See-through layer naming.
  - PNGAL: Windows one-click local tool that generates eye/mouth variants, runs See-through and exports PSD/WebM/sprites.

  — [README](https://github.com/shitagaki-lab/see-through); [ComfyUI-See-through README](https://github.com/jtydhr88/ComfyUI-See-through)
- **Fork coa2duo/see-through-highres:**
  - Its README is nearly identical to an older upstream README: it still says "Conditionally accepted", cites arXiv, and lacks the PNGAL entry and the DOI.
  - The GitHub page shows 4 stars, 0 forks, 40 commits and 1 open PR.
  - Its LICENSE is Apache-2.0.
  - No documentation of what the "highres" changes are was found.
  - Other plain forks exist (lk2168, ahao0150, YellowDragonLive, lishaojiang, etc.) with no documented changes.

  — [fork README](https://raw.githubusercontent.com/coa2duo/see-through-highres/HEAD/README.md); [fork page](https://github.com/coa2duo/see-through-highres)
- **Independent user reports (search summaries, not fetched in full):**
  - Hair, arms and clothing separated cleanly.
  - Ears came out as one combined 'ears' layer, not split left/right.
  - Finishing work is still needed: organizing layers, fine-tuning masks, and drawing in missing parts around the face and eyes.

  — [note.com review (sepiablue)](https://note.com/sepiablue/n/n14b0fa3eaeef?hl=en); [note.com (ulyssesx00)](https://note.com/ulyssesx00/n/nf427144b3d78?hl=en)
- **Comparison with Qwen-Image-Layered (search summary):** A hands-on review says Qwen-Image-Layered "regenerates the entire image from scratch, while See-through segments the existing image and only inpaints the hidden parts". It also says Qwen needs a large model, about 40 GB in BF16. — [lilting.ch hands-on (search summary)](https://lilting.ch/en/articles/see-through-anime-layer-decomposition)

### Inferences
- In practice the PSD has about 23-30 layers after the L/R and depth splits. That is roughly an order of magnitude fewer than a showcase-grade Live2D PSD (hundreds of layers).
- The eye split (iris, white, lash, brow) is useful, but these are still missing:
  - highlights, pupils, upper vs lower lash, and eyelid lines
  - mouth interior, teeth and tongue
  - individual hair strands, and separate line art and shadow layers
- Its key value is plausible occlusion inpainting (behind the hair, under the bangs, the neck under the chin). That is the most laborious manual step.
- "Showcase-grade" detail would need further splitting or redrawing on top.

### Gaps
- I could not read the paper's quantitative results or limitations section, because arXiv was blocked. Any successor version (V4 or later) after the April 2026 changelog is unverified.
- The license of the HF weights is unverified. The base LayerDiffuse/SDXL licensing applies: SDXL is under CreativeML OpenRAIL++-M. That is from my own knowledge and was not checked.
- The concrete changes in the coa2duo highres fork are undocumented.

## 2. Other tools (research and open source)

### Takeaway
- **Bunraku** (Jul 2026) is the only system besides the template-based Textoon/CartoonAlive that targets the full Live2D runtime data (layers, meshes and keypose deformations). Its code repo is a placeholder.
- **Qwen-Image-Layered** is a general-purpose (not anime-specific) Apache-2.0 RGBA decomposer with a variable layer count and recursive splitting.
- **Textoon and CartoonAlive** fill a fixed Live2D template, so they do not decompose arbitrary art.
- The other repos and services are minor, unverified or marketing-only.

### Cited Findings
**Bunraku (arXiv 2607.27348, Jul 2026)**
- **Authors and code:** Junhao Chen, Jingjia Mao, Dayong Li, Chenghai Li, Saining Zhang, Zhihao Li, Hao Zhao, Yufei Wang and Ruqi Huang. The GitHub repo `SparcAI-Inc/Bunraku` currently holds only a readme with the citation and project page link: no code, no weights and no LICENSE file (LICENSE returned 404). — [readme](https://raw.githubusercontent.com/SparcAI-Inc/Bunraku/main/readme.md)
- **Stage 1:** layered diffusion under a "Live2D-aware organ-level taxonomy", producing an ordered RGBA stack with hidden-region completion (search summary of abstract). — [arXiv abs](https://arxiv.org/abs/2607.27348)
- **Stage 2:** builds a content-conforming triangle mesh per layer from alpha alone, then a joint Transformer predicts keypose displacements for all layers. Joint prediction is the "largest gain"; scaling the network 112x yields none. — [arXiv abs (search summary)](https://arxiv.org/abs/2607.27348)
- **Results:** On 50 held-out characters, per-vertex direction cosine is 0.768 (median 0.828). The release includes Live2D-Bench and an 8,884-model Live2D corpus. Because meshes derive from alpha, clothing can be retextured from text while the animation is reused. — [arXiv (search summary)](https://arxiv.org/abs/2607.27348); [Pith review](https://pith.science/paper/2607.27348)
- **Stated caveats:**
  - Pixel fidelity on GT layers is "floor-dominated".
  - Token-discretised displacement "buys nothing", and accuracies are inflated by teacher forcing.
  - A mesh predictor can look accurate on oracle layers and then fail when the layer alpha changes.
  - The Pith review mentions "retracted measurements".

  — [arXiv (search summary)](https://arxiv.org/html/2607.27348v1); [Pith](https://pith.science/paper/2607.27348)

**Qwen-Image-Layered (QwenLM, Dec 2025)**
- **Release:** paper 2025-12-18 ([arXiv 2512.15603](https://arxiv.org/abs/2512.15603)), weights 2025-12-19, HF and ModelScope demos 2025-12-22. It decomposes an image into multiple RGBA layers, and the layer count is a parameter (`"layers": 4`; the model card examples use 3 or 8). Any layer can be decomposed again (recursive splitting). — [README](https://github.com/QwenLM/Qwen-Image-Layered)
- **Resolution and usage notes:**
  - Resolution buckets are 640 and 1024, and "640 is recommended" for this version.
  - The text prompt describes the whole image, including occluded content. It "is not designed to control the semantic content of individual layers explicitly".
  - Text-to-RGBA generation is limited.

  — [README](https://github.com/QwenLM/Qwen-Image-Layered)
- **Tooling:** A Gradio app exports PPTX, ZIP and PSD. There is an RGBA layer editing tool built on Qwen-Image-Edit, plus vLLM-Omni support. The license is Apache 2.0. — [README](https://github.com/QwenLM/Qwen-Image-Layered); [search summary of HF card](https://huggingface.co/Qwen/Qwen-Image-Layered)
- **Hardware:** about 40 GB BF16 model (third-party, search summary). — [lilting.ch (search summary)](https://lilting.ch/en/articles/see-through-anime-layer-decomposition)

**LayerDiffuse (lllyasviel)**
- An entry page for "Transparent Image Layer Diffusion using Latent Transparency". The implementations live in sd-forge-layerdiffuse and LayerDiffuse_DiffusersCLI. It generates transparent foreground/background layers; it is not a part decomposer.
- See-through's "LayerDiff 3D" builds on it.

— [README](https://github.com/lllyasviel/LayerDiffuse); [See-through acknowledgements](https://github.com/shitagaki-lab/see-through)

**Textoon (arXiv 2501.10020, Jan 2025)**
- Text-to-Live2D. Pipeline: text parsing with a fine-tuned Qwen2.5-1.5B, SDXL ComfyUI generation with ControlNet union, re-editing, and component completion. The output is a Live2D model (`model3.json`) driven by MediaPipe/ARKit.
- It requires the "haimeng" data under an EULA, which suggests a fixed template model. The license badge says Apache-2.0, but there is no LICENSE file (404). It is reported to take about 1 minute per character.

— [README](https://github.com/human3daigc/Textoon); [HF papers (search summary)](https://huggingface.co/papers/2501.10020)

**CartoonAlive (arXiv 2507.17327, Jul 2025)**
- Generates Live2D from a single portrait using blendshape-style shape bases. Weights are inferred from facial keypoints, in about 30 s.
- Same group as Textoon. The repo README holds only links and a video, with no code seen.

— [README](https://github.com/human3daigc/CartoonAlive); [arXiv (search summary)](https://arxiv.org/abs/2507.17327)

**Smaller or unverified projects**
- **"Workflow-Aware Structured Layer Decomposition for Illustration Production" (arXiv 2603.14925):** decomposes anime illustrations into line art, flat color, light and shadow layers. This is orthogonal to part splitting and could complement it. — [arXiv (search summary)](https://arxiv.org/pdf/2603.14925)
- **tsunehimatoi/anime-part-split (HF):** an open model claiming to split one anime illustration into Live2D-style layers, with each part repainted whole, including occluded regions. Not inspected. — [HF (search summary)](https://huggingface.co/tsunehimatoi/anime-part-split)
- **livadies-collab/Anime-Segmentation:** a Russian-language notebook using rembg/U-2-Net, SD inpainting and SAM to cut out large parts (wings, cloaks, hair). It runs on a T4 16 GB and is a hobby-level tool. — [README](https://github.com/livadies-collab/Anime-Segmentation)
- **giantiensinh/imagelive2d and lucinwen/AI-live2d:** the raw README returned 404 on main, master and HEAD, and the GitHub page returned 403 to this session. Their existence and contents are **unverified**.

**Commercial and web services (vendor claims, unverified)**
- **LlamaGen AI Layer Splitter:** Quick Mode is free and outputs a PNG layer sheet. Paid PRO mode uses an "upgraded model" and exports individual PNGs, ZIP or PSD. It is marketed for Live2D planning. — [LlamaGen](https://llamagen.ai/en-in/features/ai-layer-splitter)
- **Other services:**
  - anysplit: browser-based part separation, occlusion fill and PSD export, with a free tier.
  - live2dlayer.com: claims "23+ Live2D-ready PSD layers", which looks See-through-like. Recall the See-through authors' warning about paid sites.
  - image-layered.app and imagetolayers.org: credit-based.
  - OCMaker Layer Splitter.

  — [anysplit](https://anysplit.net/); [live2dlayer](https://live2dlayer.com/); [image-layered.app](https://image-layered.app/en/vtuber-model-prep); [imagetolayers](https://imagetolayers.org/solutions/live2d-character-separator); [OCMaker](https://www.ocmaker.ai/ai-anime-generator/layer-splitter); [layergrab comparison](https://layergrab.com/blog/best-ai-image-layer-splitters-2026)

### Inferences
- For arbitrary art in late 2026, See-through is the practical choice. Qwen-Image-Layered regenerates pixels and is not anime-part-aware, so it is weaker for faithful Live2D parts. It is useful as a generic recursive splitter for props and accessories.
- Bunraku is the most ambitious direction (decomposition plus mesh plus motion) but is not usable yet, since no code is released.
- Commercial "Live2D layer" sites likely wrap See-through or similar models. This is unverified.

### Gaps
- No layer counts or taxonomy for Bunraku: its class list could not be read.
- No head-to-head quality metrics between See-through, Bunraku and Qwen-Image-Layered were retrieved.
- No reliable info on Live2D Inc.'s own AI features. Whether Cubism 5.x added auto part-splitting was not found.

## 3. Granularity vs professional Live2D PSD specs and refinement with generative models

### Takeaway
- Official Live2D rules focus on structure: one part per layer, Normal or Multiply blend only, masks applied, sRGB, unique names.
- Professional practice splits eyes into 6-8+ pieces per eye, mouth into upper lip, interior and lower lip, and hair into many strand groups, with occluded areas painted.
- Current tools reach about 23 semantic classes. Finer splitting must come from manual work or from chaining region-specific inpainting and decomposition (SAM masks, Qwen-Image-Layered recursive splits, Qwen-Image-Edit on RGBA layers, SDXL/LaMa inpaint). This chaining is technically feasible, but no tool was found that automates it to showcase grade.

### Cited Findings
- **Official Live2D manual, "Notes on PSD Creation" (Cubism 4.2), search summary:**
  - One part per layer, with line art, fill, effects and clipping merged into that layer unless they must move independently.
  - Only Normal or Multiply blend modes; others cause color shifts.
  - Apply layer masks before import, and use sRGB.
  - Opacity carries over, but fill is output at 100%.
  - No duplicate layer names.
  - The page points to an "About Material Separation" section on eyelashes, eyeballs and outlines.

  — [docs.live2d.com Notes on PSD Creation](https://docs.live2d.com/4.2/en/cubism-editor-manual/precautions-for-psd-data/)
- **Eye minimum (community guide):** upper eyelid, lower eyelid, iris, pupil, eye white and highlight, per eye, in separate groups. Names such as `L_Eye_Upper_Eyelid`. — [Animarts](https://animarts.studio/blog/prepare-psd-file-live2d-rigging)
- **Japanese creator guides:**
  - Eye stack: eyebrows, eyelashes, double-eyelid line, upper eyelid, eye white, pupil, lower eyelid, lower eyelashes.
  - Clip the iris to the sclera, and draw the iris area hidden under the lids.
  - Eyeshadow and double-eyelid lines are easy to miss.
  - Mouth: upper lip, mouth interior and lower lip as separate layers.

  — [note.com (1_tuka)](https://note.com/1_tuka/n/nf9699cf9ffeb?hl=en); [note.com (ao_c_)](https://note.com/ao_c_/n/nb33eb5887143?hl=en)
- **Small eye parts:** A Live2D forum thread (Cubism 5.3) reports that tiny eye parts (sclera, iris and highlight only tens of pixels across) on full-canvas layers are hard to auto-mesh. This argues for high source resolution. — [Live2D forum](https://community.live2d.com/discussion/2391/advice-needed-auto-mesh-for-tiny-eye-artmeshes-on-full-canvas-psd-layers-cubism-5-3)
- **See-through vs these specs:**
  - Its classes cover eyebrow, eyelash (single class), eyewhite and irides. It lacks highlight, pupil, eyelid line, the upper/lower lash split and mouth interior.
  - Its default resolution is 1280 px; showcase PSDs are typically larger, which is my own estimate and was not sourced.

  — [scrap_model.py](https://raw.githubusercontent.com/shitagaki-lab/see-through/HEAD/common/live2d/scrap_model.py); [README](https://github.com/shitagaki-lab/see-through)
- **Building blocks for refinement:**
  - Qwen-Image-Layered supports recursive decomposition of any layer and ships an RGBA layer editor based on Qwen-Image-Edit. — [README](https://github.com/QwenLM/Qwen-Image-Layered)
  - See-through ships depth and left-right heuristic splitting, and has optional SAM2 "language-guided segmentation" and anime instance-segmentation tiers. — [README](https://github.com/shitagaki-lab/see-through)
  - PachiPakuGen and PNGAL already generate extra eye and mouth variant materials on top of See-through output. — [README](https://github.com/shitagaki-lab/see-through)

### Inferences
- A plausible refinement pipeline:
  1. Run See-through at the highest resolution affordable (ModelScope demo or local).
  2. Upscale the face and eye crops.
  3. Use SAM2 or manual masks to split iris, pupil and highlight, and lid lines out of 'eyelash'.
  4. Inpaint the occluded iris and mouth interior with SDXL anime inpainting or Qwen-Image-Edit.
  5. Recursively split hair with Qwen-Image-Layered or depth clustering.
  6. Optionally separate line and shadow layers via 2603.14925-style methods.
- This is my own synthesis, not a tested pipeline. The total still falls short of "hundreds of layers" without artist work, and it risks inconsistent style across inpainted pieces, the authors' "artistic intent" point.

### Gaps
- The full official "About Material Separation" page and any recommended layer counts or resolutions from Live2D Inc. could not be fetched (docs.live2d.com blocked).
- No documented end-to-end attempt that reaches showcase-grade (hundreds of layers) automatically was found.
