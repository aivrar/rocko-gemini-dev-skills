# Rocko Gemini Dev Skills

![Rocko Gemini Dev Skills](https://agentrocko.com/assets/skills/rocko-gemini-dev-skills-hero.png)

Version **2.0.0** · MIT · Author: **aivrar**

Production Gemini application engineering covering long-context caching, multimodal verification, strict structured tool calling, thinking budgets, streaming retries, eval harnesses, and grounded research.

This skill pack contains **10 skills and 20 curated lessons**. It preserves all nine existing v1 lesson IDs and their content. Skills provide procedures and verification gates; importing the pack does not configure a Gemini account, grant tool permissions, or establish that a particular model supports every feature. Check current model capabilities and account quotas when applying the guidance.

- [Wiki and reference](https://github.com/aivrar/rocko-gemini-dev-skills/wiki)
- [Latest release and checksums](https://github.com/aivrar/rocko-gemini-dev-skills/releases/latest)
- [Agent Rocko](https://github.com/aivrar/AgentRocko)

## Included skills

| Skill | Purpose |
| --- | --- |
| [long-context-caching-and-grounding](skills/long-context-caching-and-grounding.md) | Organize large documents and codebases for reliable Gemini context caching using stable prefixes, TTL hygiene, bounded slices, and exact citations. |
| [multimodal-media-verification](skills/multimodal-media-verification.md) | Verify images, audio, video, and PDF outputs systematically using resolution tiers, FPS sampling math, and transcript timestamp alignment. |
| [structured-tool-calling-hygiene](skills/structured-tool-calling-hygiene.md) | Design strict JSON tool schemas, validate arguments cleanly, coordinate parallel and sequential tool loops, and handle retries deterministically. |
| [gemini-deep-research-workflow](skills/gemini-deep-research-workflow.md) | Plan bounded multi-step research, maintain claim-level evidence ledgers, reconcile conflicting sources, and stop on explicit criteria. |
| [gemini-interactive-demo-craft](skills/gemini-interactive-demo-craft.md) | Build focused interactive Gemini demonstrations with explicit state contracts, bounded inputs, streaming resilience, and verified outcomes. |
| [research-visuals-and-diagrams](skills/research-visuals-and-diagrams.md) | Translate verified research evidence into legible diagrams and charts with traceable numbers, honest scales, and accessible color palettes. |
| [gemini-thinking-and-reasoning-budgets](skills/gemini-thinking-and-reasoning-budgets.md) | Match thinking budgets to task difficulty, separate planning from tool execution, and guard latency and token ceilings cleanly. |
| [gemini-streaming-retries-and-rate-limits](skills/gemini-streaming-retries-and-rate-limits.md) | Handle SSE streaming chunks, partial structured output safety, exponential backoff with jitter, circuit breakers, and tier failover. |
| [gemini-eval-harnesses-and-prompt-regression](skills/gemini-eval-harnesses-and-prompt-regression.md) | Build golden evaluation datasets, deterministic schema and factuality graders, and prompt regression gates before shipping changes. |
| [gemini-grounding-search-and-code-execution](skills/gemini-grounding-search-and-code-execution.md) | Combine live web search grounding with sandboxed code execution while strictly separating observed receipts from model inference. |

## Curated lessons

- `item-gem-01-schema-strictness` — Enforce strict tool schemas and explicit arguments
- `item-gem-02-multimodal-qa` — Verify visual and audio tracks together
- `item-gem-03-bounded-context` — Retrieve minimal relevant context slices
- `item-gem-04-structured-grounding` — Separate observed receipts from inference
- `item-gem-05-deterministic-retries` — Validate structured outputs before side effects
- `item-gem-06-evidence-ledger` — Keep a claim-level evidence ledger
- `item-gem-07-research-stopping-rule` — Bound research with explicit stopping criteria
- `item-gem-08-demo-state-contract` — Make interactive demos reproducible
- `item-gem-09-evidence-first-visuals` — Ground visuals before polishing them
- `item-gem-10-cache-identity` — Bind caches to revision and access scope
- `item-gem-11-cache-economics` — Measure cache savings and bound retention
- `item-gem-12-sampling-coverage` — State what media sampling can miss
- `item-gem-13-effect-idempotency` — Resolve uncertain effects before replay
- `item-gem-14-thinking-capabilities` — Discover thinking controls per model
- `item-gem-15-budget-escalation` — Escalate effort only for the right failure
- `item-gem-16-stream-terminal-state` — Validate the terminal stream before using structured output
- `item-gem-17-jitter-and-admission` — Combine bounded jitter with admission control
- `item-gem-18-golden-eval-contract` — Version golden cases and deterministic graders
- `item-gem-19-paired-regression-gates` — Compare candidates on matched cases and critical slices
- `item-gem-20-grounded-computation` — Keep source evidence and execution receipts distinct

## Online installation

1. Open **Work → Role Packs** in Agent Rocko.
2. In **Import from GitHub**, enter `https://github.com/aivrar/rocko-gemini-dev-skills`, or locate the repository through `topic:agent-rocko-skill`.
3. Review the pack identity, version, preflight diff, and secret-scan results before approving installation. Confirm that the selected release identifies version **2.0.0**.
4. Skills stage inert into the target role's **Value Check Skill Inbox**; lessons merge non-destructively. Review the staged skills under your role's normal activation process.

## Offline installation

1. On a connected machine, open the release page and select **v2.0.0**. Obtain `rocko-gemini-dev-skills-v2.0.0.rocko-role.zip` and the accompanying `SHA256SUMS.txt` when that release is available.
2. Compute the ZIP's SHA-256 digest with your platform's checksum utility and compare the full digest with the entry in `SHA256SUMS.txt`. Transfer both files to the offline machine and verify the ZIP again there. A matching digest checks integrity; obtain the checksum through a trusted release source.
3. Open **Work → Role Packs** and use the local ZIP import option. Review the manifest version, preflight diff, and scan results, then approve the import.
4. Confirm the imported inventory contains 10 skills and 20 lessons, including the existing nine lesson IDs. Review the staged inbox before activation.

The source pack documents the expected release artifact names; it does not itself publish a release or bundle the Gemini SDK. Offline import makes the procedures available locally. Live grounding and model calls still require the appropriate authorized service connection.

## Applying the pack

Start with strict tool calling and request budgets when building an application. Add long-context caching when repeated context has measured reuse value. Use media verification for supplied assets, research and grounding for evidence collection, and the evaluation workflow before shipping a prompt or model change. Demo and visualization skills turn verified outcomes into accessible presentations.

Numbers in the procedures are concrete starting policies or worked examples, not universal Gemini service limits. Model identifiers, supported thinking controls, tool combinations, prices, quotas, and retention behavior must be checked against the selected service. Completion claims require actual execution receipts; partial streams, proposed code, and sampled media checks have explicitly bounded meanings.

## Source inventory

The pack root contains `rocko-role.json`, `lessons.jsonl`, and a `skills` directory with the ten Markdown files listed above. Keep that layout when preparing an import artifact: every skill file referenced by the manifest must be present with its exact filename. The lessons file contains 20 JSON records, one per line, including the nine preserved v1 IDs listed above.

Before distributing a release, check that the manifest identifies `rocko-gemini-dev-skills` version `2.0.0`, its inventory matches the included files, and each skill's frontmatter name and description match its manifest entry. Include the MIT license text and validate the assembled artifact with the target Agent Rocko importer. These source checks do not establish that a release has been published or that an import has succeeded; retain the actual validation receipt for those claims.

## Provenance and license

The six inherited skill topics and nine preserved lessons come from the seeded v1 pack. The seed attributes research, demonstration, and visualization concepts to Apache-2.0 Gemini DemoLab. This edition expands those topics with original prose and four additional engineering skills; no upstream implementation or media assets are bundled.

Pack license: **MIT**. Release packaging should include the repository's MIT license text.

---

## Part of the Agent Rocko Ecosystem

This skill pack is built for [**Agent Rocko**](https://github.com/aivrar/AgentRocko) — an open-source, MIT-licensed local-first multi-agent AI desktop workspace for Windows and Linux. Install any official app directly from **Apps → Discover** (`topic:agent-rocko-app`) or any official skill pack from **Work → Role Packs** (`topic:agent-rocko-skill`).

### Official MIT Rocko Apps (12 Apps)

| Project | Version | What It Does | Links |
| --- | --- | --- | --- |
| [**Agent Rocko**](https://github.com/aivrar/AgentRocko) | **Core Hub** | Local-first multi-agent AI desktop workspace (Windows & Linux), Canvas apps, Role/Skill Packs & GPU creative studios | [Website](https://agentrocko.com/) · [Wiki](https://github.com/aivrar/AgentRocko/wiki) · [Windows `.exe`](https://github.com/aivrar/AgentRocko/releases/latest) |
| [**Rocko App Manager**](https://github.com/aivrar/rocko-app-manager) | `v1.2.2` | Starter hub & visual App Builder — pin apps, wrap GitHub repos, design `rocko-app.json` blueprints | [Wiki](https://github.com/aivrar/rocko-app-manager/wiki) · [Releases](https://github.com/aivrar/rocko-app-manager/releases) |
| [**Rocko DAW**](https://github.com/aivrar/rocko-daw) | `v0.4.1` | AI-native multi-track DAW — tactile piano roll, live stereo oscilloscope & FFT, per-track FX rack, FluidSynth WAV synthesis, Overtone 48 kHz mastering & ACE-Step 1.5 | [Wiki](https://github.com/aivrar/rocko-daw/wiki) · [Releases](https://github.com/aivrar/rocko-daw/releases) |
| [**Rocko 3D Studio**](https://github.com/aivrar/rocko-3d-studio) | `v0.4.2` | 3D Asset Factory — WebGL2 Cook-Torrance PBR viewport, shared `ashen_core` rendering, opt-in installers (`TRELLIS.2`, `TripoSR`, `UniRig`, `Hunyuan3D-2`, `HY-Motion-1.0`, `nerfstudio`) & procedural meshes | [Wiki](https://github.com/aivrar/rocko-3d-studio/wiki) · [Releases](https://github.com/aivrar/rocko-3d-studio/releases) |
| [**Rocko Game Studio**](https://github.com/aivrar/rocko-game-studio) | `v0.3.3` | Co-driven 2D & 3D playable game workbench — JS engine packs (Three.js/PlayCanvas/Phaser/Rapier/Gelatin/Rigby2D), Godot 4, shared Raea MP4 render & portable HTML5 export | [Wiki](https://github.com/aivrar/rocko-game-studio/wiki) · [Releases](https://github.com/aivrar/rocko-game-studio/releases) |
| [**Rocko CAD Studio**](https://github.com/aivrar/rocko-cad-studio) | `v0.3.1` | Code-first parametric mechanical CAD & 3D printing workbench in millimeters — CNC 3D viewport, printability checks, CadQuery/OpenSCAD/FreeCAD installers & binary STL/OBJ export | [Wiki](https://github.com/aivrar/rocko-cad-studio/wiki) · [Releases](https://github.com/aivrar/rocko-cad-studio/releases) |
| [**Rocko Motion Studio**](https://github.com/aivrar/rocko-motion-studio) | `v0.3.3` | Code-first 60 FPS motion graphics, explainers & launch video workbench — shared `raea` & `ashen_core`, `openmontage`, `bloodshot`, beat-synced timeline, Brand Kits & VME handoff | [Wiki](https://github.com/aivrar/rocko-motion-studio/wiki) · [Releases](https://github.com/aivrar/rocko-motion-studio/releases) |
| [**Rocko Code IDE**](https://github.com/aivrar/rocko-code-ide) | `v0.1.2` | VS Code-inspired co-driven codebase workbench — live diffs, SHA-256 locking, local Git, diagnostics, bounded runner & Stage 2 OpenVSCode status | [Wiki](https://github.com/aivrar/rocko-code-ide/wiki) · [Releases](https://github.com/aivrar/rocko-code-ide/releases) |
| [**Rocko LoRA Studio**](https://github.com/aivrar/rocko-lora-studio) | `v0.2.1` | FLUX.2, Wan 2.2, Qwen-Image, LTX-Video, HunyuanVideo, Z-Image Turbo, Flux, Wan 2.1 & SDXL LoRA training studio wrapping `ostris/ai-toolkit` | [Wiki](https://github.com/aivrar/rocko-lora-studio/wiki) · [Releases](https://github.com/aivrar/rocko-lora-studio/releases) |
| [**Rocko Model Arena**](https://github.com/aivrar/rocko-model-arena) | `v0.1.0` | Zero-dependency blind side-by-side AI evaluation lab — shuffled cards, unique-word diff highlights, local Elo leaderboard (base 1500, K=32) & Markdown/JSON scorecards | [Wiki](https://github.com/aivrar/rocko-model-arena/wiki) · [Releases](https://github.com/aivrar/rocko-model-arena/releases) |
| [**Rocko Talking Studio**](https://github.com/aivrar/rocko-talking-studio) | `v0.3.1` | Audio-driven lip-sync & portrait expression studio — 1-click isolated `MuseTalk` & `LivePortrait` runtime installers, TTS integration & VME handoff | [Wiki](https://github.com/aivrar/rocko-talking-studio/wiki) · [Releases](https://github.com/aivrar/rocko-talking-studio/releases) |
| [**Rocko Torrent**](https://github.com/aivrar/rocko-torrent) | `v0.1.4` | BitTorrent & open-weight AI model downloader — PirateFace, NostrFace, AcademicTorrents, Internet Archive, Torznab, magnets, optional seeding & static GGUF safety scanning | [Wiki](https://github.com/aivrar/rocko-torrent/wiki) · [Releases](https://github.com/aivrar/rocko-torrent/releases) |
| [**Rocko Train Studio**](https://github.com/aivrar/rocko-train-studio) | `v0.2.3` | Full-spectrum local model & adapter trainer (LLM QLoRA, VLM, `FLUX.2`, `Wan 2.2`, `LTX-Video`, `Kokoro-82M`, `ACE-Step 1.5`, `Whisper`, embeddings & `AnyFlow`) + static GGUF safety checks | [Wiki](https://github.com/aivrar/rocko-train-studio/wiki) · [Releases](https://github.com/aivrar/rocko-train-studio/releases) |

### Official Curated MIT Skill Packs (6 Packs · `v2.0.0` · `74` Deep Skills, `140` Lessons · [`topic:agent-rocko-skill`](https://github.com/topics/agent-rocko-skill))

Install directly inside Agent Rocko via **Work → Role Packs → Discover & Import → Search GitHub (Skill Packs)**:

| Skill Pack | Version | Included Craft | Links |
| --- | --- | --- | --- |
| [**Rocko GameDev Skills**](https://github.com/aivrar/rocko-gamedev-skills) | `v2.0.0` | 24 deep skills, 40 lessons — photoreal Three.js/WebGPU, every visual style, GPU/CPU speed & compression, all engines, combat feel, procedural worlds, adaptive audio & rollback netcode | [Wiki](https://github.com/aivrar/rocko-gamedev-skills/wiki) · [Release](https://github.com/aivrar/rocko-gamedev-skills/releases/latest) |
| [**Rocko 3D Blender Skills**](https://github.com/aivrar/rocko-3d-blender-skills) | `v2.0.0` | 12 deep skills, 24 lessons — metric GLB, UV/PBR cage baking, rigging/blendshapes, watertight LODs, bpy automation, Geometry Nodes, CAD decimation & Blender MCP/Ashen handoff | [Wiki](https://github.com/aivrar/rocko-3d-blender-skills/wiki) · [Release](https://github.com/aivrar/rocko-3d-blender-skills/releases/latest) |
| [**Rocko Motion Video Skills**](https://github.com/aivrar/rocko-motion-video-skills) | `v2.0.0` | 10 deep skills, 20 lessons — damped beat-reactor envelopes, spring/easing choreography, 3D/Ashen shots, VME/FFmpeg bt709 rendering, -14 LUFS audio ducking & shortform cuts | [Wiki](https://github.com/aivrar/rocko-motion-video-skills/wiki) · [Release](https://github.com/aivrar/rocko-motion-video-skills/releases/latest) |
| [**Rocko UI Craft Skills**](https://github.com/aivrar/rocko-ui-craft-skills) | `v2.0.0` | 10 deep skills, 20 lessons — OKLCH/WCAG/APCA color systems, fluid typography, concentric surfaces/shadows/icons, purposeful motion, UX copy/tokens & zero-jank Canvas UI | [Wiki](https://github.com/aivrar/rocko-ui-craft-skills/wiki) · [Release](https://github.com/aivrar/rocko-ui-craft-skills/releases/latest) |
| **Rocko Gemini Dev Skills** *(this pack)* | `v2.0.0` | 10 deep skills, 20 lessons — context caching, multimodal verification, structured tool loops, thinking budgets, streaming retries, eval harnesses & Search/Code grounding | [Wiki](https://github.com/aivrar/rocko-gemini-dev-skills/wiki) · [Release](https://github.com/aivrar/rocko-gemini-dev-skills/releases/latest) |
| [**Rocko Game Modding Skills**](https://github.com/aivrar/rocko-game-modding-skills) | `v2.0.0` | 8 deep skills, 16 lessons — sandbox isolation, Unreal/Unity/Godot/Bethesda loaders, DDS/BC7 normals, skeleton retargeting, audio banks, digest rollback & VME showcases | [Wiki](https://github.com/aivrar/rocko-game-modding-skills/wiki) · [Release](https://github.com/aivrar/rocko-game-modding-skills/releases/latest) |

> **Explore more:** [agentrocko.com](https://agentrocko.com/) · [User Manual](https://agentrocko.com/manual/) · [All Projects](https://agentrocko.com/projects/) · [Rocko Apps Guide](https://github.com/aivrar/AgentRocko/wiki/Rocko-Apps) · [Role & Skill Packs Guide](https://github.com/aivrar/AgentRocko/wiki/Role-and-Skill-Packs)

## License

MIT — see [LICENSE](LICENSE).
