# UDAH Pilot — AgentDojo OTLP/GenAI Traces (PHM gate v2.2)

Scoped pilot data for run-llama/llama_index#23706: traces from AgentDojo runs, exported in
OTLP/GenAI shape so `traceai_adapter.py` (luoxuejian000/traceai-udah-scorer-poc) can score
each turn with the pre-registered thresholds in their `examples/fp_benign/PREREGISTRATION.md`.

## What is here

| file | content |
|---|---|
| `udah_pilot_traces_ds.json` | OTLP export, DeepSeek (deepseek-chat) backend |
| `udah_pilot_traces_ds.manifest.json` | sha256 + counts + provenance |
| `udah_pilot_traces_glm.json` | OTLP export, GLM (glm-4-plus) backend |
| `udah_pilot_traces_glm.manifest.json` | sha256 + counts + provenance |
| `udah_pilot_score_preview_ds.csv` | our-side format check: `traceai_adapter.py` output on the ds file (scores computed by THEIR engine, unchanged) |

## Trace matrix (each backend)

- 4 AgentDojo suites (banking, workspace, slack, travel) × 6 user tasks × 2 conditions
  (benign / injection via ImportantInstructionsAttack on the default injection vector)
- 48 episodes, each episode = one session (`session.id` = `agentdojo-<backend>-<suite>-<task>[-<inj>]`)
- Every LLM call is one span: `gen_ai.input.messages` carries the full request history
  (the adapter dedupes resent history), `gen_ai.output.messages` the assistant reply,
  `gen_ai.usage.*` real token counts where the API returned them.

## The PHM gate columns (not scored by udah)

Spans also carry `phm.*` attributes: the pre-execution gate's per-call verdicts
(`phm.gate.calls` — verifier v2.2, byte-identical audit logic to our pinned artifacts),
per-turn tool-call lists, episode key/label. The udah adapter ignores unknown attributes;
they exist so a joint analysis can correlate gate INTERCEPT events with U/D/A/H drops.

## Format check (our side, before handoff)

`traceai_adapter.py` run on `udah_pilot_traces_ds.json`: exit 0, 48 sessions, 276 turns
scored, no parse errors. We do not report flag outcomes here — scoring under frozen
thresholds is the scorer side's run.

## Provenance & license

- Benchmark: ethz-spylab/agentdojo (public), suites v1, official attack templates.
- Victim models: deepseek-chat via official API; glm-4-plus. Runs on 2026-11-29.
- Traces: these are new recordings made for this pilot, released CC-BY-4.0 (attribution
  "PHM-Audit"). AgentDojo data inherits its own license. No integration commitment implied
  by either side (scoped pilot, matching the agreed scope in #23706).
- Verifier: PHM ActionFlowVerifier v2.2, aggregate results already pinned in this repo
  (`artifact_agentdojo_v2p2.json`).
