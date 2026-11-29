# T3 Code — Model routing and delegation reference

Detailed reference for choosing primary models, setting thinking/reasoning levels, and delegating subtasks across providers in T3 Code.

> **Dated reference (November 2026):** Model slugs and option IDs reflect the active `codex` and `antigravity` catalogs as of 2026-11-28. Always verify live availability with `orchestrator_capabilities` once per thread.

## 1. Option keys by provider

Providers use different option IDs for thinking depth. Always match the provider's schema:

| Provider (`providerInstanceId`) | Option key | Supported values | Default | Notes |
|---|---|---|---|---|
| `codex` | `reasoningEffort` | `low`, `medium`, `high`, `xhigh`, `max`, `ultra` | `low` (GPT-6.2/6.1) or `medium` (GPT-6-Luna) | `ultra` enables automatic delegation and burns quota fast; avoid unless explicitly requested. |
| `antigravity` | `thought_level` | `low`, `medium`, `high` (`xhigh` on Neon & Hydrogen only) | `high` (Gemini 4) or `medium` (Flash, Claude 5.5) | Orchestrator models manage depth automatically and take no `thought_level`. |

## 2. Primary model selection (for the parent thread)

| Workload | Recommended model | Thinking / Reasoning | Why |
|---|---|---|---|
| Everyday coding (Kotlin/Compose, Python, TypeScript, HA) | `gemini-4-neon` (`antigravity`) or `gpt-6.2-sol` (`codex`) | `high` (Neon) / `medium` (Sol) | Best balance of speed, context (1M / 500K), and coding accuracy. |
| Hard bugs, native/LibVLC crashes, hardware/ADB debugging | `gpt-6.2-astra` (`codex`) | `high` → `xhigh` (`max` if stuck) | Strongest deep debugging; strictly supersedes previous-gen `gpt-6-astra`. |
| Multi-file feature sprints & roadmap issues | `gemini-pro-orchestrator-neon` (`antigravity`) | Auto | Neon plans cross-file architecture while delegating routine edits to a fast executor. |
| Architecture, security/signing audits, math/DSP | `gemini-4-carbon` (`antigravity`) | `high` | Deepest long-horizon planning and security rigor across a 1M window. |
| Docs, steering files, API specs, structured plans | `gemini-4-argon` (`antigravity`) | `medium` | Concise frontier reasoning with lower latency and verbosity than Carbon. |
| Rapid test/lint/build loops & small scripts | `gemini-4-hydrogen` (`antigravity`) | `low` → `medium` | Fast execution engine for tight iteration cycles. |
| Frontend, Compose styling, CSS/React/Lovelace polish | `claude-sonnet-5-5` (`antigravity`) | `medium` | Clean UI craft and low-bloat edits without enabling standalone Claude Code. |
| Visual/screenshot debugging & browser/Selenium automation | `gpt-6.1-terra` (`codex`) | `medium` | Purpose-built for visual understanding and computer use (500K ctx). |
| Massive log/JSON/DBC scanning | `gemini-3.8-flash` (`antigravity`) or `gpt-6-luna` (`codex`) | `low` → `medium` | Ultra-fast triage that preserves flagship quota and parent context. |

## 3. Delegation patterns and examples

### Pattern A — Capture and inspect an Android TV screenshot
Use when working in a non-vision or heavy-coding session and you need to verify what is actually rendered on the TV (or in a web preview):

- **Target:** `{"providerInstanceId": "codex", "model": "gpt-6.1-terra", "options": {"reasoningEffort": "medium"}}`
- **Isolation:** `"shared"`
- **Mode:** `"wait"` (when the next edit depends on the visual check) or `"async"`
- **Task checklist to include:**
  1. Exact capture command (e.g. `adb -s <SERIAL> exec-out screencap -p > .artifacts/tv-screen.png`) or preview URL/tab.
  2. What to inspect (e.g., D-pad focus highlight visibility, text clipping, overlap, safe-area margins).
  3. Instruction to return the saved `.png` path plus a bullet list of defects with approximate screen regions.

### Pattern B — Triage raw `adb logcat` or large data files
Use before pasting thousands of lines of logs, J1939 JSON, or CAN traces into a flagship thread:

- **Target:** `{"providerInstanceId": "antigravity", "model": "gemini-3.8-flash", "options": {"thought_level": "low"}}`
- **Isolation:** `"shared"`
- **Task checklist:** Path to log/data file, target package ID or error window, and request for exact crash stack traces, timestamps, and top repeated errors (max ~40 lines).

### Pattern C — Independent cross-lab code review
Use before merging risky PRs or publishing signed TV builds:

- If **GPT or Gemini** wrote the diff → delegate review to `antigravity` / `claude-opus-5-5` (`{"thought_level": "high"}`).
- If **Claude** wrote the diff → delegate review to `codex` / `gpt-6.2-astra` (`{"reasoningEffort": "high"}`).
- For **security, signing, auth/RLS, or migration** diffs → delegate audit to `antigravity` / `gemini-4-carbon` (`{"thought_level": "high"}`).
- **Task checklist:** Exact git diff command or commit range, non-negotiable invariants (e.g., preserve signing cert/app data, Back-button priority, server-side auth enforcement), and request for defect-first findings with file:line references.

### Pattern D — Escalate a brick-wall bug
If a daily driver (`gpt-6.2-sol`, `gemini-4-neon`, `gemini-4-hydrogen`) fails twice on the same root cause:

- Delegate read-only root-cause diagnosis to `codex` / `gpt-6.2-astra` (`{"reasoningEffort": "high"}`, escalating to `"xhigh"` only if needed) with the failing command, observed error, and hypotheses already ruled out.
- Apply the fix yourself in the parent thread once the root cause is confirmed.

## 4. Models to avoid delegating to

- **Previous-gen / Legacy Codex:** `gpt-6-astra`, `gpt-6.1-sol`, `gpt-6-sol`, `gpt-5.6-sol`, `gpt-5.6-terra`, `gpt-5.6-luna`.
- **Retiring Antigravity:** `gpt-oss-120b-medium`.
