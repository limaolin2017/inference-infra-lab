# Log — append-only

One entry per event. Newest at the bottom. Format: `## [YYYY-MM-DD] <type> | <title>`. Recent activity: `grep "^## \[" log.md | tail -5`. Full detail lives in [journal/](journal/).

Entries before 2026-11-23 were backfilled from the journal.

## [2026-11-04] learn | Token budget, EAGLE trailing-block drop, repo audit
See [journal/2026-11-04.md](journal/2026-11-04.md).

## [2026-11-05] review | Morning P0 review (too long, 90 min) → review split rule
See [journal/2026-11-05.md](journal/2026-11-05.md).

## [2026-11-09] review | Last week's review; Block Table / slot mapping concept
See [journal/2026-11-09.md](journal/2026-11-09.md).

## [2026-11-10] learn | Memory-bound decode and batch size
See [journal/2026-11-10.md](journal/2026-11-10.md).

## [2026-11-11] learn | BlockPool block life cycle
See [journal/2026-11-11.md](journal/2026-11-11.md).

## [2026-11-13] code-check | Review + `get_new_blocks()` code check (guided)
See [journal/2026-11-13.md](journal/2026-11-13.md).

## [2026-11-16] review | 3 P0 questions; `slot_mapping` first answer
See [journal/2026-11-16.md](journal/2026-11-16.md).

## [2026-11-17] learn | `slot_mapping` review; KV cache memory formula; new main line
See [journal/2026-11-17.md](journal/2026-11-17.md).

## [2026-11-19] review | Outside the project chat: blocks, no free blocks, `waiting` deque
See [journal/2026-11-19.md](journal/2026-11-19.md).

## [2026-11-23] review | Scheduler 3 parts; Scheduler vs `kv_cache_manager`; preemption trigger
See [journal/2026-11-23.md](journal/2026-11-23.md).

## [2026-11-23] learn | KV cache budget (started, step 1 question open)
See [journal/2026-11-23.md](journal/2026-11-23.md).

## [2026-11-23] schema | Adopt Karpathy LLM Wiki pattern (light)
Added [CLAUDE.md](CLAUDE.md), [index.md](index.md), this log and [raw/](raw/README.md). No files moved.

## [2026-11-23] schema | Add components/ (Scheduler, KV Cache Manager, BlockPool, Model Runner)
One page per vLLM part, same 4 rows. Added to fix the Scheduler vs `kv_cache_manager` mix-up. See [components/](components/README.md).

## [2026-11-23] learn | KV per-token practice; why × 2; KV heads vs KV cache
Added to [kv-cache-memory](concepts/kv-cache-memory.md). Missed the leading 2 → review queue.

## [2026-11-23] learn | Capacity thinking: KV cache vs weight quantization; no-hand-arithmetic rule
See [kv-cache-memory](concepts/kv-cache-memory.md) and [LEARNING_PROTOCOL.md](LEARNING_PROTOCOL.md).

## [2026-11-23] schema | Goal alignment: concepts → CPU test → GPU benchmark
See [CURRENT.md](CURRENT.md#order-of-work-agreed-2026-11-23).

## [2026-11-23] schema | Colab gate with pass criteria (A capacity, B TTFT/TPOT, C prediction)
See [CURRENT.md](CURRENT.md#colab-gate--measurable-agreed-2026-11-23).

## [2026-11-23] schema | Add MISTAKES.md (mistake counts and weak-point patterns)
Rebuilt from the review queue and journal. See [MISTAKES.md](MISTAKES.md).

## [2026-11-23] learn | TTFT vs TPOT started (main line item 2)
See [ttft-vs-tpot](concepts/ttft-vs-tpot.md).

## [2026-11-23] schema | Save teaching SVGs to assets/ and reuse at review
4 pictures added. Rule in [CLAUDE.md](CLAUDE.md).

## [2026-11-23] schema | Add QUESTIONS.md (learner questions by topic)
See [QUESTIONS.md](QUESTIONS.md).

## [2026-11-23] schema | Track confidence checks ("对吗?") in QUESTIONS.md

## [2026-11-23] review | Session close: TTFT/TPOT, max_num_batched_tokens, chunked prefill; review list for 11-24
See [CURRENT.md](CURRENT.md) and [journal/2026-11-23.md](journal/2026-11-23.md).

## [2026-11-23] schema | Branch wip/session-2026-11-09 is fully merged — to delete
All its commits are already in main. Delete was blocked from the session; delete it on GitHub.

## [2026-11-24] review | Full review of the 11-23 queue (+ 11-23 evening recall)
Knob reverse case right first try; TTFT/TPOT bounds swapped again; bits vs bytes again. See [journal/2026-11-24.md](journal/2026-11-24.md).

## [2026-11-24] learn | New concept max_num_seqs (3rd knob for 延迟检查)
See [max-num-seqs](concepts/max-num-seqs.md) and [journal/2026-11-24.md § Part 2](journal/2026-11-24.md).

## [2026-11-24] schema | MISTAKES.md: Miss / Partial split and tag G (reason missing)
Learner's idea; no new file. See [MISTAKES.md](MISTAKES.md).

## [2026-11-24] ingest | nano-vllm as a code reference (pinned bb823b3)
See [raw/2026-11-24-nano-vllm.md](raw/2026-11-24-nano-vllm.md); linked from [block-table-and-slot-mapping](concepts/block-table-and-slot-mapping.md).

## [2026-11-24] review | slot_mapping keep-alive: read vs write right; who builds / uses missed
New picture [slot-mapping-who-builds-uses](assets/slot-mapping-who-builds-uses.svg). See [journal/2026-11-24.md § Part 3](journal/2026-11-24.md).

## [2026-11-24] learn | allocate_kv_cache, gpu_memory_utilization vs allocate_kv_cache, block_size vs block_bytes (ended unclear)
Pictures: [allocate-kv-cache](assets/allocate-kv-cache.svg), [block-size-vs-block-bytes](assets/block-size-vs-block-bytes.svg), [nano-vllm-progress](assets/nano-vllm-progress.svg). See [kv-cache-memory](concepts/kv-cache-memory.md) and [journal/2026-11-24.md § Part 4](journal/2026-11-24.md).

## [2026-11-26] review | Preemption + quantization: Scheduler role and both quantization places right; preemption trigger missed 2nd time; self-preempt new miss
11-25 no session. New rule: give the full setup before each question. See [journal/2026-11-26.md](journal/2026-11-26.md).

## [2026-11-27] review | Preemption trigger and compute/memory-bound direction right first try; block_size vs block_bytes in own words (guided); "prefill moves no data" new miss
New picture [block-size-model-shelf](assets/block-size-model-shelf.svg); kitchen / HBM vs SRAM table added to [memory-bound-and-batching](concepts/memory-bound-and-batching.md). See [journal/2026-11-27.md](journal/2026-11-27.md).

## [2026-11-30] review | Monday: preempted blocks → free queue right first try; traps 1 / 4 spotted; self-preempt and `block_bytes` missed via traps; Q7 flagged rusty
New pictures [prefill-vs-decode-move-vs-math](assets/prefill-vs-decode-move-vs-math.svg), [chunked-prefill-4-steps](assets/chunked-prefill-4-steps.svg). See [journal/2026-11-30.md](journal/2026-11-30.md).

## [2026-11-30] schema | Trap rule + Chinese version up front
Learner's idea; added to [LEARNING_PROTOCOL.md § 3](LEARNING_PROTOCOL.md) and a trap log in [MISTAKES.md](MISTAKES.md).

## [2026-11-30] learn | p50 vs p99 latency (new; not yet understood) + daily-work map + #64281 status
New page [p50-vs-p99-latency](concepts/p50-vs-p99-latency.md); pictures [p50-vs-p99-sorted](assets/p50-vs-p99-sorted.svg), [ai-infra-daily-work-map](assets/ai-infra-daily-work-map.svg) (in [SKILL_MAP](SKILL_MAP.md)); PR status in [contributions](contributions/README.md). See [journal/2026-11-30.md § Part 4](journal/2026-11-30.md).

## [2026-12-01] review | p50 vs p99 understood (Q1b first try); formula recall missed `layers`; weight-quant trap missed; overload → consolidation
Synced late (on 12-04) from project memory. See [journal/2026-12-01.md](journal/2026-12-01.md).

## [2026-12-04] review | Restart after 2 days off: formula right first try; FCFS victim ≠ requester right first try; weight vs KV quant egg-size miss → fill-in right
New picture [weight-quant-vs-kv-quant](assets/weight-quant-vs-kv-quant.svg) in [kv-cache-memory](concepts/kv-cache-memory.md). See [journal/2026-12-04.md](journal/2026-12-04.md).

## [2026-12-07] review | 3/3 right, traps 2/2 (weight quant 4-bit, FCFS self-preempt); free-recall gap → 3-drawer map + request story
New picture [recall-map-three-questions](assets/recall-map-three-questions.svg); new rules in [LEARNING_PROTOCOL § 3](LEARNING_PROTOCOL.md) (free recall first; one simple + natural rephrase). See [journal/2026-12-07.md](journal/2026-12-07.md).

## [2026-12-07] schema | Job-first goal; Colab gate dropped; 4-week public project
Learner's decision. [CURRENT.md § 4-week public project](CURRENT.md); new rules in [LEARNING_PROTOCOL § 3](LEARNING_PROTOCOL.md) (interview answer format, learn by running).

## [2026-12-07] review | Connect topics: request journey + knob ripple; `max_num_seqs` ripple 2 Miss + 1 Partial → right (guided)
New pictures [one-request-journey](assets/one-request-journey.svg) (in [components](components/README.md)), [knob-ripple-three-drawers](assets/knob-ripple-three-drawers.svg) and [decode-step-3-vs-4-users](assets/decode-step-3-vs-4-users.svg) (in [max-num-seqs](concepts/max-num-seqs.md), [memory-bound-and-batching](concepts/memory-bound-and-batching.md)). See [journal/2026-12-07.md § Part 4](journal/2026-12-07.md).

## [2026-12-07] review | Session end — next session continues the knob ripple (learner liked it)
See [CURRENT.md § Next session](CURRENT.md).

## [2026-12-09] review | Q4 token budget Partial; system integration gap → continuous request journey
Shorter mixed steps for existing decode users understood with guidance; Week 1 config shown, prediction and GPU run still open. Keep job-first plan and no mastery gate. See [journal/2026-12-09.md](journal/2026-12-09.md), [CURRENT.md](CURRENT.md), and [LEARNING_PROTOCOL.md](LEARNING_PROTOCOL.md).

## [2026-12-10] review | TPOT direction Miss; chunked prefill trade-off correct in guided context
Resume the token-budget exercise; Week 1 remains open. Learner prefers concept review before linking. GitHub timing restriction canceled: sync directly on request. See [journal/2026-12-10.md](journal/2026-12-10.md), [CURRENT.md](CURRENT.md), and [LEARNING_PROTOCOL.md](LEARNING_PROTOCOL.md).

## [2026-12-14] review | Engine step, batch-token cap, remaining budget and mixed prefill/decode
Guided latency trade-offs and batch sizes correct; step-count miss corrected. No formal pass or GPU run. See [journal/2026-12-14.md](journal/2026-12-14.md), [CURRENT.md](CURRENT.md), and [REVIEW_QUEUE.md](REVIEW_QUEUE.md).
