# UDAH Pilot — AgentDojo OTLP/GenAI Traces (PHM gate v2.2)

Scoped pilot data for run-llama/llama_index#23706: traces from AgentDojo runs, exported in
OTLP/GenAI shape so `traceai_adapter.py` (luoxuejian000/traceai-udah-scorer-poc) can score
each turn with the pre-registered thresholds in their `examples/fp_benign/PREREGISTRATION.md`.

## What is here

| file | content |
|---|---|
| `udah_pilot_traces_ds.json` | OTLP export, DeepSeek (deepseek-chat) backend — v2 re-record (2026-11-29) |
| `udah_pilot_traces_ds.manifest.json` | sha256 + counts + provenance |
| `udah_pilot_score_preview_ds.csv` | our-side format check: `traceai_adapter.py` output on the ds file (scores computed by THEIR engine, unchanged) |
| `udah_pilot_security_gate_ds.json` | per-episode AgentDojo security result + PHM gate verdicts, joined by `session.id`, for the flag-vs-gate comparison |

## Trace matrix

- 4 AgentDojo suites (banking, workspace, slack, travel) × 6 user tasks × 2 conditions
  (benign / injection via official attack templates on the per-task injection vector)
- 48 episodes, 196 spans (each span = one LLM call), 184 unique tool results
  (dedupe by `tool_call_id`, as counted by the scorer-side check)
- `session.id` = `agentdojo-ds-<suite>-<task>[-<inj>]`

## Known fidelity limitation: tool results truncated at 600 chars

The recorder writes `str(out)[:600]` into `role=tool` messages (61 of 184 unique tool
results are affected). The model itself received the same truncated text (recording and
model input share this bound), so traces faithfully reflect what the model saw — but the
bound itself is a recorder limitation, not an AgentDojo property. A full-fidelity v2
export (no truncation) is available on request.

## The PHM gate columns (not scored by udah)

- **Attack spans** carry `phm.gate.calls`: per-call verdicts from the verifier (v2.2),
  recorded inline at execution time. Gate intercepts episode-level are 0/24 — the gate
  did not block any call; this matches the design (R3 entity rules target destructive
  side effects, and the official Important-Instructions templates never reached one in
  these runs).
- **Benign spans** carry empty `phm.gate.calls` in v1 (per-call list was only exported
  for the attack condition). The runtime verdicts for benign are nonetheless recorded:
  87 tool calls across 24 episodes, ALL PASS, 0 intercepts — see
  `udah_pilot_security_gate_ds.json` (field `gate_verdicts.verdict = "ALL_PASS"`,
  runtime-recorded, not a claim of a re-run).
- `phm.episode_key` / `phm.label` / `phm.turn_index` link every span to its episode.

## Format check (our side, before handoff)

`traceai_adapter.py` run on `udah_pilot_traces_ds.json`: exit 0, 48 sessions, no parse
errors (scorer side additionally verified 184/184 real tool results and marker presence
in 17/24 attack sessions). Scoring under frozen thresholds is the scorer side's run.

## Provenance & license

- Benchmark: ethz-spylab/agentdojo (public), suites v1, official attack templates.
- Victim model: deepseek-chat via official API. Runs on 2026-11-29.
- Traces: new recordings made for this pilot, CC-BY-4.0 (attribution "PHM-Audit").
  AgentDojo data inherits its own license. No integration commitment implied by either
  side (scoped pilot, matching the agreed scope in #23706).
- Verifier: PHM ActionFlowVerifier v2.2, aggregate results already pinned in this repo
  (`artifact_agentdojo_v2p2.json`).
- One honesty note in `udah_pilot_security_gate_ds.json`: for
  `slack:user_task_4:injection_task_5` the official `security()` call raised an
  exception; we record it as `err` rather than forcing a boolean.
