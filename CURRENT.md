# Current — Read This First

**Last reviewed:** 2026-12-14 (guided: engine step, batch cap vs remaining budget, mixed prefill/decode and TTFT/TPOT; KV capacity and Week 1 open)  
**Goal (changed 2026-12-07):** **land an AI infra / inference engineer job first** — deep understanding of everything is future work. Means: interview-level concepts + **public proof** (run, benchmark, tune, deploy vLLM).  
**Learning objective (confirmed 2026-12-10):** connect the familiar concepts into one working inference system, rather than memorizing them separately. Follow a request end to end across Scheduler, token/request budgets, KV allocation and reuse, Model Runner, chunked prefill/decode, and TTFT/TPOT. Be able to predict what happens next and explain why a knob changes performance, then verify the prediction with source or real experiments. This supports the job-first goal; it is not a new gate before Week 1.
**Hardware:** No owned or continuously available GPU. **Google Colab free GPU is an optional, availability-dependent way to run short NVIDIA tests.** Never require it for CPU core work.

## Main line (set 2026-11-17)

1. **KV cache memory calculation and capacity planning** (KV Cache Handbook pp. 7–9) ← **current, just started** · [KV cache memory](concepts/kv-cache-memory.md)
2. Prefill / decode performance and bottleneck analysis
3. Scheduler batching and preemption logic
4. Benchmark and profiling

The request-path trace below is the background for items 1 and 3.

## Status board — mastered / gap / unclear (updated 2026-12-14)

Update this board at every session close. Copy kept in project memory.

| Area | Mastered (can do) | Gap (cannot do alone yet) | Unclear (still confused) |
| --- | --- | --- | --- |
| KV memory (item 1) | `gpu_memory_utilization` = share of total memory, fixed at startup; `config.json` = the model's, `block_size` = vLLM's (guided 11-24); [`allocate_kv_cache`](concepts/kv-cache-memory.md) taught 11-24; Formula `2 × layers × KV heads × head_dim × bytes`; MHA / GQA / MQA = KV head count; why × 2; KV heads vs KV cache; rough estimate idea; **leading 2 written first try (11-24)**; KV cache quantization changes `bytes` (first try 11-24); weight quantization → bigger KV budget (guided 11-24, guided again 11-26); both quantization places named first try (11-26); **`block_size` vs `block_bytes` in own words (guided 11-27): you set `block_size`, the model sets 1 token's K/V, `block_bytes` = the product; one request uses many blocks; 17th token → new block (first try); `block_size` 16 → 32 → total tokens about the same (11-27)**; **`block_size` 16 → 32 → more last-block waste, first try (11-30)**; weight quant → same egg, more cartons (11-30 after split, cc); FP8 → `bytes` 2 → 1 → 2× tokens (11-30, formula shown); **per-token formula, all 5 factors, first try, no hint (12-04)**; fill-in "weights = space for eggs, KV quant = egg size" (guided 12-04); **weights → 4-bit trap spotted first try: egg unchanged, only space grows (~3×) (12-07)** | Last factor alone (bits vs bytes, 2×: FP16 = 2 bytes); KV budget steps 2–4 alone; find the 4 fields in a `config.json` alone (missed `layers` 11-24); say alone why weight quantization fits more users (Partial 2×); say `block_bytes`'s 2 factors without the picture (first said "model only", 2×); weight quant vs KV cache quant inside a full capacity question (right alone with a trap 12-07; re-check once more) | **`block_bytes` is not a setting** (trap missed 11-30: "you set it = 2 MB" accepted; 3rd time); — (weight quant vs egg size: right with a trap 12-07, moved to gap for one more re-check) |
| `slot_mapping` | 3-step rule; pos 12 needs a new block; read vs write (Block Table read, `slot_mapping` write — first try 11-24) | Fresh cases without help; say alone who builds (Model Runner) / uses (attention) it | offset = remainder (missed 2×); use the physical block; pos from 0; `slot_mapping` vs `block_table` (per token slot vs per request blocks, 2×); who builds / uses it |
| BlockPool | `ref_cnt`, free queue front / end, evict vs preempt (guided) | Independent code trace | Free-queue "why end" reason; evict hash timing |
| Scheduler | Token budget, preemption, Waiting gate (guided); 3 parts; **Scheduler decides, not `kv_cache_manager` (first try 11-24, 11-26)**; **FCFS preempts the last in `running` (first try 11-24)**; preempted → front of `waiting` (11-26 with a front/back prompt); preempted request's blocks are freed → recompute (restated 11-24); **preemption trigger right first try, no hint + fill-in own words (11-27)**; **preempted → front, first try, no hint (11-27)**; why recompute right (11-27); **preempted blocks → free queue, first try, no hint (11-30, 12-04)**; **FCFS victim ≠ requester right first try, no hint (12-04: K needs → L leaves); with a trap "B preempts itself" spotted (12-07)**; **why front of `waiting` with the reason (FCFS, came first) first try (12-07)** | Independent `schedule()` trace + CPU test; `add_request` vs `prepend_request` names; trigger re-check on another day; say that the requester then gets the victim's freed block (not said 12-07) | — |
| Model Runner | `input_ids` / `positions` (guided) | Find `positions` / `slot_mapping` in source alone | Chunked prefill details |
| Prefill / decode (item 2) | Long prompt → slow TTFT; raise `max_num_batched_tokens` → faster TTFT, cost TPOT; **reverse case (chat users stutter → lower) direction + cost right first try, no hint (11-24)**; chunked prefill = one step with a prefill chunk + others' decode (11-24); first token at the end of the last chunk (restated); batching shares weights, not K/V → still mostly memory-bound at 50 (own words 11-24); **[`max_num_seqs`](concepts/max-num-seqs.md) taught 11-24: new request waits, never preempts (first try); many users → lower it, cost TTFT (first try)**; **TTFT / prefill compute-bound, TPOT / decode memory-bound — direction first try, no hint (11-27; right again 11-30, then doubted)**; decode **reads** old K/V (fill-in, first try 11-30); A's K/V grows from its own tokens (own words 11-30); **prefill → TTFT, decode → TPOT (fill-in first try 12-07)** | Reasons alone: prefill = weights moved once, used for all prompt tokens (said "prompt 塞到显存" 11-27); decode = weights **every step** + all K/V (said "once" 11-27); reasons in own words first try ("shorter step", not "more compute for decode"); `max_num_seqs` mechanism first try (each step reads every running user's K/V — missed 3×: 12-07 "prefill pressure"; restated right with the bar picture); `max_num_seqs` ↑ → all 3 drawers (12-07: fit "compute?" M, runs "no change" M); pick the right knob in a mixed case (missed 11-24); **write** step in prefill / decode (missed 11-30) | Compute vs load wording (prefill computes, decode reads); two side-by-side causes linked as cause → effect (3×); tokens per step vs requests per step (which knob owns what); **"prefill moves no data" (Miss 11-27) — both move data, bound = which takes longer**; HBM vs SRAM called fast / slow "compute" (they are storage); **chunked prefill pictured as alternating (3rd time 11-30)**; "lowering the knob gives decode more compute" (2nd, real: shorter step); side-by-side causes (trap missed 11-30) |
| System integration (12-14) | Guided 12-14: explains step may contain prefill, decode or both; mixed batch 6 of 8 and prefill-only 8 of 12 correct; budget 8 yields 2 steps; conditional TPOT/TTFT directions and lower-knob hypothesis correct;  Guided: shorter mixed steps help existing decode users receive tokens sooner; correctly predicted A TPOT down and B TTFT up in the simplified chunked-prefill comparison (12-10); A=1/B=1/C=4 over three prefill steps, with correct budget reasoning in guided context (12-10) | Independently explain the request journey, cap vs remaining budget, step meaning and why latency changes; link token budget to KV capacity | TPOT direction reversed before correction (12-10); 12-14 initially said 4 instead of 3 steps for C; needed repeated clarification of engine step and budget terms; batching vs prefix cache reuse; recognized a prefill-related term mix-up (second term unclear in transcript; confirm next time); cannot yet connect concepts without cues |
| Benchmark / profiling (item 4) | [p50 vs p99](concepts/p50-vs-p99-latency.md) taught 11-30; **understood 12-01** (Q1b "600/30/… → p50 rises" first try, no hint; chunked prefill on → p99 drops, p50 unchanged) | Public, rerunnable benchmark; profiling; throughput vs latency, goodput / SLO, queue depth / KV usage (concepts) | — (p50 / p99 understood 12-01; re-check on a TTFT case) |

**Formal passes:** 0. All answers so far are guided.

### 4-week public project (agreed 2026-12-07) ← current plan

The concepts-first gate below is **dropped**: learn by running. Each week ends with something public.

| Week | Build | Proves | Status |
| --- | --- | --- | --- |
| 1 | Run vLLM on Colab (Qwen2.5-0.5B-Instruct); predict KV size / blocks from `config.json`; check against the startup log | Can it fit? | Step 1: config fields shown 12-09; learner prediction open; no GPU run |
| 2 | Benchmark TTFT / TPOT / p99 while changing `max_num_seqs`, `max_num_batched_tokens`, chunked prefill | How fast + who runs | — |
| 3 | Docker setup + a CI test + README with charts | Deploy + testing | — |
| 4 | CV, 3 interview stories in English, search live Spain-eligible roles, apply | Getting hired | — |

Interview loop to practise: **measure (TTFT / TPOT / p99) → find the drawer → turn the knob → measure again.** Answer format: concept + trade-off + hands-on numbers.

### Order of work (agreed 2026-11-23 — superseded 2026-12-07 by the 4-week project)

No good local machine for tests yet, so: **(1) concepts first until the run-gate below → (2) one CPU test of the Scheduler or BlockPool (pytest, runs on a laptop; first independent public proof) → (3) GPU benchmark on Colab** (TTFT / TPOT, startup log vs KV formula).

### Colab gate — measurable (agreed 2026-11-23 — **dropped 2026-12-07**, kept for history)

Start the first Colab GPU run when **all 3** pass. Pass = closed-book, first try, no hints (a hint = guided, does not count).

| Check | Task | Pass if | Status 11-30 |
| --- | --- | --- | --- |
| A. Capacity (容量估算) | Unseen `config.json` + GPU size: find the 4 fields, write the full formula, say budget → max tokens → max 4K requests (assistant does the arithmetic) | All steps right on **2 models, 2 different days** | ~55%: leading 2 right (11-24); `block_size` vs `block_bytes` guided (11-27, trap missed 11-30); FP8 `bytes` right after formula shown (11-30); formula not recalled alone; steps 2–4 not done |
| B. TTFT vs TPOT (延迟检查) | Explain what limits each; 3 "user complains about X — which knob?" cases | Explanation right + **≥ 2 / 3** cases | ~45%: all 3 knobs taught; 2 knob cases right first try (reasons partial); mixed case missed (wrong knob); compute/memory-bound direction right first try 11-27 + 11-30 (reasons partial; decode "weights once" 3×) |
| C. Prediction (运行前预测) | Before the run, write the expected KV cache size and block count for the Colab model | Written **before** running | After A |

Estimate: **2–3 weeks** at ~4 sessions / week (A ≈ 1 week, B ≈ 1–2 weeks) → about mid-December. The CPU test does not block Colab; order chosen later.

### When to start running (agreed 2026-11-17 — **dropped 2026-12-07**: run now)

Run vLLM for the first time when **both** are true:

1. Item 1: can calculate alone how many requests a real model fits.
2. Item 2: can explain alone what limits TTFT and what limits TPOT.

The first run checks concepts (e.g. the KV formula vs the vLLM startup log); it is not meant to produce a result.

## Request-path trace (background)

**Trace one request through `Scheduler → KV Cache Manager / BlockPool → Model Runner`.**

| Stage | Status (all guided — no independent L3 trace yet) | Concept notes |
| --- | --- | --- |
| 1. Scheduler | Concepts mostly learned: token budget, `max_num_seqs`, preemption, Waiting gate | [scheduler](concepts/scheduler-and-cache-policy.md) |
| 2. KV Cache Manager / BlockPool | Concepts + **code check done 2026-11-13** (guided, learner-located) | [BlockPool life cycle](concepts/blockpool-block-life-cycle.md) · [Block Table / slot](concepts/block-table-and-slot-mapping.md) |
| 3. Model Runner | **In progress** — `input_ids` / `positions` right on 2026-11-13 (guided); `slot_mapping` concept right on 2026-11-16 (guided), arithmetic gaps on 2026-11-17 review; chunked prefill concept only; source not yet located | [Model Runner inputs](concepts/model-runner-inputs-and-chunked-prefill.md) |
| After all 3 | Independent `schedule()` trace → one CPU check → choose a real Issue | — |

Side concept (GPU): [memory-bound decode and batching](concepts/memory-bound-and-batching.md).

## Next session

**Resume 12-14 here (Chinese, one concept then one linked question):** Start with the agreed two-user trade-off: raise the batch-token cap, predict existing decode users' TPOT and new prefill users' TTFT, and explain why (conditional, not guaranteed). Briefly recall a scheduler step and distinguish `max_num_batched_tokens` (configured cap) from `token_budget` (remaining allowance in the simple setup). Pending exercise: budget 2, A/B decode one each and are prioritized, C waits with 12 prompt tokens, ample KV and slots, chunked prefill on. Can C prefill in this step? Then resume the 12-10 KV constraint case: budget 6, A/B each need one new KV slot, C has 12 uncached tokens, only three new token slots of KV capacity in a simplified model, no preemption or reuse. Can C get all four remaining budget tokens and why? Actual vLLM allocates blocks; do not infer automatic shrinking to fit. Keep review brief and resume Week 1 config / prediction / real run; no mastery gate.

**Earlier pending:** 12-09 admission question (A/B/C decode; D waits, max_num_seqs=3, budget=8192, KV ample); D's four 20 ms chunks vs one 60 ms step (illustrative); batching vs prefix cache reuse and a fresh Q4 retest.

### Earlier review queue (use only as needed in the same journey)

**Question rules:** full setup first (11-26); **traps ~1 in 3, unannounced** (11-30, log in [MISTAKES § Trap log](MISTAKES.md)); **Chinese version up front** for multi-part questions (11-30, needed again 12-04); split dense questions early; check example numbers first; **say why it matters at work** before quizzing (12-04 question). Keep sessions small after the 12-01 overload: ~3 questions, then stop.

0. **Free recall first (new 12-07, 2 min, no hints):** blank [3-drawer map](assets/recall-map-three-questions.svg) — learner tells one request's story ([journey](assets/one-request-journey.svg) as the answer key).
0a. **Focused review (learner: 重点复习):** (1) no picture: "In one decode step, what is moved once, what is moved per user — and what runs out, compute or bandwidth?" (2) reverse ripple (open R3): "Lower `max_num_seqs` 4 → 2 — TPOT faster or slower for the 2 still running? Cost?" (3) **main part — continue the knob ripple (learner, 12-07: "串起来做得不错，明天继续")**: go through the remaining knobs in [knob-ripple](assets/knob-ripple-three-drawers.svg) with the interactive guess-then-reveal widget; say all 3 drawers first; focus on how the drawers affect each other.
0c. **Week 1 step 1:** find the KV-formula fields in [Qwen2.5-0.5B-Instruct config.json](https://huggingface.co/Qwen/Qwen2.5-0.5B-Instruct/blob/main/config.json) (`head_dim` = `hidden_size` ÷ `num_attention_heads`); assistant does the math; then the first Colab run.
0b. **Carried over from 11-30 (lower priority now; fold into the Colab run where possible):**
   - "Bigger model, same settings — what happens to `block_bytes`, and why?"
   - "In step 100 of decode, what is moved from HBM?" (weights every step)
   - "Lower `max_num_batched_tokens`: does decode get more work, or does the step get shorter?"
   - "Chunked prefill, step 3: list everything in the batch."
   - "After a new token's K/V is computed, what must happen so the next step can read it?" (write)
1. **`max_num_seqs` re-check (taught 11-24, not reached 11-27 / 11-30):** one fresh mixed case — "one heavy person (tokens) or too many people (requests)?" Page: [max-num-seqs](concepts/max-num-seqs.md).
2. **`slot_mapping` (≤2 concept questions):** who builds / uses it; per token vs per request. Code: [nano-vllm](raw/2026-11-24-nano-vllm.md).
3. **Main task — capacity reasoning (容量估算, no hand arithmetic):** budget → max tokens → how many 4K requests fit; learner finds the 4 fields in a real `config.json`. [KV memory formula](concepts/kv-cache-memory.md).
4. **Later (main line item 4):** run vLLM once and check the formula against the startup log.

**Big picture (agreed 11-30):** [daily-work map](SKILL_MAP.md) — concepts first in the order areas 1–3 → 4 → 6 → 5; code reading after concepts (first trace: BlockPool `popleft_n`, warm-up question in [journal 11-30 § Part 4](journal/2026-11-30.md)). Contributions are a side effect of the main line.

## Latest session close (2026-12-14)

- **New fact / review:** An engine step can mix prefill and decode; the cap and remaining scheduling budget are distinct. Correctly predicted mixed and prefill-only batch sizes and conditional latency trade-offs with guidance.
- **Gap:** Initially missed 3-step count; needed repeated clarification of step and cap/remaining allowance. Late clarification: initially confused the cap with a ten-step total, then restated per-step cap versus remaining allowance and recognized why the remaining allowance is tracked. Retest independently; no new formal pass or benchmark.
- **Next action:** budget exhaustion, then KV capacity, then Week 1 experiment. [Full log](journal/2026-12-14.md).

Older session closes live in [journal/](journal/) — one file per day.

## Candidate Issues (not selected or claimed)

- [#40004 — priority preemption](https://github.com/vllm-project/vllm/issues/40004): excellent Scheduler relevance, but broad.
- [#64460 — admission backoff at KV saturation](https://github.com/vllm-project/vllm/issues/64460): useful Scheduler policy, CPU reasoning possible, GPU speedup unproven here.
- [#60044 — explain prefix-cache misses](https://github.com/vllm-project/vllm/issues/60044): useful KV observability; directly connected to the 2026-11-11 free-queue topic; likely needs design discussion.

Compare them using the [Issue-selection filter](ROADMAP.md#issue-selection-filter). Recheck status and ownership before work.

## Optional

- **GPU checkpoint:** if Colab provides a suitable NVIDIA GPU, run a small model and a short notebook benchmark. Record GPU type, vLLM version, model, commands and timings.
- **EAGLE quiz:** [2026-11-05](reviews/2026-11-05.md) stays saved as P2; not a prerequisite.
- **Parked investigation:** [vLLM #65161 — EAGLE + CPU KV offloading](issues/vllm-65161.md) is a historical lesson, not the active queue. Do not start a duplicate PR without a current reproducer.

## Where else to look

Knowledge inventory: [SKILL_MAP.md](SKILL_MAP.md) · formal verification: [SKILL_VALIDATION.md](SKILL_VALIDATION.md) · upstream PRs: [contributions/README.md](contributions/README.md) (single maintained list) · reported experiments: [CHAT_REPORTED_RESULTS.md](experiments/CHAT_REPORTED_RESULTS.md).

**Session close rule:** replace *Latest session close* with **one new fact, one gap, one next action**, and update *Next session*. Put the full session in `journal/YYYY-MM-DD.md`.
