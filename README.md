<p align="center"><img src="images/hero.webp" alt="strix-halo-lab: local AI on one mini PC, measured. 56 models, 482 runs, 128 GB unified memory, 85 W, up to 115 tokens per second" width="100%"></p>

**If you decide**
- One 128 GB mini PC runs 30-80B parameter models offline, writing a 500-word answer in about 6 seconds.
- The right model type matters more than its size: mixture-of-experts models write about 4× faster than dense ones.
- A speed number without its workload is marketing. Every number here comes with its source and conditions.

**If you build**: start with [what's new](#new-qwen4-35b-a3b), the [leaderboard](#leaderboard), the [five findings](#findings) and the [measurement rules](#measurement-rules). The raw data is in [`data/`](data/) with its [dictionary](data/README.md).

## New: Qwen4 35B-A3B

![Qwen4 35B-A3B: 115 tokens per second and 54 GB to spare](images/qwen4.webp)

The newest model in the lab, now its default. On the Halogen engine in 4 bits with a draft it writes at 115 tok/s, 1.7× the previous 6-bit setup, and leaves three times more memory free for other models. These are probe runs from the lab log; they will join `data/` with the next export.

## Leaderboard

![Leaderboard: generation speed of 10 models on a Strix Halo](images/leaderboard.webp)

Mixture-of-experts (MoE) models read only ~3B of their parameters for each new token, so they top the table. The dense 27B models read all 27B every time and land at the bottom. Qwen4 35B-A3B sits sixth on purpose: this row is the stock llama.cpp engine, 6 bits and no draft, at 47 tok/s. The same model on Halogen in 4 bits with its draft writes 115 (above): engine, bits and draft together are worth about 2.5×.

## Findings

![An 80B model that writes faster than a 9B one](images/moe-vs-dense.webp)

**1. Size is not speed.** Writing speed is limited by memory bandwidth, so what counts is how many parameters each token reads. An 80B MoE model writes 29% faster than a 9B dense one.

![Speculative decoding: up to 2.8 times faster, or 6 times slower with the wrong draft](images/speculative.webp)

**2. Speculative decoding can triple a dense model, or ruin it.** A small draft proposes tokens and the big model only checks them. It pays off on slow dense models, barely moves fast MoE ones, and the wrong draft made one model 6× slower.

![A 40-page document barely slows it down](images/long-context.webp)

**3. Long context is usable.** With ~25,000 tokens already in the conversation, about a 40-page report, writing slows by only 13-14%.

![Same model, three engines: up to 1.6 times apart](images/engines.webp)

**4. The engine matters as much as the model.** Qwen3.8-Flash-Next, the largest model in the lab at ~100 GB, read from the very same files by two engines on the same day: 44.2 against 30.2 tok/s. With its own format, Halogen reached 48.4 tok/s. It is not in the leaderboard because it was always measured with long context or a draft.

![An hour of speech transcribed in about 2.5 minutes](images/voice.webp)

**5. Speech to text is a solved problem locally.** Whisper large-v3-turbo on the Strix Halo iGPU (whisper.cpp with Vulkan) transcribes about 26 minutes of audio per minute: a 104-minute podcast took about 4 minutes, against about 1.5 hours on a CPU-only server. The NPU of a laptop reaches a similar speed, about 0.4 s per 10 s of speech.

## How the lab is organized

![Four models share one machine: coder, decider, fast and image, with search models on a second mini PC](images/stack.webp)

One machine keeps several models loaded at once, each with one job: a big `coder` that writes code and reasons, a small `decider` that acts as a yes/no judge, a tiny `fast` that summarizes tool output and compacts the context of coding agents so the big model does not spend minutes on it, and an image generator. Semantic search (embeddings and a reranker) runs on the iGPU of a second mini PC, so it never competes for memory. Before a question reaches a model, a filter keeps only the tool groups that match it. The servers that connect the agents to personal data are not published.

## The control panel

![Control panel of the lab, with private details blurred](images/panel.webp)

*The lab's own control panel (Spanish UI, private details blurred): memory available for more models, what each engine uses, and live speed. The last request on the main model generated 80 tokens at 140.8 tok/s.*

## The machine

| Part | Detail |
|---|---|
| Box | Bosgame M5 mini PC, bought August 2026 |
| Chip | AMD Ryzen AI Max+ 395 (Strix Halo): 16 Zen 5 cores, Radeon 8060S iGPU (RDNA 3.5, `gfx1151`), XDNA2 NPU |
| Memory | 128 GB LPDDR5x unified memory, ~256 GB/s, shared by CPU and GPU (the OS sees ~124 GB) |
| Software | Fedora, llama.cpp engines (ROCm and Vulkan) behind llama-swap |

## Measurement rules

1. Report prompt reading speed, writing speed and total seconds together.
2. Discard the first request after loading a model: it runs 2-3× slower.
3. Reading the prompt (prefill) and writing the answer (decode) are different numbers.
4. Say the full workload: prompt length, context already loaded and concurrency.
5. Beware of the cache: repeated prompts make any engine look fantastic.
6. Read the answer, not just the speed: an empty answer can come with a beautiful tok/s.

## Hard lessons

- **Never kill ryzenadj mid-command.** It wedged the power controller; only a physical power cut brought the machine back. The tool is now retired from this board.
- **ROCm with two models loaded** pins the iGPU at ~39 W doing nothing. `GPU_MAX_HW_QUEUES=1` brings it down to 11 W.
- **No single winner between ROCm and Vulkan**: Vulkan was 11-20% faster on the MoE models tested, ROCm won on one dense quantization. Measure per model.

## Data and reproduction

The [`data/`](data/) folder holds every run as CSV: models, runs, raw measurements and a per-run summary, with the full command line of each run. The charts are generated from `data/resumen.csv` (machine `395`, status `ok`); each one names its source in the footer.

## License

Text and data under [CC BY 4.0](LICENSE-DATA); code under the [MIT License](LICENSE). Built and measured by Jesús González Asenjo · [jesusgonzalez.ai](https://jesusgonzalez.ai)
