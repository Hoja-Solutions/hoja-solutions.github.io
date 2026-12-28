---
title: "Muse Glimmer 1.5: the dense 30B that replaced Qwen4 on our card"
description: "Meta kept the network of Glimmer 1.0, retrained it, and its Artificial Analysis score went from 6 to 31, the highest of any open model under 40B. A 4-bit build trained for the format and a drafter that proposes 15 tokens at a time make a dense model fast on one GPU. What we measured, and where it still breaks."
date: 2026-12-24T12:00:00
tags: ["AI", "Open Source", "Hardware"]
---

Meta released [Muse Glimmer 1.5](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B) on December 18 under Apache 2.0. It is a dense 30B model with the same 52-layer network as Glimmer 1.0, which Meta shipped in August, and on Artificial Analysis's Intelligence Index it went from 6 to 31. No open model under 40 billion parameters scores higher. Three weeks ago we wrote that [Qwen4-35B-A3B](/blog/qwen4-35b-inkling-2-mini) was the stronger choice for agentic coding on a single card. Glimmer 1.5 has since replaced it on our workstation.

## The same network as 1.0, with new weights

Meta's developer documentation says 1.5 "keeps Muse Glimmer 1.0's text decoder architecture, with new weights, a new vision encoder, and a new chat template," and that it was distilled from Muse Wonder, Meta's hosted agent model, where 1.0 was distilled from Muse Spark.

| | |
| --- | --- |
| Parameters | 29.6B, including a 1.8B vision encoder |
| Layers | 52, in a repeating pattern of three local and one global |
| Local attention | sliding window of 2,048 tokens, with RoPE |
| Global attention | 13 layers, no position encoding |
| Attention heads | 32 query, 2 key-value, head dimension 128 |
| Feed-forward | dense SwiGLU, width 19,968 |
| Context | 1,048,576 tokens (1.0 defaulted to 128K) |
| Input | text, images, video |
| Knowledge cutoff | February 28, 2026 |

The version number undersells the change. On Meta's own runs, DeepSWE went from 4.4 to 74.1 and Terminal-Bench 4.1 from 0.5 to 34.9. We saw the same pattern in August, when [Qwen3.8-27B](/blog/qwen38-27b-local) gained fourteen index points on an unchanged network. Glimmer's jump is 25 points on a newer version of the index, and the text decoder it came from did not change at all.

## A dense model with a smaller cache than the sparse ones

A dense 30B reads every weight for every token, which used to make it the slow choice next to a mixture of experts with 3 billion active parameters. Glimmer 1.5 makes up for it in memory. Only the 13 global layers keep keys and values for the whole context, and each stores two heads of 128 dimensions. That comes to 13 KiB per token in 16-bit, against about 20 KiB for Qwen4 and 32 KiB for Inkling 2 Mini. A million tokens of context costs 13 GiB in 16-bit. Meta's 4-bit cache format for the global layers brings it to about 3.7 KB per token, or 3.6 GiB for the full window, and the 39 sliding-window layers add a fixed 40 to 80 MB per conversation. Meta says a 24 GB GPU fits 512K tokens, or the full million with the vision encoder moved to the CPU.

The engines have not caught up with that arithmetic. On our RTX 5090, vLLM leaves 8.84 GiB for the cache and fits 220,007 tokens in it, far below what 3.7 KB per token would allow, and its planner warns that it added eight padding layers that "may waste at most 160.00% KV cache memory." We serve a 131,072-token window, which is plenty for our agents. Within it, the model found three of three keys hidden in 120,000 tokens. Prefill shows the cost of being dense: a cold 120,000-token prompt takes 19 seconds, where Qwen4 prefilled 117,000 tokens in 7.5 seconds on the same card.

## Trained for 4 bits, drafted 15 tokens at a time

Meta trained the two 4-bit builds by quantization-aware distillation from the BF16 model: the quantized network learns to match its full-precision teacher's outputs while running in the target format. The NVFP4 build is for Blackwell GPUs and the INT4 build for everything else, and Meta reports average accuracy losses of 1.3 and 2.0 percent across 16 benchmarks. The NVFP4 weights take 17.4 GB. Meta warns against requantizing from dequantized weights at a smaller group size, which moves the weights off the grid they were trained on and costs about 3 percent in perplexity. Unsloth disputes this: by its own measurements, its requantized 4-bit GGUF tracks the trained weights more closely than Meta's GGUF does. Nobody has reconciled the two claims yet.

Reading about 15 GB of weights per token sets a ceiling of roughly 120 tokens per second on the 5090's 1.8 TB/s of memory bandwidth. Meta ships a drafter to get past it: DFlash-2, a 2.8B, five-layer model that proposes a block of 15 tokens in one pass, which the full model then checks in a single forward pass of its own. Checking 16 positions costs about as much memory traffic as generating one, so every accepted draft token is close to free. Meta reports 258.6 tokens per second at short context and 162.1 at 128K on an RTX 5090 with the NVFP4 build.

On our card, the drafter averaged 4.1 tokens per verification step across the 228 requests of the agent runs described below. Each step, it proposed 15 tokens, the full model kept 3.1 of them on average, and added one of its own. Only one drafted token in five survives, and drafting still pays, because a rejected guess costs almost nothing. vLLM counted 151,758 generated tokens over 671 seconds of decode time, about 226 tokens per second per request, with contexts between 10,000 and 25,000 tokens. Our Qwen4 setup, with its three-token prediction head, decoded at about 176 on the same card.

The drafter helps only when the model is memory-bound and fully on the GPU. On an M5 MacBook Pro with 32 GB, one user measured 8.2 tokens per second without drafting and 26 to 27 with six draft tokens on code, but only 14 on prose, where the drafter guesses worse. On a 16 GB RTX 4080 Super, loading the drafter meant moving layers off the GPU, and decode fell from 40.8 to 19.2 tokens per second.

## What the benchmarks say, and who ran them

Meta's table compares Glimmer 1.5 with the models we covered in our last two posts. Every model ran at its highest reasoning effort, except Glimmer 1.0, which ran one level lower.

| Benchmark | Glimmer 1.5 | Qwen4-35B-A3B | Inkling 2 Mini | Qwen3.8-27B |
| --- | --- | --- | --- | --- |
| Intelligence Index v5.0.2 | 34 | 25 | 20 | 20 |
| Output tokens per index task | 66.2K | 205.1K | 151.8K | 110.0K |
| DeepSWE v1.1 | 74.1 | 63.0 | 48.2 | 49.1 |
| Terminal-Bench 4.1 | 34.9 | 21.2 | 5.6 | 5.6 |
| FrontierCode-AA 2.0 | 26.2 | 16.1 | 15.1 | 14.9 |
| AutomationBench-AA | 65.0 | 57.9 | 41.8 | 48.2 |
| OSWorld v2.1 | 32.1 | 17.2 | 10.0 | 22.4 |
| ScreenSpot Pro | 72.6 | 70.0 | 76.5 | 60.2 |
| AA-Omniscience v1.1 | -5.9 | 2.0 | -9.0 | -6.0 |

Meta's [methodology document](https://research.meta.ai/static/muse-glimmer-1-5-evaluation-methodology) says which rows came from where. The index, the output-token counts, Terminal-Bench, FrontierCode, AutomationBench and AA-Omniscience are Artificial Analysis's published numbers. DeepSWE, OSWorld and ScreenSpot are Meta's internal runs, and Meta notes that its agent tools and prompts were not tuned for the other models. Its runs did not shortchange them on DeepSWE: Meta measured Qwen4 at 63.0 where Alibaba reported 61.8, and Qwen3.8-27B at 49.1 where Alibaba reported 42.2.

Artificial Analysis has since moved to version 5.1 of the index, which swaps one physics benchmark and updates two others, and there Glimmer 1.5 scores 31. Qwen4 scores 24 on the same version, level with Mistral Large 4, a model of more than a trillion parameters, and Amazon's 1.1 trillion parameter Ergo leads Glimmer by four points. On the version Meta cites, Glimmer spent 66,200 output tokens per index task, two and a half times Glimmer 1.0's 26,100 and about a third of Qwen4's 205,100.

Two rows go the other way. Inkling 2 Mini reads screens better, and Qwen4 has the better knowledge score. Artificial Analysis calls knowledge Glimmer's main weakness: it answers 21 percent of the AA-Omniscience questions correctly and declines 51 percent. Its hallucination rate fell from 84 percent in Glimmer 1.0 to 34 percent, so the model now says it does not know far more often than it invents an answer.

## What we measured on our card

We run a small set of coding tasks through three agent harnesses, pi, omp and opencode, against the local server. Two of the tasks are hard. One asks the agent to implement a cron scheduler's next-run function from a written specification, and the other to fix the bugs in a small expression-language interpreter. After each run, the script restores the original tests and adds hidden ones, so an agent that edits the tests or satisfies only the visible cases fails. All three models ran in vLLM on the same RTX 5090, each in its 4-bit build with its own speculative decoder. Times below run from the first message of a session to the last, so harness startup is excluded.

| Harness | Model | Cron passes | Cron median | Interpreter passes | Interpreter median |
| --- | --- | --- | --- | --- | --- |
| pi | Glimmer 1.5 | 6/6 | 39 s | 6/6 | 15 s |
| pi | Inkling 2 Mini | 6/6 | 58 s | 6/6 | 25 s |
| pi | Qwen4-35B-A3B | 5/6 | 63 s | 5/6 | 24 s |
| omp | Glimmer 1.5 | 6/6 | 38 s | 6/6 | 13 s |
| omp | Qwen4-35B-A3B | 6/6 | 118 s | 6/6 | 32 s |
| opencode | Glimmer 1.5 | 6/6 | 41 s | 6/6 | 16 s |
| opencode | Qwen4-35B-A3B | 6/6 | 141 s | 6/6 | 51 s |

Glimmer passed all 36 of its hard-task runs, and the slowest took 67 seconds. It also passed the three easy tasks twice each, in a median of 8 to 11 seconds. Inkling passed everything too, but one cron run took 640 seconds, most of it waiting on brute-force checking scripts the model wrote for itself. Qwen4 failed once on each hard task under pi, and its times rose by a third to more than double under omp and opencode, while Glimmer's stayed within a few seconds of each other across all three harnesses.

Glimmer was not more concise on our tasks. On the cron task under pi, Glimmer produced about 8,300 output tokens per run against Qwen4's 7,600. It finished faster because it took fewer turns, 8.3 against 11.7, and decoded faster. Six runs per task and harness is a small sample, and these numbers describe our tasks and our harnesses. They agree with the public benchmarks in direction, and that is enough for us to switch.

## Where it breaks

The chat template has bugs that affect agents. One user found that its lookup of tool names scanned later messages, so a reused `tool_call_id` rewrote earlier tool headers and invalidated the prefix cache, and that tool calls with no arguments raised an error when the arguments field was null, missing or an empty object. Another found that the template does not parse at all in LM Studio or in the `@huggingface/jinja` library. Meta had not replied to either thread when we checked. The template also accepts only `low`, `medium`, `high` and `xhigh` as reasoning effort, with `xhigh` as the default, so thinking cannot be switched off.

One user testing on an NVIDIA GX10 reported reasoning loops at first and fixed them with Meta's recommended sampling, a frequency penalty of 0.25 and low effort. The same user passed only 2 of 6 synthetic security tests, with canary strings disclosed inside the reasoning output four times. Meta reports an attack success rate of 1.3 percent on AgentDojo. A harness that logs or forwards reasoning text should treat it as output that can leak.

Engine support is still arriving. vLLM merged support on December 21, and its last release, v0.35.0, predates it, so serving the model means running a nightly image. llama.cpp merged the vision support on release day, but the change that lets the global layers keep a 4-bit cache while the sliding-window layers stay in 16-bit is still an open pull request. SGLang's support sits on a separate branch. Video is supported, but one video item reserves a token budget in the six figures and several gigabytes the card does not have, so we turned it off.

Meta also publishes a usage policy next to the Apache 2.0 license, and its model card says use must comply with both. The policy rules out, among other things, presenting the model's output as written by a person and the unlicensed practice of professions such as law or medicine. As with Inkling, the license is real, and the policy belongs in any client's compliance review.

This is the third time the main model on our card has changed since we built this site with [Qwen3.6-27B](/blog/open-source-llm-website) in July. This one also reverses part of our last post, where we wrote that decode speed follows the bytes read per token and picked the sparse model partly on that basis. A dense model with a 13-layer cache, weights trained for 4 bits and a drafter that guesses well now finishes our tasks sooner than the sparse models did. On local hardware the active parameter count matters less than how much memory the context costs and how many tokens the drafter guesses right.
