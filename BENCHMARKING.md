# Benchmarking notes from a Strix Halo box

Field notes from beta-testing Gyro Engine on a 128 GB Strix Halo machine —
what we measured, the traps that silently corrupt benchmark numbers, three
reproducible issues, and one open question. Everything below was measured on
`0.1.0-beta.13` (engine `b9df5ca`) and re-checked on `0.1.0-beta.14`
(engine `11faa11`) where noted.

**Test box:** Ryzen AI MAX+ 395 / Radeon 8060S (gfx1151), 128 GB unified,
AMD Ryzen AI Developer Platform image. Docker route (headless),
`Qwen3.8-Flash-Next AP-Q4_K_XL` with the shipped MTP drafter, ctx 65536.

## Headline numbers

| measurement | value |
|---|---|
| decode, concurrency 1 / 2 | ~50 / ~46 tok/s |
| TTFT p95, concurrency 1 / 2 | 1240 ms / 8385 ms |
| prefill (unique prompts) | ~600 tok/s @ 624 tok prompt, ~890 @ 2.3K, ~810 @ 9K |
| model load (warm page cache) | ~18–45 s for 101.1 GB |

Quality (n=20 per suite, temperature 0): ifeval 0.800 strict, mmlu-pro 0.857,
gsm8k 0.950, bbh-chat 0.938, BFCL v4 0.917, single-tool and irrelevance
categories 12/12 each. Full runs and method in our fleet harness; happy to share.

## Traps that corrupt benchmark numbers

1. **The MTP drafter is on by default.** The app sends `draft: true`, and an
   engine load request without the field also drafts. To measure without it,
   load with `"draft": false`. On this box the drafter is worth **+71% decode**
   (49.9 vs 29.2 tok/s median, n=5 each) and is **output-identical at
   temperature 0** across every suite we ran — so on/off comparisons measure
   speed only, not quality.

2. **Repeated prompts skip most of prefill.** The engine caches the
   prompt-prefix KV, so a benchmark that reuses the same prompt text reports
   prefill numbers up to ~8× too high (we saw "6600 tok/s" before checking).
   Give every request a unique leading run of tokens.

3. **Reasoning consumes the generation budget.** With a small `max_tokens`,
   this model can spend the entire budget inside `reasoning_content` and emit
   no answer and no tool call. Benchmark harnesses need generous budgets, and
   graders must read `content` or `reasoning_content` (first non-empty).

4. **Tool names must match `[a-zA-Z0-9_-]{1,64}`** — the API rejects names
   containing dots, which BFCL-style harnesses must translate
   (`math.round` → `math_round`) and score with the usual underscore-to-dot
   mapping.

## Reproducible issues

### 1. A tool call can surface as text instead of `tool_calls`

Reproduced on beta.13 **and beta.14**, deterministic at temperature 0.

The model's `tokenizer.chat_template` trains it to emit tool calls as a
`<function=…><parameter=…>` block wrapped in `<tool_call?>`. In some turns it
instead emits a short prose preamble followed by a **bare** block — and the
engine returns that in `content` with `tool_calls: []`:

```
content: "I’ll create a backup first, then remove the privacy-sensitive columns.

<function=database_create_backup>
<parameter=db_name>
employees
</parameter>
<parameter=backup_location>
/backups/employees_personal_data
</parameter>
<parameter=timestamp>
True
</parameter>
</function>
"
tool_calls: []
finish_reason: "stop"
```

The same request retried without the preamble returns fully structured
`tool_calls`, so the parser handles the block on its own but not
prose + bare block. Full request JSON available on request.
Two possible fixes come to mind: tolerate the bare block after prose, or fail
loudly (a surfaced parse error beats a silently swallowed tool call).

### 2. An aborted load can pin the GPU memory window (beta.13)

Observed once, deliberately reproduced: several `models/load` calls, some
aborted while a previous instance still existed, left **108.2 GiB of GTT
pinned with `instances: []`** — the engine reports nothing loaded, yet
`mem_info_gtt_used` stays at 108.2 GiB and no new model fits. A container
restart does not clear it; a host reboot does.

Workaround we now use everywhere: **unload → wait for `instances: []` and
memory to return → load**, never `evict: true` on its own (the evict path
briefly needs both instances resident — ~2 × 72 GB on a 128 GB box).

### 3. Anonymous Hugging Face downloads are the slow path

Anonymous downloads trigger HF's rate limiting (`x-hf-warning: unauthenticated`):
~15 MiB/s and stalls under concurrency, vs 55–79 MiB/s single-stream with a
token. Registering one is a one-liner and worth documenting prominently for
testers downloading 90+ GB models:

```sh
curl -s -X PUT -H 'content-type: application/json' \
  -d '{"token":"hf_…"}' http://127.0.0.1:8090/engine/v0/config/hf_token
```

## One question: the "from the context" drafting source

The per-request stats line reports a second drafting source next to the MTP
drafter — `from the context: N rounds` — and in everything we have run it
reads **0**. The model file carries the metadata for it
(`qwen4exp.ple.ngram_size = 3`, `qwen4exp.ple.heads_per_ngram = 8`, PLE table
embedded), and the engine loads the head packs. We could not switch the source
on with any of: `GYRO_QFN_REPLAY` (1/2/true), `GYRO_QFN_LOOKUP`,
`GYRO_QFN_DRAFT_RULE` (1/2/3), `GYRO_PLE`, `GYRO_QFN_MTP_FILL`, or the load
options `packs` / `warm_packs` — including on a prompt that repeats one
trigram pattern twelve times and asks for its continuation, where the MTP
drafter itself reaches 94% acceptance (beta.14: 772 draft rounds, all MTP,
`from the context: 0`).

Is that source reachable for `qwen4exp`/AP models in this beta? If it is not
wired yet, it looks worth wiring: this engine is memory-bandwidth-bound
(~5.2 GB read per decoded token ≈ the LPDDR5X ceiling), so any extra accepted
draft is nearly free throughput, and a context-lookup source could draft whole
repeated spans per round on grounded/agentic work.

## What already works well

Worth saying: the Docker route ran first-try on a headless box;
`/engine/v0/machine/check` is genuinely useful; the drafter is
output-preserving; and across ~40 engine-knob configurations we could not beat
the shipped defaults for decode or prefill — the tuning surface we probed
(draft depth, prefill tile/stages/xdirect, flash-attention variants, expert
selection, AP-format kernels) was neutral-to-worse everywhere. The defaults
appear already tuned for gfx1151 on this class of model.
