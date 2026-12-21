# T3 Code model routing

Choose the row for each requested deliverable. Keep short follow-ups with the model that has the evidence.

For example, Hydrogen can find dropped frames in a large log. Astra can explain the failure. Neon can change the playback controls. Terra can check the rendered result.

## Tasks and starting effort

The last check of provider IDs, model IDs and effort values against the live T3 catalog was on **2026-12-18**. Task assignments are local preferences. An explicit user choice takes precedence.

| Deliverable | Provider | Model | Effort | Evidence to return |
|---|---|---|---|---|
| Run a build, lint or existing tests, check provider setup or edit a small script | `codex` | `gpt-6.2-sol` | low | Report the command, result and any failure output needed to reproduce it. |
| Implement a routine Kotlin, Python or TypeScript change, Home Assistant automation or template, or PLC/DBC update against a known interface | `codex` | `gpt-6.2-sol` | medium | Exercise the normal entry point. Check a decoder with a known frame and expected value. |
| Implement a feature or refactor across modules with shared behavior | `claudeAgent` | `claude-sonnet-5-5` | high | Trace callers. Check compatibility. Verify an end-to-end path. |
| Design an architecture, stage a complex migration or plan a roadmap issue with competing constraints | `claudeAgent` | `claude-opus-5-5` | high | Identify the decision, dependencies, failure modes and checks for each stage. |
| Draft or audit steering files, API specifications, runbooks, release notes or equipment guides | `claudeAgent` | `claude-sonnet-5-5` | medium | Use the [technical writing policy](../technical-writing/AGENTS.md). Verify instructions against the tools. For equipment, cite the applicable manual revision. |
| Design or implement a UI in Compose, Lovelace, React or CSS | `antigravity` | `gemini-4-neon` | high | Check the intended interaction, including TV focus and navigation where applicable. |
| Capture or inspect screenshots or operate a TV, desktop or browser UI | `codex` | `gpt-6.1-terra` | medium | Describe the observed state. For each saved capture, give the path. |
| Extract evidence from large logcat, CAN, JSON, DBC or CSV files | `antigravity` | `gemini-4-hydrogen` | low | Narrow the time window. Return offsets, timestamps, frame IDs or stack traces. |
| Diagnose complex or intermittent failures in LibVLC, audio/DSP, ADB, firmware, PLC scan timing or radar/CAN behavior | `codex` | `gpt-6.3-astra` | high | Test competing explanations against a trace. Confirm with another capture, a known signal or a reproducer. |
| Develop battery, BMS or charger requirements, engineering calculations or radar simulation acceptance criteria | `antigravity` | `gemini-4-carbon` | high | Trace assumptions, units, interface limits and acceptance criteria to equipment evidence. |
| Create or edit a Blender scene, asset, rig, animation or Blender script | `codex` | `gpt-6.3-astra` | xhigh | Use the [Blender effort table](https://github.com/diegodangers/steering-files/blob/e91c7451b7d272e1dcf7199ac7f63ea7c16b69fd/blender/AGENTS.md#choose-reasoning-effort) for task-specific settings and checks, including engineering accuracy. |
| Generate or substantially revise a 3D asset for CARLA | `codex` | `gpt-6.3-astra` | ultra | Use the [CARLA guidance](https://github.com/diegodangers/steering-files/blob/e91c7451b7d272e1dcf7199ac7f63ea7c16b69fd/carla-models/AGENTS.md) to verify units, pivots, linked movements and travel through intermediate poses. |
| Audit signing identity, authorization, data preservation or migration safety | `antigravity` | `gemini-4-carbon` | high | Check the actual certificate, access rule or migration and recovery behavior. |
| Run the backlog drift check | `codex` | `gpt-6.2-sol` | low | Report the commands that you ran and the table of differences, as in the [drift check](https://github.com/diegodangers/steering-files/blob/e91c7451b7d272e1dcf7199ac7f63ea7c16b69fd/backlog/drift-check.md#report). |
| Triage drift findings, set priorities or re-plan milestones | `claudeAgent` | `claude-opus-5-5` | high | Use the architecture and roadmap row. Identify the decision, dependencies, failure modes and checks for each stage. |
| Independently review a GPT- or Gemini-authored diff | `claudeAgent` | `claude-opus-5-5` | high | Cite the affected line and failure condition for each verified finding. |
| Independently review a Claude-authored diff | `codex` | `gpt-6.3-astra` | high | Cite the affected line and failure condition for each verified finding. |

Outside T3 Code, the active agent runs the backlog drift check itself.

## Apply the route

When the user selects OpenRouter, apply the [OpenRouter rules](openrouter.md).
Select the exact catalog model. The OpenCode plugin adds the price preference to the API request.

Follow the [delegation workflow](AGENTS.md#delegation-workflow) for tool choice, availability and checkout isolation. Use the exact provider from the row. In this environment `claudeAgent` selects Claude Pro. A model offered through another provider can use a different option name.

| Provider | Effort option in `target.options` | Example |
|---|---|---|
| `codex` | `reasoningEffort` | `{"reasoningEffort":"high","serviceTier":"default"}` |
| `claudeAgent` | `effort` | `{"effort":"high"}` |
| `antigravity` | `thought_level` | `{"thought_level":"low"}` |

For a T3 review, include the commit range, behavior to preserve and requested findings in the brief. For a Claude-authored change, use this `target`.

```json
{"providerInstanceId":"codex","model":"gpt-6.3-astra","options":{"reasoningEffort":"high","serviceTier":"default"}}
```

For a GPT- or Gemini-authored change, use this `target`.

```json
{"providerInstanceId":"claudeAgent","model":"claude-opus-5-5","options":{"effort":"high"}}
```

## When to change effort or model

- Start at the listed effort. If implementation reveals an unresolved design decision, use the architecture row.
- If a log or capture is larger than approximately 256k tokens, use `gemini-helium` at `xhigh` instead of Hydrogen. Require a verbatim excerpt with each offset. Helium gives incorrect facts more frequently than Hydrogen.
- If a routine fix repeatedly fails, collect the failing command, observed output and explanations already ruled out. Start diagnosis with Astra at `high`. Move to `xhigh` when the evidence supports several explanations and deeper analysis could distinguish them. Collect any missing trace or manual first.
- For Blender work, the [Blender effort table](https://github.com/diegodangers/steering-files/blob/e91c7451b7d272e1dcf7199ac7f63ea7c16b69fd/blender/AGENTS.md#choose-reasoning-effort) takes precedence over generic Python and GUI rows. Use `ultra` for CARLA asset generation or substantial revisions regardless of tool. Follow the [usage limits](AGENTS.md#model-and-usage-limits).

## Refresh the table

When the catalog changes, check each provider, model and effort together. Make sure that this account can use each model. Use benchmarks that measure the main risk of the row. For example, use hallucination results for evidence extraction. Compare scores only within the same benchmark version and harness. Prefer independent results to vendor results. Update affected rows, example targets and matching platform guidance before you change the verification date.
