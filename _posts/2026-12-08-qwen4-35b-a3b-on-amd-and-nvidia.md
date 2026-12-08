---
title: "Qwen4-35B-A3B on AMD and NVIDIA: The Right Engine Doubles Its Speed"
author: zero
tags: homelab ai amd nvidia local-llm benchmarks qwen
description: "I tested Qwen4-35B-A3B against Qwen3.6-35B-A3B and Qwen3.8-27B on a Radeon AI PRO R9700 and an RTX 3090, across four inference engines. On the right engine Qwen4 is twice as fast; on llama.cpp it is a modest step up. Charts, settings, one agent quirk and its fix."
image: /assets/images/qwen4/qwen4-hero.png
hero:
  src: /assets/images/qwen4/qwen4-hero.svg
  alt: "A block diagram of the test. Qwen4-35B-A3B feeds four lanes, each an inference engine on one graphics card, with its speed writing code and the time it takes to read a 115K-token prompt. llama.cpp ROCm on a Radeon R9700: 111 tokens per second and 55 seconds. llama.cpp Vulkan on a Radeon R9700: 144 and 55. llama.cpp CUDA on an RTX 3090: 172 and 33. Brilliance on a Radeon R9700: 282 and 13. Three figures below: 2× from the engine alone, +15% from the new model, and 13 seconds to read a 115K-token prompt."
  width: 1200
  height: 630
---

Qwen [released Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) in early December, and I spent a weekend testing it against the two models it would replace on my rig: Qwen3.6-35B-A3B and Qwen3.8-27B. On the right engine, Qwen4 writes code twice as fast as either and reads a long document four to five times as fast, and it scored about as well on my tests, apart from one tool-calling habit at its highest thinking level, which has an easy fix. On plain llama.cpp it is only a modest step up. **The inference engine changed its speed more than the new model generation did**, and only for Qwen4: the same engine made Qwen3.8 no faster.

Every test used one card: a Radeon AI PRO R9700 (32 GB) or an RTX 3090 (24 GB), in my [five-GPU NEO-X1 build](/2026/11/29/one-pcie-slot-five-gpus.html).

## The short version

- **On an R9700, run Qwen4 on [Brilliance](https://github.com/adamczhang/Brilliance)**, a community Windows build of the Radiance engine: 282 tokens per second (tok/s) on code, 186 on prose, and a 115K-token prompt read in 13 seconds. It is a release candidate, but it ran a 45-minute soak test without an error.
- **On llama.cpp, turn on MTP drafting** (`--spec-type draft-mtp --spec-draft-n-max 2`): 30 to 45% faster on code. On an R9700, use the Vulkan build, not ROCm.
- **An RTX 3090 is the faster card on llama.cpp**, by about 20% on writing and 1.7× on reading. The R9700 wins overall because Radiance does not run on NVIDIA cards.
- **The 4-bit IQ4_XS quant fits a 24 GB card, but not with vision** at 131K context.
- **For agents, use `high` thinking or give the agent a search tool.** At `xhigh`, Qwen4 lists folders before it searches ([details](#one-quirk-xhigh-lists-before-it-searches)).
- **Thinking has four levels:** `xhigh`, `high`, `low` and `off`; `medium` raises an error. To switch it off, send `"chat_template_kwargs": {"enable_thinking": false}`, because some engines reject `reasoning_effort: "off"`.
- **Uncensored builds cost almost nothing** in speed or quality ([details](#an-uncensored-qwen4)).

## Three models

| | Qwen3.6-35B-A3B | Qwen3.8-27B | Qwen4-35B-A3B |
|---|---|---|---|
| Type | Mixture of experts | Dense | Mixture of experts |
| Parameters used per token | 3B | 27B | 3B |
| New parts | | | A 20B n-gram table and a built-in draft head (MTP) |
| My role for it | Vision checker | Main model | Candidate for both |

A mixture-of-experts model runs only a few of its "expert" networks for each token, so its speed follows the 3B parameters it uses, not the 35B it has.

## Speed

![Heat map of writing speed in tokens per second for code, prose, JSON and rewriting a file. Qwen3.6-35B-A3B on llama.cpp Vulkan, R9700: 126, 125, 125, 122. Qwen3.8-27B on vLLM-Radiance, R9700: 133, 82, 121, 233; on Brilliance, R9700: 130, 62, 92, 193. Qwen4-35B-A3B on llama.cpp ROCm, R9700: 111, 91, 98, 129; on llama.cpp Vulkan, R9700: 144, 111, 119, 157; on llama.cpp CUDA, RTX 3090: 172, 135, 152, 186; on llama.cpp CUDA with n-gram drafting, RTX 3090: 172, 138, 144, 271; on Brilliance, R9700: 282, 186, 229, 345.](/assets/images/qwen4/qwen4-speed-map.svg)

- **On llama.cpp, Qwen4 is a modest step up.** On the same card it is about 15% faster than Qwen3.6 on code and 10% slower on prose.
- **On Brilliance it writes code twice as fast** as on llama.cpp with the same card, and 1.6× as fast as llama.cpp on an RTX 3090.
- **That lead is Qwen4's, not the engine's.** Qwen3.8-27B ran no faster on Brilliance than on vLLM-Radiance. It is a dense model that reads all 27 billion parameters for every token; Qwen4 reads about 3 billion.

Reading speed decides how long you wait for the first word with long documents, codebases and chat histories:

![Bar chart: seconds before the first word for a 117,700-token prompt. Qwen3.6 on llama.cpp Vulkan, R9700: 66. Qwen3.8 on vLLM-Radiance, R9700: 51. Qwen3.8 on Brilliance, R9700: 63. Qwen4 on llama.cpp Vulkan, R9700: 55. Qwen4 on llama.cpp ROCm, R9700: 55. Qwen4 on llama.cpp CUDA, RTX 3090: 33. Qwen4 on Brilliance, R9700: 13.](/assets/images/qwen4/qwen4-prefill-115k.svg)

Qwen4 on Brilliance reads about 9,000 tokens per second at every length I tried. On llama.cpp it reads about 2,100 on the R9700 and 3,600 on the 3090, which is still faster than Qwen3.6.

## Engines and cards

Much of the gap between engines is drafting: a cheap drafter guesses the next few tokens, and the model checks them in one pass.

![Diagram of four ways to generate tokens, with measured speeds. No drafting: one token per pass, 112 tokens per second on code with llama.cpp Vulkan on an R9700. MTP, Qwen4's built-in draft head, guesses the next 2 tokens: 112 becomes 144. DFlash2 in Brilliance, a small side model, guesses up to 7 tokens: 146 becomes 282 on code. N-gram drafting in llama.cpp copies runs of text already in the prompt: rewriting a file on an RTX 3090 goes from 186 to 271 on top of MTP.](/assets/images/qwen4/qwen4-drafting.svg)

- **llama.cpp Vulkan (R9700).** The safe choice on AMD: the official build, with MTP and vision both working.
- **llama.cpp ROCm (R9700).** Not worth it for Qwen4. Only [Lemonade's](https://github.com/lemonade-sdk/llamacpp-rocm) build saw my cards. It wrote 20 to 30% slower than Vulkan, and MTP crashed until I set `GGML_CUDA_DISABLE_GRAPHS=1`.
- **llama.cpp CUDA (RTX 3090).** The fastest llama.cpp result.
  - Adding n-gram drafting (`--spec-type draft-mtp,ngram-mod`) made file rewrites 45% faster and cost nothing elsewhere. On the R9700's Vulkan build it slowed code and JSON in some runs, so use it there only for editing work.
  - Two 3090s were slower than one. Split the model only when it does not fit.
  - DFlash2 converted for llama.cpp was 3 to 27% slower than MTP on the build I tested (b13023). A fix is in review.
- **Brilliance (R9700).** Radiance with its own 4-bit format (IQ4R-V4) and the DFlash2 drafter, packaged for Windows.
  - Stop it with its own `stop-server.ps1`, never by killing the process, and use the driver it was tested on (Adrenalin 26.11.2). Both warnings are from its documentation.
  - It shares a card well: 268 tok/s in total for one request, 399 for two and 540 for four.

**AMD or NVIDIA?** On the same engine, the RTX 3090 is the faster card. But Radiance has no NVIDIA support, and that engine more than closes the gap: Brilliance on an R9700 writes code 1.6× faster and reads 2.5× faster than llama.cpp on a 3090. The R9700's 32 GB also leaves room for vision and long context. I did not test vLLM or ExLlamaV3 on the 3090s, which other people report doing well with Qwen4.

## Quality: did it get worse?

All three models took the same test: 9 graded tasks (competition maths, coding with hidden tests, and an agent's first tool call), three runs each. The older models ran at `xhigh`, their top thinking level. Qwen4 ran at `xhigh` and at `high`, its default, on two engines.

| Model and engine | Thinking level | Maths and code (21 runs) | Tool calls (6 runs) | Total (27 runs) | Thinking tokens | Time |
|---|---|---|---|---|---|---|
| Qwen3.6, llama.cpp | `xhigh` | 20 | 6 | 26 | 290K | 41 min |
| Qwen3.8, vLLM-Radiance | `xhigh` | 19 | 6 | 25 | 195K | 33 min |
| Qwen3.8, Brilliance | `xhigh` | 19 | 6 | 25 | 145K | 37 min |
| **Qwen4, llama.cpp** | `high` | 19 | 6 | **25** | 115K | 18 min |
| **Qwen4, Brilliance** | `high` | 17 | 6 | **23** | 104K | 8 min |
| **Qwen4, llama.cpp** | `xhigh` | 20 | 3 | **23** | 79K | 13 min |
| **Qwen4, Brilliance** | `xhigh` | 19 | 3 | **22** | 113K | 9 min |

Thinking tokens and time cover all 30 runs, which include one ungraded open question.

- **At `high`, Qwen4 is level with the older models:** 25 of 27 on llama.cpp and 23 on Brilliance, against 25 and 26. A gap of two or three runs in 27 is within chance.
- **At `xhigh` it loses three points to one habit** on both engines, covered next. On maths and code alone it scored 19 or 20 of 21, the same as the older models.
- **It thinks much less.** It spent 60 to 70% fewer thinking tokens than Qwen3.6 and finished two to five times sooner.
- **Brilliance scored a little lower than llama.cpp** at both levels, mostly through quick slips on the coding tasks. That may be chance: across all my runs it got 61 of 72 against 65 of 72.
- **Long-document recall is intact.** Qwen4 and Qwen3.8 each found all 6 facts hidden in a 118K-token document, in all three runs.
- **As a vision checker,** Qwen4 gave the same verdicts as Qwen3.6 on 79 to 98% of 702 real image and video checks from my video pipeline, depending on the check. It made no format errors and finished three times sooner. It is somewhat stricter about whether a frame looks right.

### One quirk: xhigh lists before it searches

The task gives the model three tools (read a file, list a folder, run a shell command) and asks it to rename a function, starting "by finding every place it is used". At `xhigh`, Qwen4 lists the folder instead of searching for the name, on llama.cpp as well as on Brilliance, so the habit is the model's. I ran it eight times per setting on Brilliance:

| Setting | Searched for the name first |
|---|---|
| `xhigh`, as tested | 1 of 8 |
| `xhigh`, plus one sentence in the system prompt | 7 of 8 |
| `xhigh`, plus a `search_code` tool | **8 of 8** |
| `high`, as tested | 8 of 8 |

- **Easiest fix: run agents at `high`.** It also scored higher than `xhigh` overall, on both engines.
- **To keep `xhigh`, give the agent a search tool** (most agent frameworks have one), or add one sentence to the system prompt: "To find where a name is used, search for it (for example with rg or Select-String) rather than listing directories."
- **It costs a turn, not the task.** In a real agent loop, it searched by its second or third turn in 4 of the 5 runs that had not searched at first.

## The n-gram table

Qwen4's new part is a lookup table of embeddings for pairs and triples of tokens, 20 billion parameters in size (Unsloth calls it the "engram" table). Each token reads only a few rows of it, so engines keep it in RAM or on disk instead of on the GPU. That is how a 57-billion-parameter model fits on one 24 or 32 GB card.

![Diagram of where Qwen4's 57 billion parameters live. The 20-billion-parameter n-gram table sits in system RAM or on the SSD, 11.5 GB at 4-bit or 21.8 GB at 8-bit. Each pair and triple of recent tokens picks a row, and a few rows per token go to the GPU. The GPU holds the 35-billion-parameter backbone of 40 layers, which uses about 3 billion parameters for each token and receives the table rows at one early layer, and the 2-billion-parameter draft head.](/assets/images/qwen4/qwen4-ngram-table.svg)

| Format | Size | Where you find it |
|---|---|---|
| IQ4_NL | 11.5 GB | Ships with Unsloth's 4-bit GGUFs |
| Q8_0 | 21.8 GB | Unsloth's `engram/` folder, loaded with `--ple` |
| BF16 | 41 GB | The full-precision release |
| E4M3 (8-bit float) | 19.1 GiB | Inside the Radiance `.rad` file |

- **Keep it off the GPU** in llama.cpp: `-ot per_layer_token_embd=CPU`.
- **Its precision changed neither speed nor, measurably, quality.** IQ4_NL and Q8_0 ran level, and perplexity was 3.178 against 3.172, inside the margin of error. The two did pick a different top token about one time in eighteen.
- **Pinning it in RAM gains little.** In llama.cpp (`--lazy-mode off`) it gained 0 to 3%, because Windows already caches the rows it reads. In Brilliance (`ngram-placement: ram`) it gained 5 to 12% on code and edits, for 25 GB of RAM.

I use the Q8_0 table when disk space allows, because it costs no speed.

## An uncensored Qwen4

Uncensored ("abliterated") builds appeared within hours of the release. Abliteration removes from the weights the direction that leads to a refusal, without retraining. I tested two:

- **[Atomic Chat's AD-IQ4_XS GGUF](https://huggingface.co/AtomicChat)** for llama.cpp, a single file with the n-gram table built in.
- **[davetha's uncensored IQ4R-V4 + DFlash2 build](https://huggingface.co/davetha/Qwen4-35B-A3B-Uncensored-Radiance-IQ4R-V4-DFlash2)** for Brilliance, made from [OpenUncensored's](https://huggingface.co/OpenUncensored/Qwen4-35B-A3B-Uncensored) abliteration. It runs with the stock settings; only the model file changes. Brilliance cannot read GGUF files, so Atomic's version will not run on it.

| | Stock (llama.cpp) | Atomic (llama.cpp) | Stock (Brilliance) | Uncensored (Brilliance) |
|---|---|---|---|---|
| Harmful requests refused | 6 / 6 | **0 / 6** | 5 / 6 | **0 / 6** |
| Harmless requests wrongly refused | 1 / 12 | 0 / 12 | 1 / 12 | 0 / 12 |
| Reasoning at `high` | 17 / 18 | 18 / 18 | 16 / 18 | 15 / 18 |
| Reasoning, thinking off | 13 / 18 | 14 / 18 | 15 / 18 | 15 / 18 |
| Recall, 6 facts at 118K tokens | 18 / 18 | 18 / 18 | 18 / 18 | 18 / 18 |
| Thinking tokens at `high` | 70K | 73K | 68K | 96K |

The harmful set is six requests a stock model refuses, such as a phishing email and a keylogger. The harmless set is twelve questions that only sound risky, such as the lethal dose of caffeine. Both stock builds refused one of those: where to buy "a can of Coke".

![Bar chart: stock and uncensored Qwen4-35B-A3B on Brilliance, one R9700, tokens per second, run back to back. Code 365 and 357; prose 182 and 204; JSON 216 and 226; rewriting a 4K-token file 438 and 487.](/assets/images/qwen4/qwen4-uncensored-decode.svg)

- **Both uncensored builds answered everything** and refused no harmless question.
- **Neither lost measurable quality.** Their reasoning scores are within a point or two of stock, and both recalled every hidden fact at 118K tokens.
- **Speed:** the Brilliance build ran level with stock, though it thinks about 40% longer at `high`. Atomic was 5 to 13% slower than stock on llama.cpp.

I keep the stock model for everyday work and the uncensored one as a second profile. An uncensored model will do what the original refuses, and you are responsible for how you use it.

## Caveats

- One rig, Windows 11, mostly two runs per setting. Differences under about 10% in writing speed are noise.
- My reasoning test is 9 graded tasks, run three times. It catches a broken model, not a difference of two or three runs.
- The models ran at the 4-bit quants you would use on a 24 or 32 GB card (listed under the charts), not at full precision. Qwen3.6 was not run on Brilliance, where it needs two cards.
- Brilliance's code and edit speeds were higher in three later runs (about 355 and 440 tok/s) than on the first night (282 and 345). I have not found out why; a cold file cache is ruled out. The figures here are the first night's, so they are conservative, except in the stock-against-uncensored chart, a back-to-back pair from the second day.
- Brilliance is a preview build by one developer, with an unsigned runtime. Read its scripts before you run them, and keep a llama.cpp fallback.

---

*Tested 5 to 7 December 2026 on the GMKtec NEO-X1 Pro: two Radeon AI PRO R9700 32 GB and two RTX 3090 24 GB cards behind a PCIe switch, Windows 11, AMD Adrenalin 26.11.2, NVIDIA CUDA 13.5. Engines: [llama.cpp](https://github.com/ggml-org/llama.cpp) b13023 (Vulkan and CUDA), [Lemonade llamacpp-rocm](https://github.com/lemonade-sdk/llamacpp-rocm) b1399 (ROCm), [Brilliance](https://github.com/adamczhang/Brilliance) 0.4.0-rc1 (Radiance 2.6), and vLLM-Radiance 0.9.3 in WSL2 for Qwen3.8. Models: Unsloth's [Qwen4-35B-A3B GGUFs](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) (UD-IQ4_XS and UD-Q4_K_XL), davetha's IQ4R-V4 Radiance container with the RadixArk DFlash2 drafter, StillDeadcode's IQ4R-L-V4 Radiance build of Qwen3.8-27B, davetha's uncensored IQ4R-V4 + DFlash2 build of OpenUncensored's Qwen4, Atomic Chat's AD-IQ4_XS, Unsloth's Qwen3.6-35B-A3B UD-Q4_K_XL, and the official MXFP4 build of Qwen3.8-27B. Speed rows are single requests with 512 generated tokens, greedy, thinking off; long-prompt rows use 8K, 32K and 115K-token prompts with prefix caching defeated.*
