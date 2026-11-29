# Agent-operable Live2D-style editor tools (MCP / CLI / skills / APIs), state as of 2026-11-29

Research method: READMEs and docs were pulled with curl from raw.githubusercontent.com on 2026-11-29. Web search snippets were used for x.com and live2d.com. live2d.com, creatorsforum.live2d.com and docs.live2d.com could not be reached from this session (DNS blocked), and the GitHub API (stars, dates) was blocked too. So repo star counts and last-commit dates are NOT verified here.

## Q1. Live2D official External Application Integration API: what it covers (commands, permissions), and is there a newer build than 5.4 alpha1?

### Takeaway
The official API is a local WebSocket at ws://localhost:22033. It needs a per-app "Allow" permission to read and set transient parameters, and a separate "Edit" permission for the 5.4-alpha object editing ops. The editing ops are coarse CRUD: you can add/edit/delete parameters, groups, parts, warp/rotation deformers and parameter keys, and set object properties. **It has no op to set keyform vertex or warp control-point positions, and none to render, screenshot or export images.** 5.4.00 alpha2 (External API 1.1.0) replaced alpha1. Alpha1 expired 2026-09-14/15, and alpha2 had a usage limit of 2026-10-18. I found no evidence of a 5.4 beta or final release as of late Nov 2026 (unverified).

### Cited Findings
- Transport and permissions: the client connects to the editor over WebSocket at `ws://localhost:22033`. The user enables it under File → External Application Integration Settings with the "Use" toggle, then ticks **Allow** (read/write parameter values) and **Edit** (5.4-alpha editing) for the app. Permission must be granted again after every editor restart. — [nana7chi README](https://github.com/nana7chi/CubismExternalEditMCP)
- The parameter read/write subset (GetParameterValues/SetParameterValues, GetDocuments, GetCurrentEditMode) works on Editor 4.x+. Structure queries and editing need 5.4 Alpha. — [nana7chi README](https://github.com/nana7chi/CubismExternalEditMCP)
- Full wire-op inventory (56 entries) per Cubism API Bridge's contract doc:
  - Registration: RegisterPlugin, GetIsApproval, GetIsEditApproval.
  - Reads: GetParameterValues, GetParameters, GetParameterGroups, GetDocuments/GetDocument, GetCurrentDocumentUID, GetCurrentModelUID, GetCurrentEditMode, GetPhysicsInfo, GetParameterKeys, GetObjectsByParameterKeys, GetParameterStructure, GetPartStructure, GetDeformerStructure, GetObject, GetSelectedObjects.
  - Commands: SetParameterValues, ClearParameterValues, SetGlobalVersion, SendCubismLog.
  - Subscriptions: Notify{Physics,Moc,Motion,MotionSync}FileExported, NotifyChangeEditMode, NotifyUndoCancel.
  - Edit lifecycle: EditBegin/EditEnd(Cancel?), EditSendLog, EditSendProgress.
  - Edits: Add/Delete/MoveParameterKey, Add/Edit/Delete/MoveParameter, Add/Edit/Delete/MoveParameterGroup, Add/ClearSelectedObjects, DeleteObject, MoveObjectOnPartsPalette, AddPart/EditPart, EditArtMesh, EditGlue, AddRotationDeformer, AddWarpDeformer, EditRotationDeformer, EditWarpDeformer.
  - Source: [cubism-api-bridge NATIVE-API.md](https://github.com/sayaka-aiart/cubism-api-bridge/blob/HEAD/docs/NATIVE-API.md)
- The warp ops only take structural fields. AddWarpDeformer accepts `WarpDivH/V, BezierDivH/V, ConsiderChildKeyforms, SnapCenter, TargetObjectIds, Mode`. EditWarpDeformer accepts name/ID/parent/opacity/multiply/screen colour/divisions. **No control-point or keyform-geometry field exists.** EditRotationDeformer takes Angle/BaseAngle/Scale. EditArtMesh takes opacity, colours, clipping, draw order, blend and culling, but **no vertices**. — [NATIVE-API.md](https://github.com/sayaka-aiart/cubism-api-bridge/blob/HEAD/docs/NATIVE-API.md)
- Pivot positions of rotation deformers can be read but not written via the official API. That limit is why one fork added a native DLL. — [MurasameCyan fork README](https://github.com/MurasameCyan/CubismExternalEditMCP)
- There is no AddGlue op (only EditGlue). — [alpha2 release research](https://github.com/sayaka-aiart/cubism-api-bridge/blob/HEAD/docs/alpha2-release-research.md)
- Observed quirks on alpha2:
  - Newly added parameters/parts appear in Get*Structure but are rejected by EditParameter/GetObject within the same edit block, until EditEnd(Cancel:false) commits.
  - ClearParameterValues immediately after SetParameterValues may leave the old pose visible.
  - GetSelectedObjects returns a bare array.
  - Committing edits does not save the CMO3.
  - Source: [alpha2 release research](https://github.com/sayaka-aiart/cubism-api-bridge/blob/HEAD/docs/alpha2-release-research.md); [Bridge README](https://github.com/sayaka-aiart/cubism-api-bridge)
- Version and status of alpha2: the bridge validated against "Cubism Editor 5.4.00 alpha2 / External API 1.1.0" and marks each op's live-evidence level. Examples: GetDeformerStructure is "raw-read-probed-contract-pending", and AddWarpDeformer is "live-edit-readback-tested". — [alpha2 API matrix](https://github.com/sayaka-aiart/cubism-api-bridge/blob/HEAD/docs/alpha2-api-matrix.md)
- Official announcement: 5.4 alpha announced 2026-07-14. Alpha1 limited release until 2026-09-14. Alpha2 limited release until 2026-10-18, adding enhanced PSD import with in-editor layer merging. Live2D says it will move to beta after the alpha period once specs are final. Settings changed in the alpha do not carry over to the beta or final release. — [Live2D X alpha1](https://x.com/Live2D/status/2076954867437113416); [Live2D X alpha2](https://x.com/Live2D/status/2096886203937341784); [Cubism 5.4 Alpha announcement](https://www.live2d.com/en/information/cubism-5_4-alpha/) (search snippet only); [alpha2 download topic](https://creatorsforum.live2d.com/t/topic/3969)
- Official SDK manual: the editing expansion is an Editor feature, not supported by the Cubism SDK. The API is documented in a separate "Cubism Editor 5.4 alpha1 External Application Integration Developer Manual". — [SDK manual 5.4 alpha](https://cubism.live2d.com/link/manual5_4_alpha_sdk_en) (search snippet)
- Official samples: Live2D-Garage/CubismExternalAppPluginSamples, branch `54alpha`. It has 01_ParameterControl, 02_nizimaLIVEBridge, 03_ParameterComp and 04_EditSample (the 5.4 alpha edit API sample). HTML samples need re-approval on every page reload. A fork, pakholeung37/cubism-editor-computer-use, adds an async Python client plus API inventory and validation docs. — [pakholeung37/cubism-editor-computer-use README](https://github.com/pakholeung37/cubism-editor-computer-use)

### Inferences
- Since alpha2 expired 2026-10-18 and I found no beta, any tool that depends on the 5.4 editing API may not run on a currently launchable official build at this date. The parameter-only read/set subset still works on 4.x/5.x stable.
- To shape warp control points per keyform or to see rendered output, an agent must use either (i) native in-process bridges that call undocumented Editor internals (OranImp, MurasameCyan DLL), or (ii) a non-Cubism editor with its own model format (StandRig, Catchlight, VTuber制作キット).

### Gaps
- I could not read creatorsforum topic 3938 (the official manual download) or docs.live2d.com: blocked hosts. The exact official op list, permission wording and any per-op restrictions come from third-party transcriptions.
- I have no confirmation of a 5.4 beta, alpha3 or a newer API version (>1.1.0) after 2026-10-18. Check live2d.com/information.

## Q2. nana7chi/CubismExternalEditMCP (PyPI `cubism-mcp`) and the MurasameCyan fork

### Takeaway
nana7chi is a thin, MIT-licensed Python MCP wrapper over the official API. The README says 42 tools, and the en README in the fork says 45. It runs on Windows and macOS and needs 5.4 Alpha. It cannot edit keyform geometry and cannot render. The MurasameCyan fork adds an optional Windows-only native DLL, "CubismBridge" 0.7.3, which registers 75 native ops behind 3 MCP tools. It adds save, MOC/model export, PSD import, auto-mesh, physics stepping, animation and video export, and screenshot-to-ArtMesh. It targets 5.4.00 alpha2 only.

### Cited Findings
- Architecture: AI Agent → stdio MCP (`cubism_mcp.py`, "42 Tools") → WebSocket ws://localhost:22033 → Cubism Editor 5.4 Alpha. Requires Python ≥3.10. Install with `uvx cubism-mcp` (PyPI), `uvx --from git+...`, or a local clone. Dependencies are `mcp` and `websockets`. Supports Claude Code, Codex, Workbuddy. License MIT. — [nana7chi README](https://github.com/nana7chi/CubismExternalEditMCP)
- Tools:
  - Diagnostics: `cubism_status`.
  - Read/write: get_model_uid, get_documents, get_document, get_current_edit_mode, get/set/clear_parameter_values, get_parameters, get_parameter_groups.
  - Structure (5.4α): get_parameter_structure, get_part_structure, get_deformer_structure, get_object, get_selected, get_parameter_keys, get_objects_by_parameter_keys.
  - Edit (5.4α): add/edit/delete parameter and parameter group, move parameter/group, add/delete/move_parameter_key, add_part, edit_part, edit_artmesh, edit_glue, delete_object, move_object_on_parts_palette, add/edit warp and rotation deformer, add/clear selected objects, `cubism_edit`, `cubism_edit_batch` (single transaction, rollback on failure).
  - Source: [nana7chi README](https://github.com/nana7chi/CubismExternalEditMCP)
- Limits stated in the README: the alpha expires 2026-09-14; Allow+Edit must be re-granted after each editor restart; only one model is handled at a time; edits are auto-wrapped in EditBegin/EditEnd. The token is cached at `~/.cubism-mcp/token.txt`. — [nana7chi README](https://github.com/nana7chi/CubismExternalEditMCP)
- Listed on Glama. — [glama.ai listing](https://glama.ai/mcp/servers/nana7chi/CubismExternalEditMCP)
- MurasameCyan fork details:
  - 45 MCP tools, including `cubism_bridge_status`, `cubism_bridge_ops` and `cubism_bridge_invoke`, the last with a whitelist enforced by the bridge registry.
  - "CubismBridge 0.7.3 registers 75 native operations."
  - It ships as `cubism_bridge.dll` plus a `jli_generic.dll` proxy installed as the editor's `app\jre\bin\jli.dll`, without modifying Live2D_Cubism.jar.
  - Targets "Windows / Cubism Editor 5.4.00 alpha2" and may need re-release after editor upgrades.
  - Source: [MurasameCyan README](https://github.com/MurasameCyan/CubismExternalEditMCP); [bridge-v0.7.3 release](https://github.com/MurasameCyan/CubismExternalEditMCP/releases/tag/bridge-v0.7.3)
- Bridge ops named in the README:
  - Document, export, PSD and mesh: `editor.document.save`, `editor.export.moc`, `editor.export.modeldata.update`, `editor.psd.layers/import`, `editor.mesh.generate` (auto-mesh with density 10–200, remaps all keyforms).
  - Physics and pose: `editor.physics.step` (isolated simulation of 1–10000 frames; returns gravityApplied=false), `editor.randomPose.*`.
  - Canvas, resources and selection: `editor.canvas.guides.*`, `editor.textureAtlas.get/update`, `editor.resources.*`, `editor.selection.set`.
  - Generic menu commands: `editor.command.invoke`, which wraps native menu commands. Dialog commands need `allowDialog=true`; destructive ones need `confirm=true`.
  - Named commands: `command_screenShot`, `command_screenShotToArtMesh`, `command_fitArtMeshContour` (moves the selected points of the current keyform to fit the alpha contour), `command_setControllerPointAsCorner`, `command_createFormAnimationKey`, `command_BakeMotionSync`.
  - Animation: track/keyframe editing, plus MOV/MP4/WebM video export with no audio.
  - Source: [MurasameCyan README](https://github.com/MurasameCyan/CubismExternalEditMCP)
- Maturity disclaimer: "Of the frozen 345 historical command names, 274 have scoped behavioral evidence and 71 still lack passing evidence." A disconnect or timeout returns `BridgeOutcomeUnknown`, with no replay. Undo may leave dirty=true. — [MurasameCyan en README](https://github.com/MurasameCyan/CubismExternalEditMCP/blob/HEAD/i18n/README_EN.md)

### Inferences
- (a) Warp control-point shaping per keyform: **not possible with nana7chi**. The fork only partly covers it: `fitArtMeshContour` and `setControllerPointAsCorner` act on a UI point selection, and I found no documented "set arbitrary keyform point coordinates" op.
- (b) Render feedback: nana7chi has none. The fork has `command_screenShot` and video export, but the README does not state clearly whether the PNG returns to the agent as an image.

### Gaps
- Exact current tool count: the nana7chi zh README says 42 and the fork's en README says 45, so the PyPI latest is unclear.
- Whether nana7chi was updated for alpha2 or a post-alpha build after 2026-10-18 is unverified (GitHub API blocked).

## Q3. OranImp/cubism53-native-mcp

### Takeaway
This is the most capable agent-to-Cubism tool found. It runs in-process via a Java Attach agent on Windows x64, against the **stable** Cubism 5.3.03/5.3.04, so it has no alpha expiry. It now exposes **93 tools**, not 75. It covers both key needs: **(a)** `set_form_positions` writes vertices of an ArtMesh or warp-deformer keyform, plus `mirror_keyforms`; **(b)** `render_png` and `render_pose_set` do offscreen transparent rendering. It is MIT, but it relies on undocumented internals with a JAR SHA-256 allowlist.

### Cited Findings
- It operates "Live2D Cubism Editor 5.3.03 and 5.3.04 on Windows x64 through MCP stdio … 93 tools and calls the running editor's native modeling, animation, physics, rendering, and export functions. Canvas preview uses Cubism's official local WebSocket API." v0.4.2 source adds mutual authentication; the published portable bundle is v0.4.1. "All 93 tools passed regression checks on both editor builds." — [OranImp README.en](https://github.com/OranImp/cubism53-native-mcp/blob/HEAD/README.en.md)
- Install: a portable ZIP bundles CPython, MCP dependencies, prebuilt bridge JARs and the Java Attach runtime. It checks `Live2D_Cubism.jar` against SHA-256 hashes per build; an "Unsupported Cubism editor JAR" error appears otherwise. Source install needs Python ≥3.11 and JDK 17. The native bridge listens on 127.0.0.1:22055; preview uses port 22033. It generates configs for Claude Code (`.mcp.json`), Codex, CC Switch and DeepSeek Harness. — [OranImp README.en](https://github.com/OranImp/cubism53-native-mcp/blob/HEAD/README.en.md)
- Tools, all prefixed `cubism_native_`:
  - Inspect: `objects` and `object` (keyforms, UVs, mesh data).
  - Create and import: `create_warp`, `create_rotation`, `fit_warp_to_children`, `import_png`, `import_psd`, `plan_psd_reimport`, `reimport_psd`.
  - Hierarchy: `reparent`, which preserves shape.
  - Keyforms: `add_parameter_keys`, **`set_form_positions`** ("Update the existing vertices of an ArtMesh or warp deformer keyform"), `set_form_properties` (draw order, opacity, rotation angle/pivot/scale), `set_form_colors`, `mirror_keyforms`.
  - Mesh: `set_mesh_topology`, `auto_generate_mesh`.
  - Evaluate and render: `evaluate` (canvas vertices for given poses), **`render_png`** ("Render a transparent PNG offscreen with an independent parameter copy"), `render_pose_set`.
  - Physics: `physics`, `update_physics_group`, `edit_physics_groups`, `import_physics3`, `simulate_physics` (frame-by-frame).
  - Rig extras: Glue tools including `suggest_glue_pairs`, blend shapes, ArtPaths, texture atlas.
  - Animation: CAN3 scenes and timeline keys.
  - Export: `export_runtime_model`, `export_motion3`, `export_expression3`, `export_physics3`, `export_runtime_package`.
  - Edit control: `edit_batch` (plan → apply in one undo group), `undo`/`redo`.
  - Source: [OranImp README.en](https://github.com/OranImp/cubism53-native-mcp/blob/HEAD/README.en.md)
- Limits:
  - The 5.3.03 native SDK exporter omits ArtPaths.
  - Edits share the native undo stack with manual edits.
  - Multiple editors require PID or profile selection.
  - Renders at 4K+ reserve exclusive capacity.
  - The bridge source is MIT; the Editor is licensed separately.
  - Source: [OranImp README.en](https://github.com/OranImp/cubism53-native-mcp/blob/HEAD/README.en.md)

### Inferences
- `set_form_positions` only updates **existing** vertices. For a warp deformer these are its grid/Bezier control points per keyform, so per-keyform warp shaping should be feasible numerically. `evaluate` plus `render_png` give the agent a numeric and visual feedback loop.
- Being "in-process" via Java Attach against hash-pinned JARs makes it brittle to any Cubism update (5.3.05, 5.4). It also carries ToS risk, since it uses undocumented internals.

### Gaps
- The brief said "75 tools", but the README now says 93. 75 may refer to an older version, or be confused with the MurasameCyan bridge's 75 ops.
- I did not read VALIDATION.md. There is no independent confirmation of warp-keyform shaping quality.

## Q4. sayaka-aiart StandRig (+ StandRig Connect, Cubism API Bridge)

### Takeaway
StandRig 0.2.0 is an Apache-2.0, Node-based standalone 2D rigging core built to be edited by AI. It has 13 MCP tools and a transaction API with dry-run, numeric QA, commit and checkpoints. It **does** support numeric shaping of warp pins per keyform through `deform-brush` (surface `warp-pins`, destination additive `keyform`) and `warp-pin-binding-key`. It **does** return renders to the agent via `standrig_render`: a 240px snapshot, a failure diff, or a reference contact sheet. It is its own format (.srig/JSON) and does not create or play cmo3/moc3. The separate Cubism API Bridge only reads Cubism data and sets transient poses.

### Cited Findings
- "A 2D modeling core that AI can edit, with an embeddable playback runtime." It imports a parts-separated PSD and edits meshes, deformers and keyforms through MCP. The early developer release is 0.2.0. It needs Node.js 22.12+ or 24+ and was tested on Windows. The browser UI is in Japanese. License Apache-2.0. — [StandRig README.en](https://github.com/sayaka-aiart/StandRig/blob/HEAD/README.en.md)
- Importing a PSD does not auto-create a rig. Input must be PSD only, with ≥2 image layers. There is no auto part separation and no image generation. Live2D `.motion3.json` import is not implemented. `.exp3.json` import/export is supported. "StandRig itself does not create, convert or play cmo3/moc3 files." — [StandRig README.en](https://github.com/sayaka-aiart/StandRig/blob/HEAD/README.en.md)
- MCP: 13 `standrig_*` tools. `standrig_render` produces "One 240px snapshot/failure PNG, or a required reference contact sheet after QA", and it requires QA evidence for the current revision. There are 36 typed transaction action variants. `expectedRevision` and `qa` are mandatory. — [StandRig docs/MCP.md](https://github.com/sayaka-aiart/StandRig/blob/HEAD/docs/MCP.md)
- Deformation: `deform-brush` has six deterministic operators: smooth, relax, inflate, pinch, bend and contour-follow. Surfaces are `artmesh` (mesh-local), `warp-pins` (warp-local) and `shared-warp` (stage). Destinations are `base`, `blend-shape` and additive `keyform`. Warp-pin smooth/relax needs explicit edges. Triangle inversion rejects the operation. — [StandRig docs/DEFORM.md](https://github.com/sayaka-aiart/StandRig/blob/HEAD/docs/DEFORM.md)
- Operations include `deformer-kind-set` (group/rotate/warp) and `warp-pin-binding-key` (deformerId, pinId, parameter, property, input, value, interpolation/curve). — [StandRig docs/OPERATIONS.md](https://github.com/sayaka-aiart/StandRig/blob/HEAD/docs/OPERATIONS.md)
- The AI operating guide requires reference images and a manifest before editing. Its workflow is dry-run → QA → commit → render the max poses via `/api/screenshot` or `/api/reference/sheet` → compare against the targets. "Passing numeric QA does not establish visual completion." The MCP has no image-generation or arbitrary-file-writing tool. — [AI_OPERATING_GUIDE.md](https://github.com/sayaka-aiart/StandRig/blob/HEAD/AI_OPERATING_GUIDE.md); [README.en](https://github.com/sayaka-aiart/StandRig/blob/HEAD/README.en.md)
- Pendulum physics, draw order, clips and colours are documented in docs/RIG-FEATURES.md. — [README.en](https://github.com/sayaka-aiart/StandRig/blob/HEAD/README.en.md)
- StandRig Connect is a separate Windows app, 0.1.0 dev-preview, source-only. It provides camera tracking (head, eyelids, gaze, mouth, optional upper body), OBS output with Spout2, an audio lip-sync based on a uLipSync MFCC adaptation, and an HTTP parameter API at 127.0.0.1:22036 with 1s override expiry. — [README.en](https://github.com/sayaka-aiart/StandRig/blob/HEAD/README.en.md)
- Cubism API Bridge: a separate repo exposing TS, Python and local HTTP (port 22035) clients over the official External API. Validated on 5.4 alpha2 / API 1.1.0. It is experimental and not on npm/PyPI. The registry has 56 items, with 47 ordinary ops over HTTP/Python. It supports explicit edit sessions where exiting cancels by default. Through StandRig MCP it offers only `standrig_bridge_status`, `standrig_bridge_read` and `standrig_bridge_pose`. "Persistent editing from StandRig, automatic synchronization … model conversion and motion import are not implemented." — [cubism-api-bridge README.en](https://github.com/sayaka-aiart/cubism-api-bridge/blob/HEAD/README.en.md)

### Inferences
- StandRig is the best documented "agent-native" loop (numeric gates plus rendered snapshots). Its output, however, does not run in VTube Studio or other Live2D runtimes unless via Connect.

### Gaps
- The bridge's license was not checked.
- How faithfully StandRig's warp-pin model maps to Cubism's warp deformer is unverified.

## Q5. J621111/live2d-automation

### Takeaway
This is an MIT Python MCP server and CLI that produces a **mock** intermediate Live2D package from one image. Its "native GUI adapter" is a PoC that drives Cubism's Windows GUI with keystroke and menu macros (launch, import PSD, apply template, export). It does not do real deformer or keyform editing and has no render feedback to the agent.

### Cited Findings
- "Generate a mock intermediate Live2D package from a single character image." Tools: analyze_photo, detect_face_features, generate_layers, create_mesh, setup_rigging, configure_physics, generate_motions, export_model, close_session, full_pipeline. — [README](https://github.com/J621111/live2d-automation)
- "The exporter writes a mock intermediate bundle, not a production-ready Live2D runtime model". `ready_for_cubism_editor` stays false. — [README](https://github.com/J621111/live2d-automation)
- Native GUI adapter: an external command contract (exit code 0 success, 64 unsupported/fallback). A built-in Windows controller uses PowerShell scripts for `launch_editor`/`import_psd`. `apply_template` and `export_embedded_data` rely on user-calibrated `template_menu_sequence`/`export_menu_sequence` keystrokes, for example `%m t a` (Modeling → Model template → Apply). It has dry_run and execute modes and writes calibration reports of window titles. — [README](https://github.com/J621111/live2d-automation)
- Listed on Glama. — [glama.ai](https://glama.ai/mcp/servers/J621111/live2d-automation)

### Inferences
- Treat it as a prototype. Its only real-Cubism path is the official Model Template feature driven by UI macros, which is fragile and has no keyform control.

### Gaps
- Activity and maturity date are not verified.

## Q6. hyperlogue/catchlight (catchlight-editor CLI + agent skill)

### Takeaway
Catchlight is an Apache-2.0/MIT 2.5D animation stack in Rust/WASM, inspired by Inochi2D. It has its own `.clm` format and an importer from Inochi2D. Its `catchlight-editor` binary serves a local browser editor and also takes agent CLI commands against the same live session. A published skill, `edit-catchlight-model`, sets up a human↔agent **review loop**: user comments with images are fetched, the agent replies and can attach `preview --out` renders, and versions are saved. So (b) rendered output is supported. It is not Live2D/Cubism-compatible.

### Cited Findings
- `catchlight-editor` is "one binary that runs the editor host, serves the editor UI on 127.0.0.1, opens the browser, and runs agent commands against the same session". It installs via an install.sh/ps1 release, `npx @catchlight/editor`, or `cargo install catchlight-editor`. An agent example is `catchlight-editor node tree`. The skill installs with `npx skills add hyperlogue/catchlight --skill edit-catchlight-model --global`. The Rust runtime crate is `catchlight = "0.4"`, with wgpu/bevy features. — [catchlight README](https://github.com/hyperlogue/catchlight)
- Heavily inspired by inochi2d/inox2d; `catchlight-importer` converts inochi2d models. The software is dual Apache-2.0/MIT; models and images are CC0. — [catchlight README](https://github.com/hyperlogue/catchlight)
- Skill workflow: run `catchlight-editor guide` once per session (the guide comes from the binary). Then use `review listen` / `review fetch --attachments-dir` / `review watch`, followed by `review reply <thread> -m … --key <k> --attach <image>` "when a `preview --out` render shows the result", and `--save-version <label>`. The agent should "Open every image it saved before acting." — [SKILL.md](https://github.com/hyperlogue/catchlight/blob/HEAD/skills/edit-catchlight-model/SKILL.md)

### Inferences
- The render-back loop is strong. Whether arbitrary per-keyform deformer point editing is exposed is likely but unverified: the CLI command list lives in `catchlight-editor help`, which I did not run.

### Gaps
- The full CLI command reference (deformer and keyform ops, physics) was not retrieved. Check the docs or `catchlight-editor help`.

## Q7. Developerprit/live2d-skills

### Takeaway
Not found. `raw.githubusercontent.com/Developerprit/live2d-skills/HEAD/README.md` returned 404, and web search found nothing. The repo may be private, renamed or nonexistent.

### Cited Findings
- A related, different skill: bellisji233/live2d-halfbody-skill, a Claude Code skill listed on SkillsLLM. — [SkillsLLM listing](https://skillsllm.com/skill/live2d-halfbody-skill)

### Gaps
- I could not verify the existence or contents of Developerprit/live2d-skills.

## Q8. いのり (@lnkiai) VTuber制作キット

### Takeaway
A closed alpha shared with X subscribers. It is described both as generating Live2D-format models **without Cubism** (runnable in VTube Studio) and as having an AI agent **auto-operate Cubism Editor**, so the descriptions conflict and it may do both. It uses Claude Code or Codex. Free open-source release is planned "by year-end". All information comes from X post snippets only.

### Cited Findings
- "AIエージェントがLive2D Cubism Editorを自動操作し、モデリングをサポートします！ Xのサブスク加入者向けに先行公開…将来的には無料・オープンソース" — [X post 2126261370513678396](https://x.com/lnkiai/status/2126261370513678396)
- "VTuber制作キットではCubismを使わずにLive2D形式のモデルを生成する仕組み…VTube Studioでそのまま動かせます…Live2D Cubismを持っている方は、後からモデルを編集することもできます" (a reply to @sayaka_aiart) — [X post 2119412310615957975](https://x.com/lnkiai/status/2119412310615957975)
- "Claude CodeやCodexを使い、AIと確認・調整しながらLive2D風アバターを作れる仕組み" — [X post 2111011593119306191](https://x.com/lnkiai/status/2111011593119306191)
- It claims about 3 minutes from one 立ち絵 (standing illustration) to an assembled Live2D model, and image generation in as few as 4 images. A beta was planned first. — [X post 2119019264824979666](https://x.com/lnkiai/status/2119019264824979666)
- It claims automation of part separation, inpainting and assembly, with the model running in VTube Studio. — [X post 2117539278632747149](https://x.com/lnkiai/status/2117539278632747149)

### Inferences
- The kit apparently writes moc3/model3 directly (non-Cubism). The later alpha adds Cubism automation, which likely uses the External API or a native bridge. That is unverified.

### Gaps
- There is no repo, docs or license. Its operations (deformers, keyform shaping, physics, render feedback) and platform are unknown. Post dates could not be verified.

## Q9. Other MCP servers / tools for Live2D, Inochi2D, Spine

### Takeaway
A few other servers exist, but none beyond those above does real Cubism keyform editing. For Spine there are rig-generation MCPs. I found no Inochi2D MCP; Catchlight's importer is the closest.

### Cited Findings
- shifusen329/live2d-mcp: a basic Python MCP. Glama marks it "cannot be installed". — [glama](https://glama.ai/mcp/servers/shifusen329/live2d-mcp)
- live2d-to-agent: controls a desktop-pet Live2D's expressions, motions and models via MCP. The SDK is not included. This is runtime control, not authoring. — [glama search results](https://glama.ai/mcp/servers/ulhcs9dal1) (snippet; attribution of the ID to this server is uncertain)
- spine-anim-mcp generates Spine 4.2 rigs and procedural animations from PSD. spine-mcp builds Spine animations from cut-up parts and needs a local Spine install. Others use the Spine CLI for export and packing. — [mcp.so spine2d-animation-mcp](https://mcp.so/servers/spine2d-animation-mcp); [glama spine-mcp](https://glama.ai/mcp/servers/yyfvbl3guq); [glama Spine integrations](https://glama.ai/mcp/servers/integrations/spine)
- PyPI `cubism-mcp` = nana7chi's package. — [nana7chi README](https://github.com/nana7chi/CubismExternalEditMCP)

### Gaps
- No search on PyPI for other names, and no dedicated Inochi2D/Inochi Creator MCP search was done. That coverage is incomplete.

## Summary matrix: (a) per-keyform warp control-point shaping, (b) render back to agent
- Official External API (5.4α2, API 1.1.0): (a) No; (b) No. Editor alpha expired 2026-10-18.
- nana7chi cubism-mcp: (a) No; (b) No. Win/Mac, MIT.
- MurasameCyan fork + CubismBridge DLL 0.7.3: (a) Partial (selection-based point commands only); (b) Partial (screenshot and video export; return path unclear). Win, 5.4.00α2 only.
- OranImp cubism53-native-mcp v0.4.x, 93 tools: (a) **Yes** (`set_form_positions`, `mirror_keyforms`); (b) **Yes** (`render_png`, `render_pose_set`, `evaluate`). Win x64, stable 5.3.03/5.3.04, MIT, uses undocumented internals.
- StandRig 0.2.0: (a) **Yes** in its own format (warp-pins keyform brush and pin keys); (b) **Yes** (`standrig_render` 240px snapshots). No moc3. Apache-2.0.
- Catchlight: (a) Likely (unverified); (b) **Yes** (`preview --out` plus review loop). .clm format, Apache/MIT.
- live2d-automation: (a) No; (b) No. Mock output plus GUI macros, MIT.
- VTuber制作キット: unknown. Closed alpha, outputs Live2D format.
