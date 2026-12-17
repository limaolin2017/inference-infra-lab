# Mistakes — weak-point tracker

**Purpose:** count **what** was wrong and **how many times**, so weak points show up. Updated at every review (double backup: this file + project memory).
**Started:** 2026-11-23. Counts before 11-23 are rebuilt from [REVIEW_QUEUE.md](REVIEW_QUEUE.md), [reviews/archive](reviews/archive-2026-11-04-05.md) and [journal/](journal/), so they are a floor (may be a little low).

**What counts:** one **Miss** or **Partial** on a question = 1. A right answer does not reset the count; it updates *Last right*.
**Miss / Partial split (from 2026-11-24 part 2, learner's idea):** new dates in *Dates wrong* carry `(M)` = Miss or `(P)` = Partial. Older dates are not split. Tag **G** marks "right conclusion, reason missing" answers; G is a tag, so it is **not** added to the pattern totals.

## Weak points by pattern

**Sub-pattern seen 2× on 11-23:** right conclusion, but the reason explains something else ("decode, not first token"; "must wait for prefill"). Ask: *what changed, and why does that change the result?*


| Pattern | Wrong (total) | Since 11-24 pt 2: Miss / Partial | Worst items | What it means |
| --- | --- | --- | --- | --- |
| **B. Direction / cause → effect** ("raise or lower?", "need vs fix") | **30** | 5 / 5 | `max_num_batched_tokens` 6× (last right 11-24, no hint), WAITING gate 4×, side-by-side causes 4× (11-30 trap), preemption trigger 2× (right first try 11-27), `block_bytes` = result of 2 factors 3× (11-30 trap), why lowering the knob helps 2× (11-30) | Knows the parts, flips which way a knob moves the result |
| **A. Roles: who owns / does what** | **26** | 4 / 5 | chunked prefill "alternating" 3× (11-30), who builds / uses `slot_mapping` 2× (11-24), which knob owns tokens vs requests 1× (11-24), evict meaning 3×, preempt unit 2×, preempt: blocks freed / what is reset 4× (11-27), who is preempted under FCFS (the last, maybe itself) 2× (11-26, 11-30 trap) | Mixes up which component or field does the job |
| **C. Formula details** | 12 | 2 / 2 | offset = remainder 2×, bits vs bytes 2×, last-block waste vs `block_size` 1× (11-27) | Small steps inside a rule (now: assistant does arithmetic); 12-14: chunk count |
| **F. GPU / memory concepts** | 24 | 3 / 9 | prefill / decode also **write** K/V 1× (11-30), batching shares weights, not KV 3×, compute vs load 3×, weight quant vs KV cache quant — weights shrink the egg? 4× (12-01 trap M, 12-04 P), decode moves weights every step 3× (11-30), "prefill moves no data" 1× (11-27 M) | Capacity vs data traffic (12-17 Q7 P); first-time misconceptions, mostly fixed |
| **D. Names and front / end** | 9 | 0 / 2 | `add` / `prepend` / `append_n` / `prepend_n` 3×, free queue front / end 2× | Right idea, wrong method name or side |
| **E. Next-day recall** | 4 | 1 / 1 | 3 Scheduler parts; KV formula not recalled 3× (11-23, 11-30, 12-01 P) — right first try 12-04 | Learned, then forgot after a day |
| *G. Reason missing (tag)* | *8* | *0 / 4* | why preempted → front (12-04; reason right 12-07); chunking helps A "same time → faster" (11-30; real: shorter steps); many users → TPOT mechanism 2× (11-23, 11-24); chunked → TTFT 11-23; knob TPOT cost 11-23 eve; "more compute for decode" 11-24; prefill compute-bound reason "prompt 塞到显存" 11-27 | Right conclusion, but the reason is missing or explains something else. Ask: *what changed, and why does that change the result?* |

**Top weak points:** **B** (27) and **A** (25), recounted 12-04 (12-01 + 12-04 added to F, E, D). **12-07 parts 1–3: no new Miss / Partial** (3/3 right, traps 2/2; fill-ins right). **Part 4 (`max_num_seqs` ripple): B +1 (M), A +1 (P), F +2 (M, P)** → B 28, A 26, F 23. **12-09 Q4: B +1 (P) → B 29, A 26, F 23.** **12-10: B +1 (M), TPOT direction reversed → B 30, A 26, F 23.** **12-14: C +1 (M) → C 12 (step-count arithmetic);** clarification questions are not graded misses. KV-sharing misconception is cross-referenced to F, not counted twice. The learner also reports a system-integration gap (not a separate graded miss). New non-counted gap: **free recall** (cued answers right, cannot list topics alone) → see [REVIEW_QUEUE](REVIEW_QUEUE.md). Watch tag **G**. Review questions should test *direction* ("which way, and why?") and *roles* ("who decides / who does it?") first.

**12-17:** Q1–Q6 Correct; Q7 F +1 (P) → F 24; capacity vs memory traffic / TPOT, corrected after feedback. B 30 and A 26 unchanged. No new formal pass.

## Trap log (from 2026-11-30, learner's idea)

About 1 in 3 questions has a wrong fact in the setup, unannounced. Pass = learner says "the setup is wrong, because ___".

| Date | Trap | Spotted? |
| --- | --- | --- |
| 11-30 | "You set `block_bytes` = 2 MB" (not a setting) | Missed |
| 11-30 | "FCFS preempts P because P is the oldest" (it preempts the last) | Missed |
| 11-30 | "Lowering `max_num_batched_tokens` stops A's K/V read from growing" | Missed |
| 11-30 | "KV cache → FP8, so the weights also become 8 GB" | **Spotted** (also: old dtype not stated) |
| 12-01 | "Weights 16 → 8 GB, so per-token K/V also 128 → 64 KB" | Missed |
| 12-07 | "Weights → 4-bit, so each token's K/V is also 4× smaller → 16× users" | **Spotted** |
| 12-07 | "B is the one asking for the block, so B preempts itself" | **Spotted** |

**Score:** 3 / 7. (12-04: no traps set — gentle restart. 12-07: 2 / 2.)

## Item log

| Area | Item | Pattern | Wrong | Dates wrong | Last right |
| --- | --- | --- | --- | --- | --- |
| Scheduler | `max_num_batched_tokens` direction (TTFT vs TPOT) — also thought it is a memory setting | B | 6 | 11-10, 11-11, 11-13*, 11-16, 11-23, 12-09 (P: TTFT right, TPOT wrong; thought batching shares KV) | **11-24 (reverse case, first try, no hint)**; 12-09 shorter step for A right (guided) |
| Scheduler | WAITING gate after preemption | B | 4 | 11-05?, 11-09, 11-10, 11-11 | 11-13 (guided) |
| Scheduler | `max_num_seqs` vs running requests — 12-07: "who runs — no change" when raised (more seats, shorter `waiting`) | B | 2 | 11-09, 12-07 (M) | 11-24 (E waits, first try) |
| Scheduler | Which knob: tokens per step (`max_num_batched_tokens`) vs requests per step (`max_num_seqs`) — long doc is 1 request; 12-07: `max_num_seqs` ↑ → "prefill pressure" (real: each decode step reads every running user's K/V — mechanism slip 3rd) | A | 2 | 11-24 (M), 12-07 (P) | 12-07 (restated with the bar picture, guided, cc) |
| GPU | Decode / capacity limit = **memory** (blocks, bandwidth), not compute — 12-07: "enough compute?" (fit), "计算资源没有增加" (decode) | F | 2 | 12-07 (M), 12-07 (P) | — |
| Scheduler | What triggers preemption (11-26: thought new D forces a kick-out) | B | 2 | 11-23, 11-26 (M) | **11-27 (first try, no hint + fill-in own words)** |
| Scheduler | Preemption unit = request, not block | A | 2 | 11-05, 11-09 | — |
| Scheduler | Who is preempted under FCFS: the **last** in `running` (itself if last) — 11-30 trap "preempts P, the oldest" accepted | A | 2 | 11-26 (M), 11-30 (M) | 12-04 (K needs → L leaves, first try, no hint); **12-07 (trap "B preempts itself" spotted → D leaves)** |
| Scheduler | Preempt: request field vs block field / what is reset (11-24: said blocks stay; 11-27: "freed" then "not freed, overwritten") | A | 4 | 11-09, 11-11, 11-24, 11-27 (P) | **11-30, 12-04 (blocks → free queue, first try, no hint)** |
| Scheduler | Scheduler vs `kv_cache_manager` roles | A | 1 | 11-23 | 11-26 (first try, 2nd day) |
| Scheduler | 3 key parts (next-day recall) | E | 1 | 11-20 | 11-23 (guided) |
| Scheduler | `add_request` vs `prepend_request` | D | 2 | 11-19, 11-23 | — |
| Scheduler | Preempted → **front** of `waiting` (said only "waiting") | D | 3 | 11-24, 11-30 (P), 12-04 (P) | **12-07 (front of M, N with reason "FCFS, came first", first try)** |
| Scheduler | Why lowering the knob helps (said "more compute for decode"; correct: shorter step) | B | 2 | 11-24, 11-30 (P) | 11-24 (restated) |
| Scheduler | Side-by-side causes: knob cost vs own K/V growth (linked as cause → effect; 11-30 trap "knob stops A's K/V growth" accepted) | B | 4 | 11-23 eve (×2), 11-24, 11-30 (M) | 11-30 (own words, guided) |
| BlockPool | Evict: what it removes, when | A | 3 | 11-09, 11-13, 11-16 | — |
| BlockPool | Shared block `ref_cnt` | A | 1 | 11-13 | 11-16 |
| BlockPool | `ref_cnt` 0 → back to free queue | A | 1 | 11-09 | 11-11 |
| BlockPool | Free queue front vs end (and why) | D | 2 | 11-11, 11-16 | 11-13 |
| BlockPool | `append_n` vs `prepend_n` | D | 1 | 11-13 | — |
| BlockPool | Which line takes blocks (`popleft_n`) | D | 1 | 11-13 | — |
| Model Runner | offset = remainder | C | 2 | 11-17 (×2) | — |
| Model Runner | Use the physical block | C | 1 | 11-17 | — |
| Model Runner | pos counts from 0 | C | 1 | 11-17 | — |
| Model Runner | Decode: `slot_mapping` size = 1 per request | C | 1 | 11-17 | — |
| Model Runner | `slot_mapping` vs `block_table` (11-24: described it as logical → physical block) | A | 2 | 11-17, 11-24 (P) | 11-24 read vs write (first try) |
| Model Runner | Who builds / uses `slot_mapping` (said KV Cache Manager; then "Model Runner uses") | A | 2 | 11-24 (M), 11-24 (P) | — |
| Model Runner | `input_ids` vs `positions` | A | 1 | 11-10 | 11-13 |
| Model Runner | Model Runner does not allocate blocks | A | 1 | 11-09 | — |
| Model Runner | Chunked prefill: how chunks combine; that chunks share a step with decode tokens; first token at the last chunk | F | 3 | 11-10, 11-23, 11-24 | 11-24 (one step = chunk + others' decode, right) |
| GPU | Prefill **computes** K/V, decode **reads** it (said "load" / 读取) | F | 3 | 11-23 eve, 11-24, 11-24 pt 2 (P) | **11-30 (fill-in: decode reads, first try)** |
| GPU | Both phases also **write** the new K/V (fill-in: missed "write" twice) | F | 1 | 11-30 (P) | — |
| KV memory | Why weight quantization fits more users (bigger KV budget) | F | 2 | 11-24, 11-26 (P) | 11-30 (after split + Chinese, cc — learner: "生疏"); 12-04 (more tokens right) |
| KV memory | Weight quant does **not** change per-token K/V (`bytes` = KV cache dtype) — thought the egg shrinks | F | 2 | 12-01 (M, trap), 12-04 (P) | 12-04 (fill-in, guided); **12-07 (4-bit trap spotted, first try: KV cache not shrunk)** |
| GPU | Memory-bound data path (HBM → SRAM, not CPU → GPU) | F | 1 | 11-10 | 11-27 (raised on own; wording: storage, not "算的快 / 慢") |
| GPU | Both phases move data; "bound" = which takes longer (move vs math) — said prefill moves no data | F | 1 | 11-27 (M) | 11-27 (guided) |
| GPU | Batching shares weights, not KV (why big batch → slower TPOT) — tag G on 11-24 | F | 3 | 11-10, 11-23, 11-24 pt 2 (P) | 11-24 pt 2 (own words, after explanation) |
| GPU | Decode reads weights too — **every step** (11-27, 11-30: said weights moved once) | F | 3 | 11-10, 11-27 (P), 11-30 (P) | — |
| GPU | Free KV capacity vs KV read volume / bandwidth: more free space alone does not speed up decode | F | 1 | 12-17 (P) | 12-17 (own words after feedback) |
| GPU | Throughput vs per-user TPOT | B | 1 | 11-10 | — |
| Scheduler | Chunked prefill step count: 12 prompt tokens, 4 per step | C | 1 | 12-14 (M: four steps) | 12-14 (guided: budget 8, 6 per step, two steps) |
| GPU | TPOT direction when a long prefill delays decode | B | 1 | 12-10 (M: said TPOT decreases) | 12-10 (guided follow-up: chunking can lower A TPOT) |
| GPU | TTFT = compute-bound, TPOT = memory-bound (swapped; forgot "compute-bound"; 11-30 right, then doubted "你写反了?") | B | 3 | 11-23, 11-24, 11-30 (P, doubt) | 11-30 (first answer right) |
| KV memory | MHA / GQA / MQA = KV head count | F | 1 | 11-17 | — |
| KV memory | Why vLLM reserves KV at startup | F | 1 | 11-17 | — |
| KV memory | Leading 2 (K and V) | C | 1 | 11-23 | 11-24 (first try) |
| KV memory | Bits vs bytes (FP16 = 2) | C | 2 | 11-23, 11-24 | 11-30 (FP8: `bytes` 2 → 1, after the formula was shown) |
| KV memory | Model (`config.json`) vs engine (`block_size`) factors — missed `layers` | C | 1 | 11-24 (P) | 11-24 (guided) |
| KV memory | `block_size` change → per-token K/V size unchanged | C | 1 | 11-24 (M) | 11-24 eve (first try) |
| KV memory | `block_size` → last-block waste (~half a block; bigger → more) — said "16 every time" | C | 1 | 11-27 (P) | **11-30 (direction, first try, no hint)** |
| KV memory | `block_bytes` is a result (`block_size` × token size), not a setting or a second limit (11-27: "decided by the model" only; 11-30 trap "you set `block_bytes` = 2 MB" accepted) | B | 3 | 11-24 (P), 11-27 (P), 11-30 (M) | 11-30 (own words, guided, cc) |
| KV memory | "Which concept is this?" / "什么公式?" (KV per-token formula not recalled; 12-01 missed `layers` 2× and `bytes`) | E | 3 | 11-23, 11-30 (M), 12-01 (P) | **12-04 (all 5 factors, first try, no hint)** |
| KV memory | 4× users: need (× 4) vs fix (smaller per token) | B | 1 | 11-23 | — |
| KV memory | Quantization: only weights, missed KV cache | A | 1 | 11-23 | 11-23 (same day) |
| GPU | Why K/V is read per user: mixed prefix-cache hit with decode reads | A | 1 | 11-23 | — |
| Model Runner | Chunked prefill: pictures prefill and decode as alternating steps (they share one step, different users) | A | 3 | 11-23 (×2), 11-30 (P) | 11-30 (same step, guided) |
| Model Runner | Chunked prefill → long-prompt TTFT slower: right conclusion, reason missing (more steps) | B | 1 | 11-23 | 11-23 (restated) |

\* 11-13: not reviewed, counted in the source as a forgotten check. `?` = from the archive, date not exact.

## How to update (each review)

1. For every Miss / Partial: +1 on its row (or add a row), add the date.
2. For a right answer: write the date in *Last right* (no reset).
3. Recount the pattern totals. Copy the top 2 patterns into project memory.
