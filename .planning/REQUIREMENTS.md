# Requirements

## Requirements

- [x] **REQ-001** — A runtime fingerprint records host/GPUs, image and digest, exact model arguments, MTP and prefix-cache state, endpoint, request hash, harness revision, power limits, and tested rollback commands before mutation. (milestone: v0.1)
- [x] **REQ-002** — A deterministic harness replays one byte-identical held-prefix streaming tool-call request and runs a bounded chained-agent poisoning workload with pass/fail counts saved as machine-readable evidence. (milestone: v0.1)
- [x] **REQ-003** — The current prefix-cache-on arm records fresh-probe, chained-agent workload, and post-workload held-prefix results without changing parser, template, MTP, model, or sampling. (milestone: v0.1)
- [x] **REQ-004** — The prefix-cache-off arm records the identical fresh/workload/post protocol with MTP retained and prefix caching as the sole intended serving variable. (milestone: v0.1)
- [x] **REQ-005** — The AI deep lane is left on the proven-safe configuration and passes direct `/v1/models`, direct native tool-call, LiteLLM model-list, and LiteLLM native tool-call checks. (milestone: v0.1)
- [x] **REQ-006** — A reproducible result artifact compares both arms, states whether the mitigation prevented post-agent corruption, records caveats, and provides an issue-ready summary for club-3090 #710 / PR #720. (milestone: v0.1)
