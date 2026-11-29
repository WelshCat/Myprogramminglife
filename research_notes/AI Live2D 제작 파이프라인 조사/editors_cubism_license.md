# Open 2D puppet editors/runtimes, Cubism Editor automation, and Live2D licensing (as of 2026-11-29)

Research method note: only raw.githubusercontent.com was fetchable from this session. docs.live2d.com, live2d.com, help.live2d.com, creatorsforum.live2d.com, ayatsuri-2d.org and automaton-media.com all failed DNS (blocked by the session's network allowlist), and the GitHub API was blocked too, so star counts and issue counts are missing. Everything about Live2D's own docs and terms below comes from **search-result snippets**, not from reading the full pages. Treat exact wording as "snippet-level, verify on the page". The GitHub README and CHANGELOG material was read in full.

## (A) Open 2D puppet editors/runtimes: Ayatsuri2D, Inochi2D/Inox2D, nijilive, Catchlight

### Takeaway
Ayatsuri2D is the only open tool found that both **reads and writes moc3 (3.0 to 5.3) and cmo3** and serves **Cubism's External Application Integration API**, so it is the most direct non-Cubism route to a VTube Studio model. It is also very new: first public build 0.5.1 on 2026-10-12, now 0.6.3 (2026-11-22), and its cmo3 export has not been validated against Cubism Editor. Inochi2D, nijilive and Catchlight use their own formats (.inp/.inx, nijilive .inp, .clm). None of them exports moc3, so none produces a VTube Studio model directly. Catchlight and nijigenerate are the most agent-friendly: Catchlight has an agent CLI and skill, and nijigenerate reportedly has an MCP API.

### Cited Findings
**Ayatsuri2D (github.com/Ayatsuri2D/ayatsuri_2d)**
- Describes itself as "a free, open-source editor for rigging and animating 2D puppets… export a model that runs in VTube Studio", on Windows, macOS and Linux, written in Rust. — [README](https://raw.githubusercontent.com/Ayatsuri2D/ayatsuri_2d/main/README.md)
- **Opens:** `.model3.json`/`.moc3` 3.0 to 5.3, `.cmo3` "rig and all", PSD, Krita `.kra` and Clip Studio `.clip`. **Exports:** a full moc3 bundle (model, physics, motions, expressions, textures) that "loads in VTube Studio, OpenVT and anything built on the Cubism SDK", plus a `.cmo3` with the rig and the art as layers. **Native format:** `.aom` (Ayatsuri Open Model), documented as an open superset of moc3. — [README](https://raw.githubusercontent.com/Ayatsuri2D/ayatsuri_2d/main/README.md)
- moc3 export targets 3.0, 3.3, 4.0, 4.2, 5.0 and 5.3, "checked against real Cubism exports". **5.0 is the default "because VTube Studio does not open 5.3 yet."** — [README](https://raw.githubusercontent.com/Ayatsuri2D/ayatsuri_2d/main/README.md)
- **cmo3 fidelity caveat:** "The cmo3 export is written from project files alone, without Cubism Editor to check against: a project it writes reads back here exactly, and the Editor is the judge of the rest." — [README](https://raw.githubusercontent.com/Ayatsuri2D/ayatsuri_2d/main/README.md)
- cmo3 bugs fixed in 0.6.3 (2026-11-22) show how immature this path is:
  - Exported layers were shifted in Cubism's Model Image view.
  - 5.3 blend modes were written with a 5.0 target.
  - cmo3 import read every warp as bilinear, ignoring isQuadTransform.
  - Models with a layer on the canvas edge could not be exported.
  — [CHANGELOG](https://raw.githubusercontent.com/Ayatsuri2D/ayatsuri_2d/main/CHANGELOG.md)
- **Automation, "Ayatsuri API":** Cubism Editor's External Application Integration API on a configurable port (default 22033). Apps must be allowed before they can drive anything, and an API window shows connected apps and traffic. "Tools made for Cubism Editor (like VTube Studio's parameter sync) connect to it unchanged." — [README](https://raw.githubusercontent.com/Ayatsuri2D/ayatsuri_2d/main/README.md)
- docs/integration.md says it also speaks the **VTube Studio plugin protocol** as a websocket server, "plus our own endpoints for things the original cannot express". There is also a C ABI runtime (`ay2d_load / set_parameters / update / drawables`). Unity, Godot and Python wrappers were "not yet" built per the README, but a **Unity package** shipped in 0.6.2 (2026-11-14). — [integration.md](https://raw.githubusercontent.com/Ayatsuri2D/ayatsuri_2d/main/docs/integration.md); [CHANGELOG](https://raw.githubusercontent.com/Ayatsuri2D/ayatsuri_2d/main/CHANGELOG.md)
- **Editing features:**
  - Auto mesh with Standard, Deform and Light presets.
  - Warp and rotation deformers, four-corner forms, motion mirroring.
  - Glue, clipping, deform paths.
  - Physics page "laid out like Cubism's" with a live pendulum preview; reads and writes physics3.json.
  - motion3.json and exp3.json read/write.
  - **Blend shapes** (added 0.6.0, 2026-10-29; in moc3 from 4.2).
  - **Model Template** (Live2D Standard Parameter List, 27 or 40 IDs "face trackers and VTube Studio expect").
  - Offscreen parts and multiply/screen colours.
  - Experimental **bones/IK** (0.6.2).
  — [CHANGELOG](https://raw.githubusercontent.com/Ayatsuri2D/ayatsuri_2d/main/CHANGELOG.md)
- 0.6.2 fixed "Physics made in the editor works in VTube Studio": a new physics rig had been exported with gravity (0,0). — [CHANGELOG](https://raw.githubusercontent.com/Ayatsuri2D/ayatsuri_2d/main/CHANGELOG.md)
- **Maturity:**
  - The README says "Ready for real rigging… moving fast. Save often, keep backups."
  - Timeline: first public build 0.5.1 on 2026-10-12, labelled "a beta". There were 12 releases between 2026-10-12 and 2026-11-22.
  - Benchmark: a 356-mesh, 229-deformer, 114-parameter VTuber model opens in 1.6 s.
  — [README](https://raw.githubusercontent.com/Ayatsuri2D/ayatsuri_2d/main/README.md); [CHANGELOG](https://raw.githubusercontent.com/Ayatsuri2D/ayatsuri_2d/main/CHANGELOG.md)
- **Licences:**
  - Editor: GPL-3.0.
  - Runtime crates (core, format, import): MIT.
  - openmoc3 parser: MIT.
  - C ABI: Apache-2.0.
  — [README](https://raw.githubusercontent.com/Ayatsuri2D/ayatsuri_2d/main/README.md)
- **Provenance claim:** "No Live2D software has been installed, no Live2D binary disassembled, and no contributor has accepted a Live2D licence agreement." Format knowledge comes from Live2D's published specs, the community projects PurismCore and OpenL2D/moc3ingbird, and analysis of model files. — [README](https://raw.githubusercontent.com/Ayatsuri2D/ayatsuri_2d/main/README.md)
- **Internal inconsistencies:**
  - The README still lists "model templates and blend shapes (blend shapes are next, in 0.6.0)" as not built, but the CHANGELOG shows both shipped in 0.6.0.
  - docs/format.md says the moc3 writer "is currently blocked on a small number of sections whose trailing bytes are not zero", which contradicts the README and CHANGELOG claims that moc3 export works and loads in VTS. format.md is probably stale design text.
  — [format.md](https://raw.githubusercontent.com/Ayatsuri2D/ayatsuri_2d/main/docs/format.md)

**Inochi2D / Inox2D**
- Inox2D is a Rust implementation of Inochi2D under BSD-2-Clause. It "aims to support all features currently present in the standard D implementation", and has an OpenGL renderer and WebGL demo. — [Inox2D README](https://raw.githubusercontent.com/Inochi2D/inox2d/main/README.md)
- **Status (late 2026, one Japanese guide):**
  - The stable line is still 0.8. The last official Inochi Creator and Session releases were in September 2024.
  - The SDK main branch was active in Sept/Oct 2026, with a deformation rework and a node graph (the 0.9 rewrite).
  — [issoh.co.jp guide (Oct 2026), via search snippet](https://www.issoh.co.jp/tech/details/10294/)
- The Steam page says Creator "is currently usable for rigging models, adding physics, exporting video, creating animations". Inochi Session is the streaming app (a VTube Studio analogue). The format is not moc3, so VTube Studio cannot load it. — [Steam](https://store.steampowered.com/app/2108550)

**nijilive / nijigenerate**
- nijilive is a "library for realtime 2D puppet animation and the reference implementation of the nijilive Puppet standard". The rigging app is **nijigenerate** and the tracking/streaming app is **nijiexpose**. A C++ port, **nicxlive**, is in development (OpenGL, Vulkan, DirectX, Unity, WebGL). — [nijilive README](https://raw.githubusercontent.com/nijigenerate/nijilive/main/README.md)
- nijigenerate is derived from Inochi2D v0.8. **v1.0.0-beta4 shipped 2026-10-10** and has an **MCP API for AI-agent control**, flagged as not recommended for production. Unverified beyond this one snippet. — [issoh.co.jp via search snippet](https://www.issoh.co.jp/tech/details/10294/)
- A third-party repo, image2live2d, converts separated layers into "nijilive .inp + Live2D .moc3". Not examined. — [GitHub](https://github.com/Wzhang3912/image2live2d)

**Catchlight (hyperlogue/catchlight)**
- **What it is:** "a software stack for 2.5D character animation", with its own `.clm` format.
- **Editor:** `catchlight-editor` is a local binary that serves a browser UI on 127.0.0.1. "An agent drives the open editor with the same binary" (for example `catchlight-editor node tree`). It ships a coding-agent skill: `npx skills add hyperlogue/catchlight --skill edit-catchlight-model`.
- **Other pieces:** a Python client and a Rust runtime crate `catchlight = "0.4"` with wgpu/bevy support. Browser face tracking runs on MediaPipe.
- **Inochi2D link:** it began as an inochi2d-on-WebGPU viewer, and `catchlight-importer` converts inochi2d models.
- **Licences:** MIT/Apache-2.0, and models are CC0.
- **VTube Studio:** no moc3 export is mentioned, so it is not VTube Studio–compatible.
— [Catchlight README](https://raw.githubusercontent.com/hyperlogue/catchlight/main/README.md)

**Adjacent tools seen in search (unverified)**
- **StandRig:** an AI-oriented modeling tool driven over MCP. Its author says Live2D lacks an editing API, so AI must otherwise use slow, token-heavy computer use. StandRig reportedly implements "about 80%" of Live2D's modeling features and has a "Bridge" to Live2D. — [X snippet, @sayaka_aiart](https://x.com/sayaka_aiart/status/2098024440097595744)
- **PSD2Live:** claims a one-click PSD to rig to .cmo3/.moc3 export. — [X snippet](https://x.com/ai_hakase_/status/2097958758320165127); [psd2live repo](https://raw.githubusercontent.com/tsunehimatoi/psd2live/master/README_en.md)
- **Stretchy Studio:** added Live2D export on top of See-Through. — [X snippet](https://x.com/SlipperyGem/status/2045304562006057333)

### Inferences
- For an agent-driven VTS pipeline, Ayatsuri2D is the only open editor that can be the final authoring and export step without Cubism. Its moc3 output is claimed to load in VTS (default target 5.0), but cmo3 round-tripping into Cubism is still being bug-fixed weekly. A safe plan validates every export in VTS and, if Cubism is in the loop, opens the cmo3 in Cubism Editor.
- Because it speaks the Cubism integration API, an agent client written for Cubism (parameter set/get) should work against Ayatsuri2D as well. Whether the API exposes *editing* (mesh, deformer creation) beyond Cubism's parameter-level calls is unclear; the "own endpoints" mention suggests some extension.
- Inochi2D-family tools (Catchlight and nijigenerate) are more scriptable but are a dead end for VTS unless a converter to moc3 exists. image2live2d claims one; not verified.
- GPL-3.0 on the editor matters only if you redistribute a modified editor. Models made with it are not GPL-encumbered (the README does not say otherwise), and the runtime is MIT/Apache.

### Gaps
- GitHub stars, issue counts and contributor counts: the GitHub API was blocked.
- Exact list of Ayatsuri API endpoints (ayatsuri-2d.org/docs was unreachable).
- Independent reports of Ayatsuri2D-exported models running in VTS, and of its cmo3 opening in Cubism 5.x: none found.
- nijigenerate's MCP API rests on a single secondary source. Inox2D's 2026 activity is unverified.

## (B) Cubism Editor 5.x automation features and versions; 5.4 alpha

### Takeaway
Cubism's AI and automation features are assistive, not end-to-end:

| Version | Feature |
|---|---|
| Older | Auto mesh generator |
| 5.0 (2023) | Face deformer and face XY motion auto-generation (front-facing only, parent-deformer caveat); Motion Sync lip-sync |
| 5.1 (July 2024) | AI sway auto-generation (warp deformers only); Apply 3D Expression (depth-estimation 3D rotation); auto full-body deformer generation; External Application Integration API (parameter get/set over WebSocket) |
| 5.3 (Jan 2026) | Blend modes and offscreen parts |
| 5.4 alpha (Jul–Oct 2026) | Parameter controllers in SDK; enhanced PSD import with in-editor layer merging; reportedly an extended integration API that can add and edit parts, deformers and parameters |

5.4 had not been officially released by late November 2026 as far as found.

### Cited Findings
- **5.0 (Sept 2023):** an AI-powered function "semi-automatically generates facial movements", plus **MotionSync** for lip-sync. The 5.0 beta1 notes say "[Generate a face deformer] and [Generate facial motion] can now be executed separately." — [5.0.00 update](https://www.live2d.com/en/cubism/update/update_5_0_00/); [5.0 alpha to beta notes](https://docs.live2d.com/en/cubism-editor-manual/updates5-alpha) (snippets)
- **Limits of facial motion auto-generation:**
  - It is "only available for front-facing faces", and the Four Corners option is face-only.
  - Live2D staff said that if the target deformer has a parent deformer, generation "will not work properly". This is by design, and a fix was promised; whether it shipped is unverified.
  - The SDK does not support it because it is editor-only; generated results are baked into keyforms.
  — [face-auto-edit manual](https://docs.live2d.com/en/cubism-editor-manual/face-auto-edit); [forum](https://community.live2d.com/discussion/1693/editor-5-0-auto-generate-face-motion-error); [SDK support page](https://docs.live2d.com/en/cubism-sdk-manual/cubism-5-new-functions/) (snippets)
- **5.1.00 (announced 2024-07-30)** formally added:
  - **AI sway auto-generation:** for hair and small objects, with adjustable degree, and it also works with blend shapes. It "applies deformation to the warp deformer"; **sway using rotation deformers is not covered**.
  - **Apply 3D Expression:** "immediate generation of 3D rotated shapes" for the X/Y base movement, using depth estimation; "Perspective strength" was recalibrated in the 5.1 alpha2.
  - **Auto deformer generation:** builds full-body deformer configurations for humanoid models.
  — [5.1.00 update](https://www.live2d.com/en/cubism/update/update_5_1_00/); [sway manual](https://docs.live2d.com/en/cubism-editor-manual/auto-generation-of-sway-motion/); [5.1 new features](https://docs.live2d.com/en/cubism-editor-manual/new-function5-1/); [X alpha2](https://x.com/Live2D/status/1778351436549787918) (snippets)
- **External Application Integration API (5.1):**
  - Transport: the Editor is the WebSocket server, using JSON (UTF-8).
  - Access: the user must tick "Allow" in settings before an app can connect.
  - Purpose: "set and retrieve parameter values for the model", for example tracking preview. nizima LIVE shipped a sample plugin, and Live2D GARAGE publishes samples on GitHub.
  — [API manual](https://docs.live2d.com/en/cubism-editor-manual/external-application-integration-api/); [X](https://x.com/Live2D/status/1805528250153918542) (snippets)
- **5.4 alpha extends the API:** "You can now integrate an API to directly add and edit parts, deformers, and parameters on models in the editor." This is a pre-release description, quoted in a search summary of the 5.4 alpha1 announcement; the primary wording is not verified. — [X 5.4 alpha1](https://x.com/Live2D/status/2076954869681066213)
- **Auto mesh generator:**
  - Long-standing (present in the 4.2 manual).
  - Presets: Standard, Deformation (small), Deformation (large); custom presets save as XML.
  - Re-running auto generation after parameters are set is not recommended, because the shape will change.
  - Unclosed meshes can make the texture disappear.
  — [mesh-edit manual](https://docs.live2d.com/en/cubism-editor-manual/mesh-edit/); [4.2 manual](https://docs.live2d.com/4.2/en/cubism-editor-manual/mesh-edit/) (snippets)
- **Physics:** Modeling > Open Physics Settings, with input presets (overwrite, rename, delete). — [physics manual](https://docs.live2d.com/en/cubism-editor-manual/physics-operation/) (snippet)
- **5.3.00 (2026-01-20):**
  - 15 RGB blend modes plus 5 alpha blends.
  - Offscreen drawing for parts.
  - Rotation-deformer position flip.
  - Transparent WebM export.
  - Blend mode and offscreen drawing are exported in moc3.
  - The SDK support line is Cubism 5 SDK R5 beta1+; the latest SDK releases are R6 (2026-10-20) and R6_1 (2026-10-29).
  — [What's New in 5.3](https://docs.live2d.com/en/cubism-editor-manual/new-function5-3/); [SDK 5.3 compatibility](https://docs.live2d.com/en/cubism-sdk-manual/compatibility-with-cubism-5-3/) (snippets)
- A rigger warned that 5.3 features were "not recommended for commercial use" until the official SDK ships, and that VTube Studio support was "in progress". — [X @BURAI_VC2008](https://x.com/BURAI_VC2008/status/2014225238981296397). Ayatsuri2D's README (Nov 2026) still says VTS does not open moc3 5.3. — [README](https://raw.githubusercontent.com/Ayatsuri2D/ayatsuri_2d/main/README.md)
- **5.4 alpha status:**
  - The alpha of Editor and SDK 5.4 was announced 2026-07-14.
  - alpha1 could be used until 2026-09-14/15. Its headline was **parameter controllers (IK-like) supported in the SDK**, including "target-only" controllers that follow a path, released together with Cubism 5 SDK for Unity R7 alpha1.
  - alpha2 could be used until 2026-10-18. Its headline was **significantly enhanced PSD import**: layer merging moved into the editor.
  - Data made in the alpha is alpha-only, with no guarantee.
  - No 5.4 official release was found as of 2026-11-29.
  — [5.4 alpha announcement](https://www.live2d.com/en/information/cubism-5_4-alpha/); [X alpha1](https://x.com/Live2D/status/2076954867437113416); [X alpha2](https://x.com/Live2D/status/2096886206118465815); [creators forum](https://creatorsforum.live2d.com/t/topic/3969) (snippets)

### Inferences
- An agent can use Cubism's own tools as macro steps (auto mesh, auto deformer, face XY generation, Apply 3D, sway generation). Before 5.4's editing API is officially released, though, those steps have to be triggered through the GUI (computer use), not through the API. The 5.1 to 5.3 API is parameter-level only.
- Front-facing-only face generation, warp-only sway, and keyform baking mean that showcase-grade results still need manual cleanup. Expect auto output to be a base rig.
- If 5.4 ships the editing API, it becomes the officially sanctioned path for agent control of Cubism. Watch for the release date and any terms attached.

### Gaps
- Live2D has published no quality metrics for the auto features. Practitioner opinions on Apply 3D and sway quality were not retrieved.
- Version that introduced the Template function and Motion Sync's SDK plugin requirements: not confirmed in this pass.
- Whether a 5.4 beta or official release happened after 2026-10-18: not found.

## (C) Licensing and terms: pricing, commercial use, SDK, automation and AI, writing moc3 without Cubism

### Takeaway
- **FREE vs PRO:** the dividing line is ¥10M annual sales. Below it, individuals and small businesses may use FREE or PRO commercially; at or above it, PRO for business is required.
- **SDK releases:** shipping content with the Cubism SDK needs an **SDK Release (publication) License Agreement**.
- **AI use:** Live2D's FAQ (2025-03-11) says AI-related content and AI-assisted material preparation are not prohibited in principle.
- **Automation:** no official Live2D statement was found that bans driving the Editor with external tools or agents. The いのり concern appears as speculation in replies only.
- **Main legal risk:** the Editor and Core EULAs ban reverse engineering and **using Output Files with competing software/middleware**, and Live2D has enforced against Core license bypassing via DMCA. Clean-room third-party moc3 writers such as Ayatsuri2D and OpenL2D claim their contributors never accepted those EULAs, but no court has tested this.

### Cited Findings
- **Pricing tiers:**
  - FREE or PRO may be used commercially by "General User or Small-Scale Enterprise (most recent annual sales less than 10 million yen)". At ≥¥10M, PRO is required for commercial use.
  - PRO for indie must switch to PRO for business once sales reach ¥10M; a prorated coupon may be offered.
  - Plans are subscription-only, annual or 3-year; there is no perpetual licence.
  - Students get 76% off the 3-year plan.
  - **Exact yen prices were not retrieved.**
  — [help.live2d.com](https://help.live2d.com/en/?p=1908); [comparison](https://www.live2d.com/en/comparison/); [spring sale 2026](https://www.live2d.com/en/information/springsale-2026/); [issoh summary](https://www.issoh.co.jp/md/tech/7816) (snippets)
- **Commissions and sales:** the help centre says commissioned work made with Cubism Editor is not prohibited, and that creators may sell their own works (including on nizima). — [help store_14](https://help.live2d.com/en/store/store_14/) (snippet)
- **SDK:**
  - No initial cost, subject to the Live2D Proprietary Software License and the Open Software License.
  - Before release, content using the SDK needs an **SDK Release License Agreement** (出版許諾契約).
  - A flowchart decides the plan for AI and chatbot interface use.
  - A third-party Steam EULA paraphrases the rule as "annual revenue ≥ ¥10M requires … license paid to Live2D". That is a secondary source.
  — [SDK license](https://www.live2d.com/en/sdk/license/); [Steam EULA 1325860](https://store.steampowered.com//eula/1325860_eula_0) (snippets)
- **AI FAQ (2025-03-11):** "provided that the use is within the scope permitted by the Terms of Use, Live2D does not limit or prohibit any content or the production process thereof, including content that uses AI-related technologies." The Editor and SDK terms "do not prohibit the use of AI-related technologies for the process of preparing source images or other materials." — [help other_33](https://help.live2d.com/en/other/other_33/) (snippet)
- **Sample models:** separate Free Material License; they cannot be used for erotic or violent content. — [Free Material License](https://www.live2d.com/eula/live2d-free-material-license-agreement_en.html) (snippet)
- **Editor EULA reverse engineering:** "The Customer may not reverse engineer, decompile, disassemble, or otherwise attempt to discover the source code of the Software". The only exception is debugging the customer's own modifications. The Japanese text also restricts using output files with middleware that competes or could compete with Live2D's, and licensing Software or Output File content under a non-Live2D licence. — [Editor EULA EN](https://www.live2d.com/eula/live2D-editor-software-license-agreement_en.html); [JP](https://www.live2d.com/eula/live2D-editor-software-license-agreement_jp.html) (snippets)
- **Proprietary Software License (Core):** "The Customer may not use the Derivative Work or the Output File with software(s) or middleware(s) that compete with or could compete with the Software." — [Proprietary License](https://www.live2d.com/eula/live2d-proprietary-software-license-agreement_en.html) (snippet)
- **nizima LIVE EULA:** bans using output configuration such as live.json with competing software (5.1.8). Live2D may suspend use and ask platforms to remove content. — [nizima LIVE EULA](https://www.live2d.com/eula/nizimalive-software-license-agreement_jp.html) (snippet)
- **Enforcement precedent:** in January 2025, Live2D filed a DMCA notice against GitHub repos that "provid[e] the tools to modify and bypass the licensing requirements" of Cubism Core, citing §6.1 and §6.4. — [github/dmca 2025-01-28](https://github.com/github/dmca/blob/master/2025/01/2025-01-28-live2d.md)
- **Clean-room position:**
  - OpenL2D says "no file in this repository was derived from the output of any Live2D software".
  - Ayatsuri2D claims no contributor accepted a Live2D licence, and complains that Live2D's licence "restricts using your own exported files with competing software".
  - CVE-2023-27566 (moc3 memory write in the Core) motivates its bounds-checked parser.
  — [OpenL2D/moc3ingbird](https://github.com/OpenL2D/moc3ingbird); [Ayatsuri README](https://raw.githubusercontent.com/Ayatsuri2D/ayatsuri_2d/main/README.md); [ronsor article](https://undeleted.ronsor.com/live2d-a-security-trainwreck/)
- **External tool operation and いのり:**
  - いのり (@lnkiai) posted on 2026-11-03 that a single standing illustration became a real Live2D model via AI (part separation, inpainting, assembly) that runs in VTS, with an open-source release targeted within the year.
  - On 2026-11-27 they posted that a closed alpha "VTuber制作キット", in which an AI agent automatically operates Cubism Editor, is available to X subscribers, with a free open-source release planned later.
  - Replies worried that Live2D's terms could ban external tool operation; this is user speculation.
  - **No official Live2D statement on this was found.**
  — [X 11-03](https://x.com/lnkiai/status/2117539278632747149); [X 11-27](https://x.com/lnkiai/status/2126261370513678396) (snippets only)
- A practitioner blog (note.com, Jul 2026) on one-image-to-Live2D automation reported these failures: hair shape mismatch, duplicate parts near the shoulders, and misaligned eyes and mouth. — [note.com/dn0288](https://note.com/dn0288/n/nf89c79d14d27?hl=en)

### Inferences
- **Agent operating a licensed Cubism Editor:**
  - The EULA text found prohibits reverse engineering and competing-middleware use of outputs, not GUI automation as such, and Live2D itself ships an external-integration API.
  - Driving the Editor via its API, or via OS-level computer use, does not obviously breach the snippet-level terms. It is still worth checking the full EULA for clauses on "automated means", bots, or license-key sharing (for example, running many instances on cloud machines).
- **Pipeline that bypasses Cubism (Ayatsuri2D writes moc3, VTS loads it):**
  - The user never accepts the Editor EULA, so the output-file clause does not bind them through that route.
  - VTube Studio runs on the Cubism SDK, so VTS's own SDK licensing applies to VTS, not to the model author. This is an inference, not legal advice.
  - The practical risk is policy and enforcement (DMCA or takedown pressure) rather than clear illegality. Interoperability-based reverse engineering of file formats is generally protected in many jurisdictions; that is general knowledge, not sourced here.
- **AI-generated art and rigs:** permitted in principle per the FAQ. Commercial users above ¥10M still need PRO, and SDK-embedding products need a release licence.

### Gaps
- Exact current PRO prices (yen/USD per month or year) could not be retrieved.
- Full English text of the Editor EULA clauses on output files, competing software, and any automation or bot clause: snippet-level only.
- Any official Live2D response to いのり's kit or to Ayatsuri2D: none found (x.com is not fetchable, and search returned nothing).
- No case law on third-party moc3 writers was found.

## Professional showcase-grade commission benchmarks (cost, time, layers, parameters)

### Takeaway
Market prices span three orders of magnitude:
- Japan: about ¥30k for rigging pre-separated art, ¥50k–¥400k for bundled illustration plus rigging.
- Western tiers: about $200–500 basic, $500–1,500 mid, $2,000–5,000+ pro.
- Turnaround: days to weeks for budget rigs.

Hard data on hours, parameter counts and layer counts for showcase-grade models was scarce. Part-count surcharges suggest 50–150+ parts as the normal working range.

### Cited Findings
- **Japanese (crowdworks):** a single production step costs ¥10k–200k; a bundled order costs ¥50k–400k. — [crowdworks.jp](https://crowdworks.jp/times/know-how/9147)
- **Japanese (imitsu):** rigging only for pre-separated art is about ¥30k. Illustration plus modeling is ¥50k–100k, rising to ¥100k–150k with well-known creators. — [imitsu.jp](https://imitsu.jp/cost/movie/live2d-price)
- **Japanese (coconala):** pre-separated illustration costs ¥30k–200k. One coconala listing quotes modeling from ¥65,000 (top tier from ¥128,500), with 3–4 weeks from start to delivery. — [coconala magazine](https://coconala.com/magazine/15477); [coconala listing](https://coconala.com/services/3913985)
- **Part-count pricing:** a Lancers rigger charges the normal fee for 50–100 parts, +¥10k for 101–150, and +¥15k for 151+. — [lancers.jp](https://www.lancers.jp/menu/detail/192572)
- **Western (Viverse 2026):** tiers are $200–500 basic, $500–1,500 mid, $2,000–5,000+ pro, with an overall range of $0 to over $10,000. A face-only rig takes 3–7 days. The tiers are attributed to vtubermodels.com and are secondary. — [Viverse 2026 pricing](https://news.viverse.com/post/vtuber-model-pricing-2026)
- **Western (freelancers):** one rigger's waist-up designed model starts at $1,600. — [Google Doc price sheet](https://docs.google.com/document/d/1uBpw2DkJTNen2sHygiGP1IbmbhtVY9MU3agQmY2T9uU/export?format=pdf). A Fiverr vendor quotes about 5 days for a bust, about 10 days for half-body plus rigging, and up to 15 days for full-body with VBridger. — [Fiverr](https://fiverr.com/tommyvtuber/create-high-quality-live-2d-vtuber-models-rigging-outfits-and-accessories)
- **Reference scale for a "full VTuber model":** 356 meshes, about 19.4k points, 229 deformers, 114 parameters. This is a single example model used in Ayatsuri2D's benchmark, not a market statistic. — [Ayatsuri README](https://raw.githubusercontent.com/Ayatsuri2D/ayatsuri_2d/main/README.md)

### Inferences
- For gap analysis, a showcase-grade target plausibly means about 300+ art meshes, 200+ deformers, and 100+ parameters (including VBridger-style mouth and tongue parameters), with physics groups for hair and accessories. This is anchored only on the Ayatsuri example plus part-count surcharges, so treat it as a working hypothesis.
- Budget rigs (¥30k–65k, 1–4 weeks) are the realistic benchmark an AI pipeline must beat first. Top-tier showcase work ($2k–5k+, or ¥300k+) is the stretch target.

### Gaps
- No sourced figures on rigger hours per model, typical parameter counts for top-tier riggers, or PSD layer counts for showcase models; x.com and YouTube portfolios could not be fetched.
- No 2026 survey data; all prices come from marketplace listings and aggregator articles.
