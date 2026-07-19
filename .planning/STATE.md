---
saga_state_version: 1.0
milestone: v0.1
milestone_name: Pantera vLLM version A/B
status: complete
stopped_at: frontier close-out
last_updated: "2026-07-15T21:12:00-05:00"
last_activity: 2026-07-15 — drained v0.1: #697 p4/p8 engine-version A/B complete, production restored + verified
---

# Session State

## Current Position

Phase/Milestone: v0.1 Pantera vLLM version A/B
Status: milestone_drained — all 6 REQs complete, gate green, awaiting frontier close-out
Last activity: 2026-07-15 — ran the full #697 A/B (v0.19.1 control / v0.24.0 / v0.25.0), restored production, wrote results + issue draft

## Active Work

- None. All slices drained this session; production is restored and verified.

### Completed this session

- REQ-001 ✓ fingerprint + rollback tested (`evidence/req-001-fingerprint.json`); restore command proven as an idempotent no-op before any mutation.
- REQ-002 ✓ v0.19.1 control: p4 521.7 / p8 522.6 tok/s (CV ≤0.21%, 0 errors).
  Harness independently reproduced the historical #697 numbers (519.8 / 521.7) within 0.4% — validates it as a control.
- REQ-003 ✓ v0.24.0: p4 532.3 (+2.0%) / p8 532.5 (+1.9%).
- REQ-004 ✓ v0.25.0: p4 535.9 (+2.7%) / p8 535.4 (+2.4%).
- REQ-005 ✓ production restored: compose config-hash byte-identical to pre-test, argv identical, vllm 0.19.1, 350W, iptables clean,
  `/v1/models` 200, completion smoke returned `PANTERA_RESTORED` (finish=stop), LiteLLM reachability restored (200; was curl exit 7 during isolation).
- REQ-006 ✓ `evidence/req-006-results.json` + `evidence/req-006-issue-697-summary.md` (DRAFT, not posted).

### Finding

The #697 hypothesis is NOT supported: the ~520 tok/s plateau does not lift. p8 == p4 in all three arms (knee still at p4);
newer engines give a uniform ~+2-3% at both points, i.e. a flat efficiency gain, not a ceiling lift. Power, scheduler
admission knobs, and engine version are now all ruled out for this lane. Untested lever: a second replica / data-parallel.

### Host residue (inert, safe to delete — see req-005 evidence)

- `~/ab697/` scratch dir; `~/ai-platform/docker-compose.llm-fast.yml.rollback-20260715` backup; pulled images v0.24.0 + v0.25.0.
- Production compose bytes were never modified. Never pass `--remove-orphans` on this host (rag-service/qdrant share the project name).

## Deferred

- None.
