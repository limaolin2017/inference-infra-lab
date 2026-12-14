# Questions — what the learner asked

**Purpose:** a question shows what was unclear. Log every learner question with its topic, so unclear areas show up next to [MISTAKES.md](MISTAKES.md). Double backup: this file + project memory.
**Started:** 2026-11-23.

## Infra questions

| Date | Question (learner's words, short) | Topic | Answer in |
| --- | --- | --- | --- |
| 11-23 | `prepend` 的中文是啥? | Scheduler: `prepend_request` | [scheduler](components/scheduler.md) |
| 11-23 | components 不是组成部分吗? 中文叫啥? | Repo / wording | [components/](components/README.md) |
| 11-23 | 这是在考哪个知识点? (KV bytes per token) | KV memory formula | [kv-cache-memory](concepts/kv-cache-memory.md) |
| 11-23 | 为啥这里要乘以 2? | KV formula: K and V | [kv-cache-memory § Why × 2](concepts/kv-cache-memory.md) |
| 11-23 | KV heads 和 KV cache 的区别? | KV heads vs KV cache | [kv-cache-memory](concepts/kv-cache-memory.md) |
| 11-23 | 我不知道 Llama-3-8B 的架构，怎么算? | Finding `config.json` fields | [kv-cache-memory](concepts/kv-cache-memory.md) |
| 11-23 | 为啥要换算成 KB? | Units (bytes vs GB) | journal 11-23 |
| 11-23 | 如果有 4 个用户，为啥不是乘以 4? | Capacity: need vs fix | [kv-cache-memory § Fit more users](concepts/kv-cache-memory.md) |
| 11-23 | 模型权重缩小就是量化吗? | KV cache vs weight quantization | [kv-cache-memory § Fit more users](concepts/kv-cache-memory.md) |
| 11-23 | 什么叫做 check B? (asked **3×**, in Chinese) → the letter label does not stick; use full names (容量估算 / 延迟检查 / 运行前预测) | Colab gate | [CURRENT.md § Colab gate](CURRENT.md) |
| 11-23 | TTFT 除了 memory-bound，还有一个是什么 bound? (forgot) | TTFT vs TPOT: compute vs memory | [ttft-vs-tpot](concepts/ttft-vs-tpot.md) |
| 11-23 | 什么是延迟检查? (after the rename — the gate idea itself is unclear) | Colab gate / latency | [CURRENT.md § Colab gate](CURRENT.md) |
| 11-23 | 明天会学什么新概念? | Plan → `max_num_seqs` | [CURRENT.md](CURRENT.md) |
| 11-23 | 为啥学过了又要学一遍? (chunked prefill) | Learning method | journal 11-23 |
| 11-23 | 我的理解对不对? 这个图没看懂，用中文解释 (max_num_batched_tokens picture) | `max_num_batched_tokens` | [ttft-vs-tpot](concepts/ttft-vs-tpot.md) |
| 11-23 | 为什么 50 个用户权重只读一次，KV cache 要读 50 次? | Batching: weights shared, K/V per user | [ttft-vs-tpot](concepts/ttft-vs-tpot.md), [memory-bound-and-batching](concepts/memory-bound-and-batching.md) |
| 11-24 | 为什么是计算 prefill 而不是加载? prefill 不是只做一次吗? | Prefill computes vs decode reads | [ttft-vs-tpot](concepts/ttft-vs-tpot.md), journal 11-24 |
| 11-24 | 原来的问题是啥来着? (lost track after 2 side questions) | Learning flow | journal 11-24 |
| 11-24 | 为啥 decode 是 memory 瓶颈呢? | Decode memory-bound (all weights moved for 1 token) | [memory-bound-and-batching](concepts/memory-bound-and-batching.md) |
| 11-24 | FCFS 是啥意思? | Scheduler policy: First-Come, First-Served | [scheduler](components/scheduler.md) |
| 11-24 | KV formula: 最后乘 16 还是多少? | Bits vs bytes | [kv-cache-memory](concepts/kv-cache-memory.md) |
| 11-24 | 缺的部分能记下来吗? 新文件还是已经有了? | Repo / where notes live | [max-num-seqs](concepts/max-num-seqs.md) |
| 11-24 | 答不完整的地方也要存一个文件吗? 有必要吗? | Mistake tracking → decided: Miss / Partial split + tag G | [MISTAKES.md](MISTAKES.md) |
| 11-24 | slot_mapping 不是学过么? 对齐目标看看 gap | Learning plan / `slot_mapping` | journal 11-24 part 2 |
| 11-24 | Which one is read, which one is written? 这个是啥意思? | `slot_mapping` vs Block Table | [block-table-and-slot-mapping](concepts/block-table-and-slot-mapping.md) |
| 11-24 | 能画图解释吗? 多图少字 (what / who for `slot_mapping`) | `slot_mapping` roles | [slot-mapping-who-builds-uses](assets/slot-mapping-who-builds-uses.svg) |
| 11-24 | 对照 nano-vllm 总共几大块? 掌握了几块? | Progress | [nano-vllm-progress](assets/nano-vllm-progress.svg) |
| 11-24 | 目前复习了哪些、新学了哪些? | Recap | journal 11-24 |
| 11-24 | 讲讲 `allocate_kv_cache` | KV budget at startup | [kv-cache-memory](concepts/kv-cache-memory.md) |
| 11-24 | `gpu_memory_utilization` 和 `allocate_kv_cache` 有啥关系? | Input vs function | [kv-cache-memory](concepts/kv-cache-memory.md) |
| 11-24 | 什么是 `block_bytes`? | Block size in bytes | [kv-cache-memory](concepts/kv-cache-memory.md) |
| 11-24 | `block_size` 和 `block_bytes` 有啥区别? (asked again after 2 explanations) | Count vs size | [block-size-vs-block-bytes](assets/block-size-vs-block-bytes.svg) |
| 11-24 | bytes 啥意思? 盒子大了蛋就更大吗? | Units; direction egg → carton | journal 11-24 part 4 |
| 11-26 | 什么意思? / 没看明白 / 你的问题是什么? (FCFS question asked mid-scenario, 3×) | Question format: setup missing | journal 11-26 |
| 11-26 | 第二个问题是什么? 因为你不是说了 FCFS 吗? | FCFS → who is preempted | [scheduler](components/scheduler.md) |
| 11-26 | 为什么要把一个 request 踢出去? | Why preempt: running request needs a block, none free | [scheduler](components/scheduler.md) |
| 11-26 | A 是哪来的? → 你先把这个题前提给我讲清楚 | Question format: give the premise first | journal 11-26 |
| 11-26 | Kick out 啥意思? 是 A、B、C 中间要踢一个出去吗? | Preemption = one running request leaves | [scheduler](components/scheduler.md) |
| 11-26 | (twist B, C, A) 啥意思? 你的问题是啥? | Who is preempted when the requester is last | [scheduler](components/scheduler.md) |
| 11-27 | 你的问题是啥意思? "What must they do first and why?" 是什么意思? | Why a preempted request recomputes (question wording) | journal 11-27 |
| 11-27 | 一个请求可以用好几个 blocks 对吧? (after the widget) | Block basics: one request, many blocks | [kv-cache-memory § block_size vs block_bytes](concepts/kv-cache-memory.md) |
| 11-27 | (feedback) 交互图没体现出不同模型的 block bytes 不一样 | `block_bytes` depends on the model too | [block-size-model-shelf](assets/block-size-model-shelf.svg) |
| 11-27 | 这现在是算复习完了吧? | Session close | journal 11-27 |
| 11-30 | decode 阶段应该是 compute bound 吧? 是不是你写反了? (doubted a right answer) | Compute- vs memory-bound | [prefill-vs-decode-move-vs-math](assets/prefill-vs-decode-move-vs-math.svg) |
| 11-30 | (idea) 在问题里设一些 trap，看我能不能识别 | Learning method → trap rule | [MISTAKES.md § Trap log](MISTAKES.md), [LEARNING_PROTOCOL](LEARNING_PROTOCOL.md) |
| 11-30 | 没看懂你这个问题是啥意思…模型量化了，空间更少了，然后呢? → 用中文再翻译 (Q7, 2×) | Weight quantization → KV cache | [kv-cache-memory](concepts/kv-cache-memory.md), journal 11-30 |
| 11-30 | 刚才那个回答不精确，把精确答案给我，中文 (Q7) — and "Q7 有点生疏，记下来" | Weight quant vs KV cache quant | journal 11-30 § Part 2 |
| 11-30 | 你再给我一遍中文看看 (Q8 fill-in) | Prefill / decode verbs | journal 11-30 |
| 11-30 | 我刚才不是已经回答了吗? · "Why does that help A?" 这是啥意思? | Chunked prefill: same step, shorter steps | [chunked-prefill-4-steps](assets/chunked-prefill-4-steps.svg) |
| 11-30 | 什么公式? 什么公式? (FP8 question) | KV per-token formula recall | [kv-cache-memory](concepts/kv-cache-memory.md) |
| 11-30 | (trap spotted) 你改 KV cache 和权重没关呀，权重不会变成 8 GB 吧? 你没说它之前是什么 | KV cache quant vs weights | journal 11-30 |
| 11-30 | 今天有没有简单的新知识点，符合成为 AI infra engineer 的目标? | Plan → p50 vs p99 | [p50-vs-p99-latency](concepts/p50-vs-p99-latency.md) |
| 11-30 | 我没看懂第一个问题为什么选 P99 | p50 vs p99 | [p50-vs-p99-sorted](assets/p50-vs-p99-sorted.svg) |
| 11-30 | 这和 chunked prefill 有啥关系? (answer on 12-01) | p99 TPOT vs chunked prefill | [p50-vs-p99-latency § Open](concepts/p50-vs-p99-latency.md) |
| 11-30 | 社区有没有人转行 AI infra 的经验分享 / 手册? gap 在哪? 怎么贡献? 知识够不够? | Career / contribution | journal 11-30 § Part 4 |
| 11-30 | 给我 #64281 的 link · 所以有人 review 了吗? 对吗? · 他的 comment 是啥? · 下一步怎么办? · 你打开 #66049 看一下 | Own PR status | [contributions](contributions/README.md) |
| 11-30 | 回归主线: gap 在哪, 下一步? · 基于真实日常工作画一张有 / 缺的图 · 社区有没有日常工作的真实分享? 图还差什么? | Daily-work map | [SKILL_MAP § Daily-work map](SKILL_MAP.md) |
| 12-01 | 这俩参数啥意思, 延迟吗? (p50 / p99) | p50 / p99 are measurements, not knobs | [p50-vs-p99-latency](concepts/p50-vs-p99-latency.md) |
| 12-01 | p50 是 50% 的 token 吐出速度? | p50 = median after sorting | [p50-vs-p99-latency](concepts/p50-vs-p99-latency.md) |
| 12-01 | KV heads 是啥? 8 个 KV heads = 8 组 K/V? · layers 是啥? transformer layer vs attention layer? transformer = attention? | KV formula factors | [kv-cache-memory](concepts/kv-cache-memory.md), journal 12-01 |
| 12-01 | 学太多没消化 — 先别学新的，帮我串起来 | Learning flow (consolidation) | journal 12-01 |
| 12-04 | 学到哪了，复习一下 (2 days off) | Progress | journal 12-04 |
| 12-04 | 这个 (per-token K/V formula) 在工作中能用上么? | Real-work use of the formula | journal 12-04 |
| 12-04 | 没看懂第二问，能用中文解释吗? | Question wording (Q2) | journal 12-04 |
| 12-04 | 我已经错了五次了么? | Mistake count (weight vs KV quant) | [MISTAKES.md](MISTAKES.md) |
| 12-04 | 鸡蛋指的是 token 吗? | Egg = one token's K/V | [kv-cache-memory](concepts/kv-cache-memory.md) |
| 12-07 | 今天来复习一下，看看进度 | Progress | journal 12-07 |
| 12-07 | 想回忆的时候回忆不起来学过什么知识点，为什么? | Learning method: free recall vs cued recall | journal 12-07 § Part 2, [recall-map](assets/recall-map-three-questions.svg) |
| 12-07 | 你问我问题我反而能答对，自己回忆却不行，这很诡异，为啥? (2nd time, new words) | Same — hash-map analogy: question = key; free recall needs a key list | journal 12-07 § Part 2 |
| 12-07 | Help me connect them all together — any idea? | Connecting topics → request journey + knob ripple | [one-request-journey](assets/one-request-journey.svg), [knob-ripple](assets/knob-ripple-three-drawers.svg) |
| 12-07 | Read microgpt, then the Little Book of llm.c? What's the difference? | Reading choice (core GPT vs C/CUDA training) | journal 12-07 § Part 4 |
| 12-07 | My first main goal is finding an infra job, not understanding everything | Priority change → job-first | [CURRENT.md](CURRENT.md) |
| 12-07 | Help me evaluate my gap, my goal and the next step | Gap / plan → 4-week public project | [CURRENT.md](CURRENT.md) |
| 12-07 | What are the "drawers"? (asked again within the hour) | 3-drawer map — free-recall gap | [recall-map](assets/recall-map-three-questions.svg) |
| 12-07 | The jobs you listed are not valid | Feedback: examples were US / possibly closed → proper search in Week 4 | journal 12-07 § Part 4 |
| 12-07 | When you said "interviewers ask about trade-offs", did it come from community interview reports? | Source check — no; searched afterwards | journal 12-07 § Part 4 |
| 12-07 | "trade-offs, hands-on experience, hands-on follow-ups" — 中文解释一下 | Interview answer format → saved as a preference | [LEARNING_PROTOCOL § 3](LEARNING_PROTOCOL.md) |
| 12-07 | 没看懂这一步 (each decode step reads every user's K/V) | Decode step / `max_num_seqs` mechanism | [max-num-seqs](concepts/max-num-seqs.md), [decode-step bar](assets/decode-step-3-vs-4-users.svg) |
| 12-09 | 重新阅读 repo，看目前进度和 gap | Progress audit / job-first plan | [journal 12-09](journal/2026-12-09.md) |
| 12-09 | 我有点懵，搞不清楚变快变慢的关系，慢点儿讲 | Token budget → mixed-step latency → TTFT/TPOT | [journal 12-09](journal/2026-12-09.md) |
| 12-09 | 忘了 chunked prefill；学了很多概念，但拼不到一起去；还没理解它们如何一起工作 | System integration; continuous request journey | [journal 12-09](journal/2026-12-09.md), [LEARNING_PROTOCOL](LEARNING_PROTOCOL.md) |

## English questions

| Date | Question | Answer |
| --- | --- | --- |
| 11-23 | Why "How many tokens fit?" and not "does fit"? | "How many tokens" is the subject → no *do* |
| 11-23 | What does "1 KB = 1,024 bytes" mean here? | Convert bytes to KB: ÷ 1,024 |
| 11-23 | "knob" 中文是啥? | 旋钮 → in infra: a setting you can tune (可调参数) |
| 11-24 | FCFS stands for? | First-Come, First-Served (先来先服务) |
| 11-24 | (word fixes) print → **preempt**; preview → **prefill**; max number sequence → **max num seqs**; slope mapping → **slot mapping**; Gateway Cache → **KV cache**; shift → **shelf**; kiwi heads → **KV heads**; head demand → **head_dim** | — |
| 11-24 | carton 中文是啥? | 纸盒; egg carton = 鸡蛋盒 |
| 11-26 | Kick out 啥意思? | 踢出去 (here: preempt) |
| 11-26 | (word fix) QV cache → **KV cache** | — |
| 11-27 | (word fixes) block bias → **block bytes**; preview → **prefill** (3×, also 11-24); pull request → **prompt**; spcaes → **slots**; rounding → **running** | — |
| 11-30 | (word fixes, part 4) Git → **gap**; 艺术贡献 → **issue / PR contribution**; "10 个 vLLM issue" → what counts is **merged PRs** | — |
| 11-30 | (word fixes) tramp → **trap** (tramp = 流浪汉); preview → **prefill** (again); QA → **K/V**; Kiwi Cash / KVK → **KV cache**; "多放两倍" → **about twice as many tokens** | — |
| 12-04 | (word fixes) dim → **head_dim**; preemp → **preempted**; "L 的最前面" → **the front of the waiting queue** | — |
| 12-07 | (word fixes) cuz → **because** (at work); "rather KV cache" → **not the KV cache**; shechduler → **Scheduler**; 分配 → **schedule / assign**; ttof → **TPOT**; agres → **knobs**; run queue → **`running`**; preempt → **preemption** (noun); max num seques → **`max_num_seqs`**; thats → **that's** | — |
| 12-07 | "I prefer natural English and simple English both" → then "No, use simple and natural in one sentence" | Rule: rephrase as **one sentence that is both simple and natural**, not two versions |

## Confidence checks ("对吗? / 我的理解对吗?")

When the learner ends with "对吗?", confidence is low, even if the answer is right. **Right + 对吗 = right but unsure → re-check on a later day.** Added 2026-11-23 (learner's idea).

| Date | Learner's claim (short) | Result | Re-check |
| --- | --- | --- | --- |
| 11-23 | `kv_cache_manager` gives out / takes back blocks; Scheduler asks it — 对吧? | Right | 11-24 |
| 11-23 | No blocks for new C → C waits; or Scheduler may preempt running B to let C in — 对吗? | Partial (new request never preempts in FCFS) | 11-24 |
| 11-23 | 32 × 8 × 128 × 2 — 对吗? | Partial (missed the K/V 2) | 11-24 |
| 11-23 | 2 × 32 × 8 × 128 × 16 — 对吗? | Partial (bits, not bytes) | 11-24 |
| 11-23 | You are teaching me a rough estimate, like memory for 4K tokens — 对吗? | Right | — (meta) |
| 11-23 | 4 users → × 4 — 对吧? | Miss (need, not fix) | 11-24 |
| 11-23 | Shrinking weights = quantization — 对吗? | Right (+ KV cache quantization too) | 11-24 |
| 11-23 | 10,000-token prompt → TTFT slow, must prefill 10,000 tokens — 对吧? | Right | 11-24 |
| 11-23 | K/V read 50× because it depends on cache hits — 我的理解对吗? | Partial (K/V is per-user data) | 11-24 |
| 11-23 | Each user's K/V is only theirs and different, so it's read 50 times — 对吧? | Right (after explanation) | 11-24 |
| 11-23 | Same step = prefill chunk and decode are one block — 对吗? | Partial: one batch / one GPU pass, not one KV block | 11-24 |
| 11-23 | More steps → whole prefill later → TTFT slower; prefill a piece, decode a piece… — 对吧? | Reason right; "alternating" still wrong (same step) | 11-24 |
| 11-23 | Long-prompt TTFT gets slower with chunking — 吧? | Partial (right conclusion; reason missing: more steps, shared with decode) | 11-24 |
| 11-23 | Chunked prefill = split prefill into fixed-size pieces, like 8 or 2 — 我记得好像? | Partial (chunk size comes from the per-step token budget; missed the key point: chunks share a step with decode tokens) | 11-24 (new lesson) |
| 11-23 eve | In decode, does every token reload the prefill's K/V? | Mostly right (+ tokens made so far) | 11-24 ✅ (re-asked as "TPOT loads prefill's K/V") |
| 11-23 eve | 因为 prefill 计算很大，每次 token 加载的内容越来越长 — 对吗? | Miss (side-by-side, not cause → effect) | 11-24 ❌ again (Q1 pt 2) → restated right |
| 11-24 | TPOT is decode, so it loads the K/V prefill already computed — 对吗? | Right (+ tokens made so far) | later |
| 11-24 | Chat users' old K/V read is unrelated; the knob only affects new users' prefill — 对吗? | Right (guided) | 11-25 |
| 11-24 | Moving all weights from VRAM depends on memory bandwidth — 是吗? | Right | — |
| 11-24 | Batch 1 → 50 decode → closer to compute-bound — 对不对? | Right (wavered; still mostly memory-bound) | later |
| 11-24 | D's blocks go to the free queue, not held — 对吧? | Right (guided) | 11-25 |
| 11-24 pt 2 | Fewer running requests → less K/V to read; 这应该是 decode 阶段吧? | Right (TPOT = decode) | later |
| 11-24 pt 4 | vLLM has a % of GPU memory setting, fixed once set — 对吧? | Right | later |
| 11-24 pt 4 | config.json is the model's, block_size is vLLM's — 对吧? | Right (guided) | 11-25 |
| 11-24 pt 4 | Two things limit the carton: block_size and block_bytes — 对吗? | Partial (`block_bytes` is a result) | 11-25 |
| 11-26 | A, B, C running, D comes, so one of A, B, C must be kicked out — 对吗? | **Miss** (2nd time; new requests never preempt) | next session |
| 11-26 | A needs a block for its next token, pick one of A, B, C; D unrelated — 对吗? | Right (guided) | next session |
| 11-26 | KV quantization → the `bytes` factor changes — 吗? | Right | later |
| 11-26 | Weight quantization → "权重被量化了吧?" | Partial → right with the box hint | next session |
| 11-27 | X first keeps going, Z last… 有可能会踢出去自己吧，我忘了 | Right, unsure | later day |
| 11-27 | 一个请求可以用好几个 blocks 对吧? | Right | — |
| 11-27 | Prefill moves weights once; decode keeps moving K/V — 对吧? | Mostly right (guided): + prefill computes many tokens; decode moves weights every step too | next session |
| 11-30 | decode 应该是 compute bound 吧? 你写反了? | Miss on the doubt (first answer was right) | next session |
| 11-30 | `block_bytes`: block size 我能决定，后面那个由模型决定吧? | Right (guided) | next session, no picture |
| 11-30 | R 需要更多空间，会把自己 preempt 掉，对吧? | Right (guided) | next session |
| 11-30 | Weight quant → per-token K/V 由模型决定，应该是 B 吧? 我记得是 | Right (+ `bytes` = KV cache dtype) | next session |
| 11-30 | A 读的 K/V 还是会增长 — 这是一个 trap，对吧? | Right | — |
| 11-30 | 切块对 A 好: 同时进行，更快，对吧? | Right idea (reason: each step shorter) | later day |
| 11-30 | 我之前提交的 PR 已经有人 review 了吗? 对吗? | No — draft, only one non-maintainer comment | — |
| 12-01 | Chunked prefill on → p50 unchanged, p99 drops — 对吗? | Right | — |
| 12-01 | p99 = slowest 1%; off → reaches 600 ms — 对吗? | Right (600 was an example) | — |
| 12-01 | p50 = sort, take the middle = median — 对吗? | Right | later day |
| 12-01 | 1 token = 1 egg = head_dim × 2 × KV heads × bytes — 对吗? | Partial (missed `layers`) | 12-04 ✅ (formula right) |
| 12-04 | 权重变小，不影响 token 的 kv cache — 对吧? | Right | later day, with a trap |
| 12-04 → 12-07 | (re-check with a trap) weights → 4-bit, egg smaller? | **Right, trap spotted** | — |
| 12-07 | 知识点太碎了，we cannot connect them together, right? | Right (+ no starting point) | — |
| 12-07 | 会把 D 踢出去吧? (FCFS trap) | Right | — |
| 12-07 | `max_num_seqs` ↑: 计算资源够吗 / who runs 没变化 / prefill 压力变大 → decode 变慢，对吗? | Miss, Miss, Partial | next session (reverse case) |
| 12-07 | 人多了 → KV cache 得多搬一次 → TPOT 变慢，对吗? | Right (guided; "every step") | next session, no picture |

**Pattern:** 14 confidence checks on 11-23: 4 right, 9 partial, 1 miss. Even the right ones need a re-check. 11-23 evening: 2 (1 mostly right, 1 miss). 11-24: 5, all right (2 guided). 11-26: 4 (2 right, 1 partial, 1 miss). 11-27: 3 (2 right — 1 unsure, 1 mostly right). 11-30: 6 (4 right — 3 guided, 1 right idea, 1 miss on a doubt). 12-01: 4 (3 right, 1 partial). 12-04: 1 (right). 12-07: 4 (3 right, 1 Miss/Partial).

**11-24 re-check of the 11-23 rows:** `kv_cache_manager` role ✅ · missing K/V 2 ✅ · bits vs bytes ❌ · shrinking weights = quantization ✅ · K/V read per user ✅ · long prompt → slow TTFT ✅ (implicit) · chunked prefill one step ✅ (first token ±1 step) · new C preempts B — not re-asked (11-26: ❌ again as "D comes") · 4 users → × 4 — not re-asked.

## Unclear areas (from questions)

- **KV memory formula** (5 questions on 11-23): what each factor means, where the numbers come from.
- **Batching / what is shared** (1, plus 2 mistakes in [MISTAKES.md](MISTAKES.md)).
- **Compute vs read, and what limits TTFT / TPOT** (2 questions on 11-24, plus 3 mistakes): prefill computes, decode reads — 先算后读.
- **What "bound" means** (11-27): thought prefill moves no data; both phases move data, the bound is whichever takes longer. HBM vs SRAM named as fast / slow "compute" instead of storage.
- **Question wording** (11-30): Q7, Q8, Q10c, Q11 needed Chinese or a re-split → give the Chinese version up front for multi-part questions.
- **Weight quant vs KV cache quant** (11-30): Q7 asked 3× (meaning, Chinese, exact answer); learner flagged it as rusty. 12-04: needed Chinese again; asked what "egg" means and how many times it was wrong.
- **Why it matters at work** (12-04): asked whether the formula is used on the job — explain the work use before quizzing.
- **`max_num_seqs` / decode step** (12-07): "没看懂这一步" — the per-step K/V read is not yet intuitive.
- **Free recall** (12-07, asked twice): can answer cued questions but cannot list what was learned → topics stored without a map / starting point. Fix: 3-drawer map + request story at the start of each session.

## 2026-12-14 — Oral review clarification and confidence checks

| Date | Question / check | Topic | Answer in |
| --- | --- | --- | --- |
| 12-14 | A/B use two tokens, four remain, right? | Token budget; correct | [journal](journal/2026-12-14.md) |
| 12-14 | What does unchunked C mean? Repeat (twice) | Chunked prefill and TTFT | [journal](journal/2026-12-14.md) |
| 12-14 | max batch tokens vs prefill and token budget? Are they the same? Explain both again | Config cap vs remaining budget | [journal](journal/2026-12-14.md) |
| 12-14 | What does one round mean? GPU works continuously, why rounds? Repeat simply | Engine step and autoregressive dependency | [journal](journal/2026-12-14.md) |
| 12-14 | Can a step contain both prefill and decode? Restated all three types; correct | Mixed batches | [journal](journal/2026-12-14.md) |
| 12-14 | Prefill meaning / repeat the exercise | Prompt processing; final prefill-only answer correct | [journal](journal/2026-12-14.md) |
| 12-14 | Is the cap shared across ten steps? Why track both values? | Per-step cap vs remaining allowance; restated correctly after clarification | [journal](journal/2026-12-14.md) |
