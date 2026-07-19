# Requirements

## Requirements

- [x] **REQ-001** — A runtime fingerprint records host/GPU, container image and digest, command/config, model, endpoint, benchmark harness revision, power limit, and a tested rollback command before mutation. (milestone: v0.1)
- [x] **REQ-002** — The v0.19.1 control arm records p4 and p8 using the same prompt, sampling, warmup, measured-run count, and direct endpoint used for every comparison arm. (milestone: v0.1)
- [x] **REQ-003** — A v0.24.0 arm records p4 and p8 under the identical serving and measurement shape, or records a concrete incompatibility with logs. (milestone: v0.1)
- [x] **REQ-004** — A v0.25.0 arm records p4 and p8 under the identical serving and measurement shape, or records a concrete incompatibility with logs. (milestone: v0.1)
- [x] **REQ-005** — Pantera is restored to its pre-test v0.19.1 configuration and passes direct `/v1/models` plus a completion smoke test. (milestone: v0.1)
- [x] **REQ-006** — A reproducible result artifact reports per-arm aggregate TPS and TTFT distributions, deltas from control, caveats, and an issue-ready summary for club-3090 #697. (milestone: v0.1)
