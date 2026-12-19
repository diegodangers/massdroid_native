# T3 Code cross-model delegation

## Check the model before substantive work

Honor the user's choice of model, settings and checkout. Otherwise, use the [routing table](model-routing.md#tasks-and-starting-effort) for the main deliverable and any specialized subtasks. Reassess when the deliverable changes.

- **Existing thread.** For routine edits, short follow-ups or uncertain choices, keep the model that has the context. If another model is clearly more suitable and the active harness permits delegation, delegate the work. If you need separate authorization, explain which model you recommend and why.
- **New thread.** Only start a new thread at the user's request. Check the provider, model and options against the live catalog. Specify each value explicitly.
- **Unavailable route.** Report the missing provider, model, setting or delegation path. Use only a fallback the user has approved. Continue any independent work that can proceed in the current thread.

Prefer Gemini for UI design and implementation. Prefer GPT for screenshot capture, visual inspection and GUI operation under the user's higher GPT usage allowance. A request to diagnose a playback failure belongs on the diagnosis route even if the report includes a screenshot.

## Delegation workflow

1. Follow the active harness's rules for native delegation and T3 `delegate_task`. Before the first T3 delegation or when validating a user-requested new thread, call `orchestrator_capabilities`. Reuse the result in this thread unless the harness calls for a refresh. Routine in-thread work and native delegation need no T3 catalog call.
2. Check that the provider can run the task and that the model supports the selected options. For `delegate_task`, set `target.providerInstanceId`, `target.model` and [provider-specific options](model-routing.md#apply-the-route) in `target.options`. Keep `task`, `mode` and `isolation` at the top level.
3. Write a self-contained brief. T3 delegates start without the parent conversation. Include the objective, relevant evidence, file paths, commands, allowed edits, workspace and external action limits, and expected result. A child must do its own work unless the user explicitly requests nested delegation and the harness permits it.
4. Use `shared` for reviews, log triage and captures that need the current workspace. Use `worktree` for a separate checkout. The parent verifies the result and answers the user.

## Screenshot and artifact handoff

T3 delegates return text summaries. For a shared visual check, ask the child to save the capture in a location that Git ignores. An example is `.artifacts/screen-<timestamp>.png`. Do not commit the capture. Ask for the exact path and observed behavior, including any clipping, missing focus indicators, contrast issues or error dialogs.

## Model and usage limits

Use the model IDs in the routing table. Do not substitute an older model just because it still appears in the catalog. Do not route work to `claude-fable-5-2`. The catalog lists it under `claudeAgent`, but this account has no API credits for it.

For Codex, set `serviceTier` to `default`. Specify the listed `reasoningEffort` to prevent a delegate from inheriting a higher setting.

For [Blender work](https://github.com/diegodangers/steering-files/blob/HEAD/blender/AGENTS.md#choose-reasoning-effort), start at `xhigh` unless a more specific task applies. Use `ultra` for engineering-accurate Blender models and [CARLA asset generation and substantial revisions](https://github.com/diegodangers/steering-files/blob/HEAD/carla-models/AGENTS.md). Reserve `ultra` on other tasks, `persistent` effort and `priority` service for explicit user requests.

## Gemini text-to-speech

For narration, call the Gemini API directly. Before you call the API, read [gemini-tts.md](gemini-tts.md). It covers the API key, model IDs and rate limits.

## Supporting documents

- [model-routing.md](model-routing.md) covers task defaults, evidence to return, effort settings and example targets.
- [gemini-tts.md](gemini-tts.md) covers narration through the Gemini API, key handling, model IDs and rate limits.
- For technical documentation, use the [technical writing policy](../technical-writing/AGENTS.md).
