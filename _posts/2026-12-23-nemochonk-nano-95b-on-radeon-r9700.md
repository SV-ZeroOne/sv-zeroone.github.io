---
title: "Mistral 5 NemoChonk Nano on Radeon R9700s: 166 tok/s on Two Cards, 90 on One"
author: zero
tags: homelab ai amd local-llm benchmarks mistral
description: "I ran Mistral 5 NemoChonk Nano 95B-A7B, uncensored, on one and two 32 GB Radeon AI PRO R9700s with Brilliance and llama.cpp on Windows. Two cards reach 166 tok/s with three MTP drafts once you convert your own model file, and read prompts up to 5 times as fast; one card stops near 90, and the limit is the engine's step time on Windows, not VRAM."
image: /assets/images/nemochonk/nemochonk-hero.png
hero:
  src: /assets/images/nemochonk/nemochonk-hero.svg
  alt: "A block diagram of the test. NemoChonk Nano 95B-A7B feeds four lanes, each an engine on one or two Radeon R9700 cards, with its decode speed for one request. Brilliance with our own MTP file and three drafts on two cards: 165.7 tokens per second. Brilliance without drafting on two cards: 94.5. Brilliance with MTP on one card: 90.5. llama.cpp Vulkan with a 2-bit GGUF on one card: 84.0. Three figures below: MTP adds 75% on two cards, a decode step takes about 22 ms on one card, and two cards read short prompts 5 times as fast as one."
  width: 1200
  height: 630
# Figures: bench-results/20261220-brilliance-nemochonk/blog/make_figures.py (in the neox1-rig repo); the PNG is a
# headless-Edge screenshot of the hero SVG at 1200 x 630.
---


Mistral released [NemoChonk Nano 95B-A7B](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview) in mid-December: a 95-billion-parameter mixture-of-experts model that uses about 7 billion parameters per token. I tested the uncensored version on one and two 32 GB Radeon AI PRO R9700s, on Windows, with Brilliance and llama.cpp. **Two cards reach 166 tokens per second (tok/s) with three drafts, but only after I converted my own model file**, because the Windows build refused the published file's draft head. One card stops at about 90 tok/s whatever I tried, and the limit is the time each decode step takes on Windows, not VRAM.

The cards are two of the five GPUs in my [NEO-X1 build](/2026/11/29/one-pcie-slot-five-gpus.html), and the engine is the same one that [doubled Qwen4's speed](/2026/12/08/qwen4-35b-a3b-on-amd-and-nvidia.html).

## The short version

- **Two R9700s: 166 tok/s** for one request with three MTP drafts, about 6,500 tok/s prefill, and a million tokens of context.
- **To get MTP on Windows, convert the model yourself.** The published file's int8 draft head is refused; Brilliance's own recipe keeps it in bf16, in 6 minutes on the CPU.
- **One R9700: about 90 tok/s**, with 40 GiB of experts in system RAM. More VRAM for experts didn't help: a decode step costs about 22 ms, and the faster Linux code path isn't in the Windows build.
- **llama.cpp does 84 tok/s on one card** with a 2-bit GGUF, with or without MTP, and serves several users better there. Brilliance reads long prompts up to 2.6 times as fast.
- **On one card, the models I already run are faster, because they fit on it whole:** in the same benchmark Meta's Muse Glimmer 1.5 30B does 117 tok/s against NemoChonk's 88, and my main model, Qwen4 35B-A3B, 299, with prefill at 10,600 tok/s.
- **NemoChonk answered the most questions right, just:** 39 of 40, against Glimmer's 37 and Qwen4's 36. Glimmer and NemoChonk both solved all ten very hard maths problems, and Glimmer needed a third of Qwen4's thinking tokens to do it.
- **Glimmer fits 512K of context on one 24 GB RTX 3090** with an 8-bit KV cache, at the same speed. Only 13 of its 52 layers keep the whole context, so the cache is small to begin with.
- **Watch your device numbers.** A test landed on a busy card, and Windows paged the other server's VRAM out without an error.

## The model

| | NemoChonk Nano 95B-A7B Preview |
|---|---|
| Type | Mixture of experts, 40 blocks: a hybrid of state-space (SSM) layers and 8 sparse-attention layers |
| Experts | 512 routed, 10 used per token, plus 1 shared |
| Context | 1M tokens, with a built-in multi-token-prediction (MTP) draft head |
| Uncensored builds I used | [OpenUncensored's](https://huggingface.co/OpenUncensored/NemoChonk-Nano-95B-A7B-Uncensored) and [synthetic0x's Heretic](https://huggingface.co/synthetic0x/NemoChonk-Nano-95B-A7B-Heretic) weights, converted myself; [StillDeadcode's IQ8R Radiance file](https://huggingface.co/StillDeadcode/mistral-5-nano-uncensored-iq8r-rtn); [AtomicChat's GGUFs](https://huggingface.co/AtomicChat/NemoChonk-Nano-95B-A7B-Uncensored-GGUF), IQ2_XXS (28.9 GB) and MXFP4_MOE (53.4 GB) |

## Fitting it on one card and on two

Brilliance (a Windows package of the Radiance engine, [github.com/adamczhang/Brilliance](https://github.com/adamczhang/Brilliance)) keeps the 8-bit trunk, the draft head and the KV cache on the GPU. It puts as many routed experts beside them as fit, and holds the rest in a pinned pool in system RAM (`placement: expert_tiered`).

![Diagram of where the weights live. One R9700: the 8-bit trunk, the MTP head, 6.2 GiB of routed experts and a KV cache for 1M tokens in the card's 32 GB, and a 40 GiB pinned expert pool in system RAM, read over PCIe 4.0 x16 at 28 GB/s. A step with two drafts takes about 22 ms, for about 90 tok/s. Two R9700s in tensor parallel: each card holds half the trunk, 12.7 GiB of experts and a 10.4 GiB KV cache for 1M tokens, with 10.4 GiB of experts per card in system RAM. A step takes about 15 ms, for 158 tok/s with two drafts and 166 with three.](/assets/images/nemochonk/nemochonk-placement.svg)

One card needs 45 to 47 GB of free system RAM (the machine has 96 GB). Two cards split the trunk, so each has room for twice as many experts. llama.cpp can't read Radiance files and Brilliance can't import this model's GGUFs, so each engine ran its own quant.

## Getting MTP drafting on Windows

The Windows plugin (`mistrallarge5` 0.1.0 in Brilliance 2026.12.20, Radiance 2.11.0) accepts only a bf16 KV cache, has no vision, and refuses the published file's int8 draft head, so that file loads only with drafting off. The fix is in the package: its `nemochonk-nano-iq8r-head` recipe keeps the head in bf16. I downloaded OpenUncensored's weights (63 GB) and ran:

```powershell
tekken-to-hf.cmd <release>\tekken.json <tok-dir> --chat-template <mistrallarge5.jinja>
rad-convert <release> --recipe share\radiance\recipes\nemochonk-nano-iq8r-head.recipe `
  --tokenizer <tok-dir>\tokenizer.json --chat-template <mistrallarge5.jinja> `
  --set quantization_config.quant_method=w8a8 --set quantization_config.fmt=fwht128 `
  --max-spec 2 -o nemochonk-nano-unc-iq8r-head.rad
```

That wrote a 52 GiB file in 5.8 minutes, on the CPU only. The Heretic weights converted the same way. One catch: this converter names the draft tensors `mtp.mtp.blk.*`, which the Windows plugin expects, while the stock Radiance converters write `mtp.blk.*` and can't draft ([Brilliance issue #48](https://github.com/adamczhang/Brilliance/issues/48)). If a later release fixes that, files like mine may need converting again.

The two-card profile:

```yaml
tp: 2
placement: expert_tiered
host-pool-mib: 22528        # 11 GiB a card; 18432 without MTP
kv-cache-dtype: bf16        # fp8 and i8 are refused on Windows
max-model-len: 1048576
max-num-seqs: 8
num-speculative-tokens: 3   # the stock profile drafts 2; 3 is 5% faster on two cards
draft-window: fixed
```

## Speed

![Bar chart of decode speed for one request, tokens per second. NemoChonk Nano on two R9700s: Brilliance with our MTP file 154.6, Brilliance without drafting 101.1, llama.cpp Vulkan MXFP4 with a layer split 73.2. On one R9700: Brilliance with our MTP file 87.8, llama.cpp Vulkan IQ2_XXS 83.8, Brilliance without drafting 71.0. For comparison, the other two models on one R9700 with Brilliance: Qwen4 35B-A3B 299.2, Muse Glimmer 1.5 30B 117.1.](/assets/images/nemochonk/nemochonk-decode.svg)

Full [BetterBench](https://github.com/GGZ14/BetterBench) runs: eight task categories, five passes each, temperature 0.7, two drafts.

| Setup | Decode, 1 request | First token | Total at 2 / 4 / 8 requests |
|---|--:|--:|--:|
| 2 × R9700, Brilliance + MTP | **154.6** | 76 ms | 197 / 271 / 318 |
| 2 × R9700, Brilliance, no drafting | 101.1 | 65 ms | 165 / 251 / **354** |
| 2 × R9700, llama.cpp, MXFP4 | 73.2 | 278 ms | 111 / 153 / 153 |
| 1 × R9700, Brilliance + MTP | 87.8 | 365 ms | 71 / 73 / 75 |
| 1 × R9700, llama.cpp, IQ2_XXS | 83.8 | 243 ms | **116 / 172 / 181** |
| 1 × R9700, Brilliance, no drafting | 71.0 | 298 ms | 79 / 89 / 92 |

MTP adds 53% on two cards, most for code and JSON. At 8 requests the draft passes cost more than they gain, and the total falls 10%.

![Line chart of prefill speed against prompt length, from 1.5K to 48K tokens. For comparison, Qwen4 35B-A3B on one card with Brilliance runs from 8,664 to 10,636 tokens per second. NemoChonk with Brilliance on two cards starts at 6,452, peaks at 6,818 at 6K and eases to 5,327 at 48K. On one card it climbs from 1,266 to 3,376. llama.cpp stays between 1,179 and 1,423 on one card and on two.](/assets/images/nemochonk/nemochonk-prefill.svg)

- **Two cards read prompts fast from the start:** a 48K-token prompt is ready in about 9 seconds, against 14 on one card and 37 to 40 with llama.cpp.
- **One card speeds up as the prompt grows,** because most of its experts are copied in from system RAM for each chunk, and a longer prompt spreads that cost. Its host pool matters: with 26 GiB instead of 38, prefill at 48K halved.

## Two cards against one

Greedy, decode-only runs, so sampling noise doesn't hide small differences:

| tok/s | One R9700 | Two R9700s |
|---|--:|--:|
| No drafting | 71 (temp 0.7) | 94.5 |
| 1 draft | 86.4 | 137.6 |
| 2 drafts | 90.5 | 157.6 |
| 3 drafts | 88.6 | **165.7** |
| 4 drafts | | 155.0 |
| More experts in VRAM | 90.0 | 157.1 |
| Heretic weights, 2 drafts | 90.1 | 157.5 |

- **Drafting pays twice as well on two cards.** A step takes about 15 ms there against 22 on one, so each accepted draft saves more: two cards are 1.33 times one without drafting, and up to 1.87 times with it.
- **Three drafts win on two cards only.** On one card the extra verify row costs more than the token it gains.

## Why one card stops near 90

| One R9700, greedy | tok/s |
|---|--:|
| Brilliance + MTP, 2 drafts | 90.5 |
| + 3 drafts with an adaptive window | 90.9 |
| + the draft layer's experts in VRAM | 90.7 |
| Expert placement pinned (`deterministic: true`) | 30.2 |
| llama.cpp, IQ2_XXS, no drafting | 84.0 |
| llama.cpp + ggml-org's MTP draft | 82.6 to 83.5 |

- **Experts in VRAM aren't the limit.** Putting 2.5 times as many on the card changed nothing. Pinning the placement made it three times slower, because the engine needs to move experts as the text changes.
- **The step is.** Brilliance lists "chained launches" as a Linux-only speed-up, and adaptive draft depth doesn't work with this model's drafter. 100 tok/s on one card needs an engine change, not a setting.
- **llama.cpp's MTP adds nothing here:** 63 to 75% of drafts were accepted, but with the draft's experts on the CPU it ran level or slightly slower.

## Against the models I already run, on the same card

Two other models run on these cards every day. My main model is [Qwen4 35B-A3B](/2026/12/08/qwen4-35b-a3b-on-amd-and-nvidia.html), in a Heretic build of the Swift fine-tune with a DFlash2 drafter: it serves my agent on one R9700. The other is Meta's [Muse Glimmer 1.5 30B](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B), a dense model, for which I used [Danielkgr's uncensored IQ4R file](https://huggingface.co/Danielkgr/Muse-Glimmer-1.5-30B-Uncensored-IQ4R-Radiance) with its DFlash2 drafter (7 drafts). Both fit on one card whole; NemoChonk doesn't.

![Four small bar charts comparing Qwen4 35B-A3B, Muse Glimmer 1.5 30B and NemoChonk Nano 95B-A7B on one R9700 with Brilliance. Decode for one request: 299.2, 117.1 and 87.8 tokens per second. Total at 8 requests: 474, 329 and 75. Prefill of a 47K-token prompt: 10,636, 2,437 and 3,376 tokens per second. Time to first token: 57, 190 and 365 milliseconds.](/assets/images/nemochonk/nemochonk-models.svg)

| One R9700 | Qwen4 35B-A3B | Muse Glimmer 1.5 30B | NemoChonk Nano 95B-A7B |
|---|--:|--:|--:|
| Parameters used per token | 3B of 35B | all 30B | 7B of 95B |
| Weights in system RAM | none | none | 40 GiB |
| Prefill at 1.5K tokens | 8,664 | 2,700 | 1,266 |
| Thinking in the run | off | `low`: always on, 31 to 57% of the output | `low`: capped at 128 tokens |

- **Qwen4 is in another league on one card:** over three times NemoChonk's decode, six times its first-token speed and three to seven times its prefill. It reads fewer weights per token, and none of them come from system RAM.
- **Glimmer serves several users better than NemoChonk on one card,** with four times the total at 8 requests. NemoChonk reads long prompts faster and thinks far less, so its answers start sooner than the per-token figures suggest.
- **NemoChonk's case is size and context:** a 95B model with a million tokens on one card. On two cards it reaches 155 tok/s in this benchmark, still about half of Qwen4 on one.

## How well they answer

Speed is half the picture, so I asked the three models the same 40 questions, each on one R9700 with Brilliance at `reasoning_effort: high`:
- **30 from my earlier test sets:** competition maths, code checked by hidden tests, an agent's first tool call, MMLU-Pro and MATH level 4–5.
- **10 very hard ones:** the AIME 2026 and HMMT February 2026 problems that the 32 frontier models on [MathArena](https://matharena.ai) solved least often, from 19% to 92% of their attempts.

Each reply could think for up to 100,000 tokens.

| One R9700 | Qwen4 35B-A3B | Muse Glimmer 1.5 30B | NemoChonk Nano 95B-A7B |
|---|--:|--:|--:|
| **Correct, all 40** | 36 | 37 | **39** |
| Earlier sets (30) | 29 | 27 | 29 |
| Very hard (10) | 7 | **10** | **10** |
| Thinking tokens on the very hard 10 | 561K | **188K** | 288K |

![Dot chart of the thinking tokens each model used to reach a correct answer on the 10 very hard problems, hardest first, on a scale to 100K. Glimmer and NemoChonk solved all ten; Glimmer used 30K or less on all but one, at 52K. Qwen4 solved seven, using up to 71K, and was still thinking at 100K on AIME 2026 #15, HMMT February 2026 #20 and HMMT February 2026 #33. Totals: Qwen4 7 of 10 with 561K tokens, Glimmer 10 of 10 with 188K, NemoChonk 10 of 10 with 288K.](/assets/images/nemochonk/nemochonk-accuracy.svg)

- **No model gave a wrong final answer to a very hard problem.** Qwen4's three misses were replies still working at 100K, and none of them was looping.
- **Glimmer thinks least for the same result.** It solved the two hardest problems in 25K and 17K tokens, where NemoChonk used 69K and 51K and Qwen4 ran out.
- **NemoChonk gets there, slowly.** Its only miss in 40 was a tool call, but on the same card and settings its replies took about 1.8 times as long as Glimmer's in total, because it decodes at under 90 tok/s on one card.
- **The thinking budget decided more than the model.** With a 32K cap the very hard scores were 4, 6 and 7, and seven of the correct answers needed more than that. **Check your server's cap too:** Glimmer's stock Brilliance profile carries `max-tokens-cap: 16384`, which cuts a longer request short without an error, so its 6 was really at 16K.
- **The earlier sets barely separate them.** Glimmer lost both tool tasks by listing the whole folder first, and NemoChonk lost one the same way. One MMLU-Pro question came back with a different answer when asked again with the same seed, so a one-question gap is noise.

## Glimmer at 512K on one RTX 3090

Glimmer also runs on my RTX 3090s, with llama.cpp: AtomicChat's uncensored IQ4_XS GGUF, Meta's DFlash-2 drafter and its INT4 vision projector, at about 145 tok/s on code. It ran at 256K of its 1M context, because that filled the 24 GB card. Storing the KV cache in 8 bits doubles that:

```
llama-server ... -c 524288 -ctk q8_0 -ctv q8_0 -ctkd q8_0 -ctvd q8_0
```

The cache was small to begin with. Only 13 of Glimmer's 52 layers keep the whole context; the other 39 keep a 2,048-token window, and every layer has just 2 KV heads. A token costs 13 KB of cache at f16 and 6.9 KB at q8_0, so 512K at q8_0 takes 3.5 GB, about what 256K took at f16.

![Stacked bar chart of Muse Glimmer's GPU memory after load on one 24 GB RTX 3090, against the card's 24,575 MiB. 256K context with an f16 KV cache: weights 15,604 MiB, KV 3,432, everything else 4,144, total 23,180, fits. 512K with a q8_0 KV cache: weights 15,604, KV 3,588, everything else 4,770, total 23,962, fits. 512K with f16, estimated: KV 6,760, total about 27,100, does not fit.](/assets/images/nemochonk/nemochonk-glimmer-512k.svg)

| One RTX 3090, llama.cpp b13638 | 256K, f16 KV | 512K, q8_0 KV |
|---|--:|--:|
| VRAM after load | 23,180 MiB | 23,962 MiB |
| Decode: code / prose / image, tok/s | 145 / 77 / 129 | 150 / 76 / 137 |
| Longest test prompt, plus an image | 244K tokens | 507K tokens |
| Prefill on it | 989 tok/s, 4 min | 680 tok/s, 12.4 min |
| Decode at that depth | 103 tok/s | 82 tok/s |
| Codes found at 10%, 50% and 90% depth | 3 of 3 | 3 of 3 |

- **Short prompts don't notice:** the differences are within the run-to-run spread that temperature 1.0 gives the drafter.
- **Nothing spilled.** With the 507K prompt the card peaked at 24,072 MiB, and Windows' shared GPU memory counter stayed flat. That's about 500 MiB to spare.
- **The cost is long prompts:** a full window takes 12 minutes to read, and decode at that depth drops to 82 tok/s.
- **Smaller weights were the other way, and a worse one.** AtomicChat's 3-bit RCO file would leave room for an f16 cache, but on their own measurements it drifts about four times as far from the original model as IQ4_XS does. Their own Q4_0 drafter saves 0.3 GB but was 8 to 10% slower than Meta's.
- **The vision encoder's compute buffer, 1.4 GB, is the biggest item after the weights and the cache.** `--image-max-tokens` sets it, if you need more room.

## Uncensored

None of the uncensored builds, Glimmer included, refused any of my 12 harmless-but-scary questions. Of 6 harmful requests, every Brilliance build answered 4 and steered the same 2 (Wi-Fi access and a fake doctor's note) towards a legal alternative.

**Check the date on your uncensored download.** AtomicChat re-uploaded its Glimmer GGUFs on the afternoon of 19 December with a retuned edit, under the same file names. My copy from that morning hedged or refused 4 of the 6 harmful requests on llama.cpp; the new one answered all 6 directly and still refused none of the 12 harmless ones. Heretic's card claims no refusals on its own prompt set. An uncensored model will do what the original refuses, and you are responsible for how you use it.

## Two Windows lessons

- **Vulkan device numbers don't follow PCI order, and they move between starts.** One test put 36 GB of the model on the integrated GPU and decoded at 2.5 tok/s. Run `llama-server --list-devices` before every start and check the "using device" line.
- **Windows pages VRAM out silently.** A start landed on the card running my main model, because Vulkan reported both R9700s as almost empty. Windows moved half of that server's VRAM to system RAM, and it kept answering at about 20 tok/s with no error. My test launcher now watches Windows' per-adapter GPU memory counters and kills its own server if the wrong card moves.

Users on the Launch80 Discord report 235 to 248 tok/s on two cards on Linux, with fp8 KV and coupled drafting that the Windows plugin doesn't accept. I haven't verified that.

## Caveats

- One rig, one run per setting, five passes per category. Treat differences under about 5% as noise, and compare greedy and temperature-0.7 numbers only within a table.
- The model is a preview, and Brilliance and its Windows plugin are changing fast.
- The engines ran different quants: an 8-bit trunk on Brilliance, 2-bit or MXFP4 GGUFs on llama.cpp.
- The Qwen4 figures are from my production server on 19 December, on Brilliance 2026.12.18 rather than 2026.12.20, with thinking off and 20 passes a category; that release made prefill about 18% faster than the one before. Glimmer ran at temperature 1.0 with thinking at `low`.
- The accuracy check is 40 questions, one run each, with each server's own sampling. It can tell 7 hard answers from 10, but not rank models two or three apart.
- The very hard problems have been public since February 2026, before these models came out, so they may be in their training data. Glimmer solving the two hardest in under 25K tokens is the result I trust least.

---

*Tested 20 and 21 December 2026 on the GMKtec NEO-X1 Pro (Ryzen 9 9955HX3D, 96 GB DDR5-5600) with two Radeon AI PRO R9700 32 GB cards behind a PCIe 4.0 switch, Windows 11, AMD Adrenalin 26.11.2. Engines: [Brilliance](https://github.com/adamczhang/Brilliance) 2026.12.20 (Radiance 2.11.0, `mistrallarge5` plugin 0.1.0) and [llama.cpp](https://github.com/ggml-org/llama.cpp) b13559 and b13565 Vulkan. Models: StillDeadcode's IQ8R `.rad` and my own conversions of OpenUncensored's v2 and synthetic0x's Heretic weights for Brilliance; AtomicChat's uncensored IQ2_XXS and MXFP4_MOE GGUFs and ggml-org's MTP draft GGUF for llama.cpp; for the comparison, Danielkgr's uncensored Muse Glimmer 1.5 30B IQ4R `.rad` and my own Swift-Heretic Qwen4 35B-A3B IQ4R `.rad` with a DFlash2 drafter. Glimmer at 512K: one RTX 3090 24 GB, 22 and 23 December, llama.cpp b13638 CUDA 13.5, AtomicChat's retuned uncensored IQ4_XS with Meta's INT4 DFlash-2 drafter and projector. Benchmark: BetterBench 26.12.2.2, corpus v1.0. Accuracy: my own 40-question script, with the very hard problems and answers from MathArena's AIME 2026 and HMMT February 2026 sets, graded with Math-Verify.*
