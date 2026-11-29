# T3 Code cross-model delegation

Use these rules when running inside T3 Code with `delegate_task` available. They let a primary agent delegate specialized subtasks—such as capturing and inspecting a TV screenshot, triaging huge logs, debugging stubborn native issues, or running an independent cross-lab PR review—to the best model for that step.

## Core workflow

1. Call `orchestrator_capabilities` once per thread before the first `delegate_task` call to verify which providers (`codex`, `antigravity`) and models are active.
2. Pick the narrowest matching row in the routing table below and pass exact `providerInstanceId`, `model`, and `options` keys (note: Codex uses `reasoningEffort`; Antigravity uses `thought_level`).
3. Make every `task` prompt self-contained: delegated children start with **no parent conversation history**, so include exact file paths, commands, constraints, and the exact output format you want back.

## Task-to-model routing table

| Subtask | `providerInstanceId` | `model` | `options` | `isolation` |
|---|---|---|---|---|
| Screenshot capture + visual/UI inspection (TV screen via ADB, browser preview, Selenium/DOM checks) | `codex` | `gpt-6.1-terra` | `{"reasoningEffort":"medium"}` | `shared` |
| Raw `adb logcat`, large JSON/DBC/CSV/trace triage (keeps parent context clean) | `antigravity` | `gemini-3.8-flash` | `{"thought_level":"low"}` | `shared` |
| Stubborn native, LibVLC, audio/visualizer FPS, timing, firmware, or protocol root-cause debugging | `codex` | `gpt-6.2-astra` | `{"reasoningEffort":"high"}` | `shared` |
| Cross-lab PR / diff review for code written by GPT or Gemini | `antigravity` | `claude-opus-5-5` | `{"thought_level":"high"}` | `shared` |
| Cross-lab PR / diff review for code written by Claude | `codex` | `gpt-6.2-astra` | `{"reasoningEffort":"high"}` | `shared` |
| Security, keystore/signing, auth/RBAC, or high-risk migration audit | `antigravity` | `gemini-4-carbon` | `{"thought_level":"high"}` | `shared` |
| UI / Jetpack Compose / CSS styling pass | `antigravity` | `claude-sonnet-5-5` | `{"thought_level":"medium"}` | `shared` |

## Screenshot and artifact handoff

Delegated child results return as text summaries, not inline image attachments. When delegating a screenshot or visual check:
- Use `isolation: "shared"` so both parent and child see the same workspace.
- Instruct the child to save the capture under `.artifacts/` (or another gitignored path, e.g. `.artifacts/screen-<timestamp>.png`) and never commit it.
- Ask the child to return **both** the exact saved file path and concise visual findings (layout clipping, focus rings, contrast, error dialogs) so the parent can act immediately or inspect the file itself if needed.

## Guardrails

- **Do not over-delegate.** Handle small edits, single-file checks, and routine shell commands yourself. Spawning a child thread adds latency and drops conversation context.
- **No nested delegation.** A delegated child must complete its assigned task directly and must not spawn further subagents unless explicitly requested by the user.
- **Use `isolation: "worktree"` only for independent parallel code branches.** Keep `isolation: "shared"` for read-only reviews, screenshot pulls, and log triage.
- **Avoid legacy and quota-heavy defaults.** Do not target `gpt-6-astra`, `gpt-6.1-sol`, `gpt-6-sol`, `gpt-5.6-*`, or `gpt-oss-120b-medium`. Do not set Codex `reasoningEffort: "ultra"` or `serviceTier: "priority"` on delegated tasks unless the user explicitly asks.
- **Fail gracefully outside T3 Code.** If `delegate_task` is absent or the target provider/model is disabled, complete the step directly instead of failing or switching providers unasked.

## Supporting documents

- [model-routing.md](model-routing.md) — Detailed rationale, escalation ladders, thinking-level guidelines, and example `delegate_task` payloads.
