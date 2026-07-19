---
saga_state_version: 1.0
milestone: v0.1
milestone_name: MTP prefix-cache mitigation validation
status: complete
stopped_at: operator decision after completed validation
last_updated: "2026-07-15T21:17:07-05:00"
last_activity: 2026-07-15 — completed all six requirements; restored and verified baseline; frontier auditor returned no usable output
---

# Session State

## Current Position

Phase/Milestone: v0.1 MTP prefix-cache mitigation validation
Status: milestone_drained — all six requirements complete and local gate green; operator decision remains on retaining prefix caching
Last activity: 2026-07-15 — completed both arms, restored and verified the baseline, and generated the issue-ready evidence

## Active Work

### DONE: REQ-001 runtime fingerprint + tested rollback (2026-07-15) — inspect-only, gate green

- Evidence: `.planning/evidence/req-001-fingerprint.json`.
- Live deep lane confirmed on the EXACT vulnerable pair: `Qwen3_5MTP` hybrid (per-layer `linear_attn` → GDN) + MTP n=3 + `--enable-prefix-caching`, vLLM v0.25.0 (digest `sha256:fc56161e…`), TP=2, fp8 KV, qwen3_xml parser, froggeric template.
- vLLM warns on this pair itself at boot: "Mamba cache mode is set to 'align' … when prefix caching is enabled" + "support for Mamba layers is experimental."
- Rig delta vs club-3090 reference: NVLink IS present here (4 links/GPU, custom all-reduce enabled). Reference rig is PCIe-only.
- Live == durable functionally (comment drift only); durable matches git HEAD.
- Rollback TESTED: backup `docker-compose.llm-deep.yml.bak-20260716T013659Z-pre-prefixcache-verify` (sha256 matches live), restore verified byte-identical via `cmp`.

### DONE: REQ-002 deterministic probe + poisoning workload harness (2026-07-15) — repo-only, gate green

- Evidence: `.planning/evidence/req-002-harness.json`. Harness: `harness/prefix_cache_probe.py` v1.0.0.
- Held prefix = fixed system turn + 3 fixed tool schemas, replayed verbatim; `request_hash` = sha256 of canonical body proves byte-identity across arms.
- Smoke-validated both paths against live: probe emits+parses a native streaming tool call (PASS); chained agent chains 2 tool calls over 3 turns then stops.
- Includes a start-nonce control (defeats the prefix cache) — #710's fingerprint discriminator.
- Sampling greedy (temp=0, seed fixed) and IDENTICAL in both arms; MTP retained in both arms as a control.

### DONE: REQ-003 prefix-cache-ON arm (current production config) — live-mutation, gate green

- Plan: restart `vllm-27b` UNCHANGED (prefix caching still ON) to get a genuinely fresh cache → 6 fresh held-prefix probes → 3 chained-agent runs → 6 byte-identical post probes → 2 start-nonce control probes.
- Touches: live `vllm-27b` on host ai. NO config edit in this slice — restart only, so the compose stays byte-identical to the tested backup.
- Rollback: none needed (config unchanged); if the container fails to come back, restore per REQ-001's tested path.
- Retro control: the restart clears the cache and is PART of the protocol, not evidence of a fix.
- Evidence: `.planning/evidence/req-003-arm-prefix-cache-on.json` (+ `req-003-attempt1-INVALID-no-cache-hits.json`, preserved).
- RESULT: **COULD NOT REPRODUCE #710.** 6/6 fresh -> 6/6 post; intensified 8x concurrent chained-agent attempt also 6/6. 11 agent runs total, 12/12 post probes pass.
- Prefix-cache path PROVEN exercised: 1,244,800 hit tokens this arm, hit rate 0.79. MTP n=3 active. Probe byte-identical (same request_hash fresh vs post).
- Attempt 1 DISCARDED: harness v1.0.0's 2065-token prefix = 1 full block -> 0 cache hits ever. Fixed in v1.1.0 (26,744 tok = 16 blocks); harness now scrapes /metrics and marks any zero-hit run `result_is_meaningful: false`.
- Config unchanged all through this arm (sha256 758bffc8... before and after both restarts).

### DONE: REQ-004 prefix-cache-OFF arm — live-mutation, gate green

- Plan: edit ONLY the prefix-caching flag on live (`--enable-prefix-caching` -> `--no-enable-prefix-caching`), RETAIN MTP n=3 and every parser/template/model/sampling control, restart, run the IDENTICAL protocol (6 fresh -> 3 chained agents -> 6 post + nonce control).
- Touches: live `~/ai-platform/docker-compose.llm-deep.yml` + `vllm-27b` restart. Rollback = REQ-001's tested backup restore.
- Gate: `docker inspect` argv shows the flag flipped and MTP/parser/template/sampling byte-identical to arm A; metrics must show prefix-cache hits ~0 (that is the POINT of this arm, not a defect).
- Evidence: `.planning/evidence/req-004-arm-prefix-cache-off.json`. RESULT: 6/6 fresh -> 6/6 post, no corruption. 0 cache hits = CONFIRMING (caching off), not a defect.
- Sole variable verified: exactly one functional compose line changed; MTP/parser/template/reasoning/KV/TP/sampling byte-identical; probe request_hash matches arm A.
- The `Mamba cache 'align' ... experimental` boot warning is ABSENT here and PRESENT in arm A -> direct evidence prefix-caching activates the path implicated in vllm#43559.
- COST MEASURED: post-probe TTFT 2.13s (ON) -> 15.67s (OFF) median on the identical 26.7K-token prefix = 7.4x.

### DONE: REQ-005 lane left healthy + 4/4 verification — live-mutation, gate green

- Evidence: `.planning/evidence/req-005-lane-health.json`. Restored the PRE-EXPERIMENT baseline via the REQ-001 tested rollback (sha256 758bffc8..., byte-identical). No durable change required.
- 4/4 PASS: direct /v1/models, direct native tool-call, LiteLLM model-list, LiteLLM native tool-call.
- Resting state = prefix caching ON + MTP n=3 (engine log confirms). Container running, RestartCount 0.

### DONE: REQ-006 result artifact + issue-ready summary — repo-only, gate green

- Evidence: `.planning/evidence/req-006-result-artifact.json` + `.planning/evidence/ISSUE-SUMMARY.md`. Nothing posted/pushed/committed.

### OPEN OPERATOR DECISION (loop stopped here — not auto-resolved)

- Both arms proved clean on this rig, so "proven-safe" is NOT uniquely determined by this experiment. The lane rests on the reversible pre-experiment baseline (prefix ON) pending the operator's call.
- Keep ON: #710 did not reproduce (12/12 clean, 1.24M hit tokens, 11 agent runs); production 7d hit rate 89.5%; prefix-OFF costs 7.4x TTFT; zero durable change.
- Flip OFF: vllm#43559 is real upstream w/ fix in flight (vllm#48375); vLLM itself calls this path experimental; club-3090 #720 shipped OFF as default; a non-repro bounds the trigger but does not prove absence.
- Recommendation: keep ON, re-test when the vLLM pin moves past vllm#48375. One command + restart to flip either way.

- Reproduce the held-prefix fresh → chained-agent workload → post-workload probe under the current production configuration.
- Change only prefix caching while retaining MTP, restart with rollback captured, and rerun the identical protocol.
- Leave the deep lane on the proven-safe configuration, verify direct and LiteLLM health, and prepare issue-ready evidence without posting.

## Deferred

- None.
