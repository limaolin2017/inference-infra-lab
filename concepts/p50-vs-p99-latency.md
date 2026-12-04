# p50 vs p99 latency — normal user vs unlucky user

**Status:** taught 2026-11-30. Re-explained 12-01: Q1b ("docs all the time → 600, 30, 600, 30, 600 → p50?") **right first try, no hint** — p50 rises because more than half are slow; chunked prefill on → p99 drops, p50 unchanged (cc right). Understood (guided). Formal pass: none.
**Main path:** measurement of the whole path (Request → Scheduler → … → GPU). Main line item 4 (benchmark / profiling); also used by item 2 (TTFT vs TPOT).
**Related:** [ttft-vs-tpot](ttft-vs-tpot.md) · [model-runner-inputs-and-chunked-prefill](model-runner-inputs-and-chunked-prefill.md) · [max-num-seqs](max-num-seqs.md)

![10,000 words sorted: p50 in the normal part, p99 in the slow tail](../assets/p50-vs-p99-sorted.svg)

## Why it matters at work

Teams don't report "TPOT is 40 ms". They report **p50 and p99**. Latency targets (SLOs), dashboards and benchmark reports all use them. The first Colab run will report them too.

## Three lines

- **p50** = sort all requests (or tokens), take the middle one → what a **normal** user feels.
- **p99** = only 1 in 100 is slower → what the **unlucky** users feel.
- The **average** mixes both and hides problems. Infra teams watch p99.

**Analogy:** metro trips. p50 = your usual trip. p99 = the day the train stops in the tunnel.

## Worked case (Q1, 11-30)

100 chat users for 1 minute → ~10,000 words. Chunked prefill **off**. A 10,000-token document arrives 2 times; each time one step takes ~300 ms and all 100 users wait → 200 slow words (2%). Sorted: the 200 slow words sit at the very end → **p99 jumps** (~300 ms), **p50 does not move** (~35 ms).

## Open (12-01: link to chunked prefill and Q1b answered — see journal/2026-12-01.md)

- **Link to chunked prefill** (learner asked): chunked prefill / a lower `max_num_batched_tokens` removes the rare very long steps → p99 TPOT drops; p50 barely changes. The cost is the long prompt's own TTFT.
- **Q1b:** if documents arrive all the time (most steps slow), does p50 rise too? Why?
- Next concepts in the same area: throughput vs latency, goodput / SLO, queue depth and KV cache usage (see [SKILL_MAP § Daily-work map](../SKILL_MAP.md)).
