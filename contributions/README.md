# Upstream Contributions

**Audit:** 2026-11-04. These are personal GitHub PRs, **not merged** at time of check. Reported test results come from PR descriptions; do not treat a passed test as proof of independent understanding.

| Work | State checked | Evidence and limits |
| --- | --- | --- |
| [#61801 — Fix placeholder count in prefix-caching multi-modal example](https://github.com/vllm-project/vllm/pull/61801) | Open, not merged | Documentation fix; shows care with prefix caching docs, but not inference runtime optimization |
| [#64281 — Reject negative block counts in BlockPool and free queue](https://github.com/vllm-project/vllm/pull/64281) | Open **draft**, not merged | Small core guard; PR reports 337+49 CPU unit passes and red/green regressions. No GPU/E2E serving benchmark; DCO/human review pending |
| [#65366 — Return HTTP 400 for empty DeepSeek V4.1 developer messages](https://github.com/vllm-project/vllm/pull/65366) | Open, not merged | Tokenizer/HTTP regression; PR reports 53 combined CPU passes; not a cache, Scheduler or GPU performance change |

## Status check 2026-11-30 (#64281)

- Still a **draft**; DCO sign-off missing ("pending human confirmation"); **no maintainer review** (code owners wait until it is marked ready).
- One comment from another user (yinyingL-k, 2026-11-06): hit the same failure on a private fork (`block_id=-1` from the tail sentinel); prefers `ValueError` over `assert` (asserts are stripped under `python -O`); `main` already clamps the known caller, so the PR is **defense-in-depth**, not a live crash fix — say so in the description; links #66049.
- **#66049** ("Reject negative block counts in the free-block pool APIs", opened 2026-11-06, signed, not a draft): almost the same code — the same 2 guards in `popleft_n()` and `get_new_blocks()`, plus docstring notes; its description cites the production case and the caller fix #52707.
- #64281 **already uses `ValueError`** (checked from the PR's git ref).
- **Learner decision (11-30):** does not care who lands it — the goal is to really understand vLLM's core. The bug is used as the warm-up for the first BlockPool code trace (`popleft_n`, [pinned source](https://github.com/vllm-project/vllm/blob/bda81524e4cac7ed5b6585a054c13fa4b115014d/vllm/v1/core/kv_cache_utils.py#L343-L383)).
- Community guidance noted: vLLM asks for no "pure agent" PRs (the human reviews every changed line), AI disclosure, and no one-off busywork PRs.

## Reported engineering work outside these PRs

Previous conversations cover [2Q/ARC cache-hit promotion](https://github.com/vllm-project/vllm/pull/40270), preemption/admission simulations, BlockPool lookup microbenchmarks and GQA comparisons. These are **learning and experiment history**. See [CHAT_REPORTED_RESULTS](../experiments/CHAT_REPORTED_RESULTS.md); avoid claiming upstream merged wins or public, independently reproducible GPU benchmarks. The learner **does report real professional single-GPU inference deployment**, though private evidence is not published.

## Why this matters for interviews

The existing PRs show an ability to navigate a large codebase and construct targeted tests with AI assistance. The **main missing public evidence** for inference-specific jobs is a reproducible **GPU profiling / benchmark** case and an independently explained request-path trace. Prior professional deployment and vLLM/SGLang measurement should be credited separately, not erased. See [SKILL_MAP](../SKILL_MAP.md).

Track review, acceptance, test artifacts and any future merge separately. Do not inflate a contribution just because a PR is open.
