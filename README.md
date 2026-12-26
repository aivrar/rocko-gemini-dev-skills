# Rocko Gemini Dev Skills

> Official MIT Skill Pack (`v1.1.0`) for [**Agent Rocko**](https://github.com/aivrar/AgentRocko) (`topic:agent-rocko-skill`).

Multimodal media verification, strict structured tool calling, and grounded long-context retrieval workflows for Gemini development.

- **Wiki & Reference:** [GitHub Wiki](https://github.com/aivrar/rocko-gemini-dev-skills/wiki)
- **Releases & Checksums:** [Latest Release (`v1.1.0`)](https://github.com/aivrar/rocko-gemini-dev-skills/releases/latest)
- **Companion Rocko Apps:** [Rocko Code IDE](https://github.com/aivrar/rocko-code-ide) · [Rocko Train Studio](https://github.com/aivrar/rocko-train-studio) · [Rocko App Manager](https://github.com/aivrar/rocko-app-manager)
- **Catalog:** [All Official Skill Packs](https://github.com/topics/agent-rocko-skill) · [Agent Rocko Ecosystem](https://agentrocko.com/projects/)

## Included Skills (6 Skills · 9 Curated Lessons)

| Skill | Purpose | File |
| --- | --- | --- |
| `long-context-caching-and-grounding` | Organize large documents and codebases for reliable Gemini grounding using bounded slices, stable prefixes, and exact citations. | [`skills/long-context-caching-and-grounding.md`](skills/long-context-caching-and-grounding.md) |
| `multimodal-media-verification` | Verify images, audio, and video outputs systematically using targeted frame sampling, transcript alignment, and resolution scaling. | [`skills/multimodal-media-verification.md`](skills/multimodal-media-verification.md) |
| `structured-tool-calling-hygiene` | Design strict JSON tool schemas, validate arguments cleanly, keep responses bounded, and handle retries deterministically. | [`skills/structured-tool-calling-hygiene.md`](skills/structured-tool-calling-hygiene.md) |
| `gemini-deep-research-workflow` | Plan bounded research, track source evidence, reconcile conflicting claims, and deliver a cited synthesis. | [`skills/gemini-deep-research-workflow.md`](skills/gemini-deep-research-workflow.md) |
| `gemini-interactive-demo-craft` | Build focused interactive demonstrations with explicit state, bounded inputs, accessible controls, and verified outcomes. | [`skills/gemini-interactive-demo-craft.md`](skills/gemini-interactive-demo-craft.md) |
| `research-visuals-and-diagrams` | Translate research evidence into legible diagrams and charts with traceable data, honest scales, and accessible alternatives. | [`skills/research-visuals-and-diagrams.md`](skills/research-visuals-and-diagrams.md) |

## Curated Lessons

- `item-gem-01-schema-strictness` — Enforce strict tool schemas and explicit arguments
- `item-gem-02-multimodal-qa` — Verify visual and audio tracks together
- `item-gem-03-bounded-context` — Retrieve minimal relevant context slices
- `item-gem-04-structured-grounding` — Separate observed receipts from inference
- `item-gem-05-deterministic-retries` — Validate structured outputs before side effects
- `item-gem-06-evidence-ledger` — Keep a claim-level evidence ledger
- `item-gem-07-research-stopping-rule` — Bound research with explicit stopping criteria
- `item-gem-08-demo-state-contract` — Make interactive demos reproducible
- `item-gem-09-evidence-first-visuals` — Ground visuals before polishing them

## Provenance

The added research and demonstration guidance adapts concepts attributed to Apache-2.0 Gemini DemoLab in the project brief. The instructions are original prose; no upstream code or assets are bundled.

## Install in Agent Rocko

1. Open **Work → Role Packs** inside [Agent Rocko](https://github.com/aivrar/AgentRocko).
2. Search `topic:agent-rocko-skill` or paste `https://github.com/aivrar/rocko-gemini-dev-skills` into **Import from GitHub**.
3. Review the preflight diff and secret scan, then approve installation.
4. Skills stage inert into the target role's **Value Check Skill Inbox** and lessons merge non-destructively.

Offline install: download `rocko-gemini-dev-skills-v1.1.0.rocko-role.zip` and `SHA256SUMS.txt` from [GitHub Releases](https://github.com/aivrar/rocko-gemini-dev-skills/releases/latest) and import the verified ZIP.

## License

MIT — see [`LICENSE`](LICENSE).
