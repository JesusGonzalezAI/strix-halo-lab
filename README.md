# strix-halo-lab

Benchmarks and field notes from a local AI lab on one AMD Strix Halo mini PC: 55 models, 503 runs, 860 raw measurements, published as CSV together with the full command line of every run.

**If you decide**
- A 128 GB mini PC runs 30-35 billion parameter models at tens of tokens per second, entirely offline.
- A speed number without its context (model, prompt length, cache state, flags) is not a measurement: the same model swings 3x depending on how it is tested.
- Before you quote or trust a tok/s figure, write down the prompt length and whether the cache was warm.

**If you build**
- Start with the [measurement rules](#measurement-rules) and the [data dictionary](data/README.md), then reuse the CSVs to check your own numbers against a machine with the same chip.
- The data is licensed CC BY 4.0, the code and text MIT (see [License](#license)).

![The same model, many speeds](images/01-toks-por-modelo.png)

*Each dot is one run of a model on this machine; the orange bar is the model median. Same weights, many speeds.*

## The machine

A **Bosgame M5** mini PC, bought August 2026, dedicated to local inference:

| Part | What it is |
|---|---|
| CPU | AMD Ryzen AI Max+ 395 ("Strix Halo"), Zen 5, 16 cores / 32 threads |
| GPU | Radeon 8060S integrated, RDNA 3.5, 40 CUs (`gfx1151`). This is what runs the models |
| NPU | XDNA2, ~50 TOPS (enabled November 2026) |
| RAM | 128 GB LPDDR5x **unified memory**, soldered, ~256 GB/s, shared by CPU and GPU. The OS sees ~124 GB |
| Disk 1 (system) | Kingston OM8TAP4 2 TB NVMe (QLC, DRAM-less, 640 TBW: on this box endurance is the scarce resource, not space) |
| Disk 2 (models) | Lexar NM610 PRO 2 TB NVMe (a Gen3 drive in a Gen4 bay), on its own ext4 mount; all model weights are served from it |

The RAM is the interesting part: 128 GB of unified memory means the GPU can address essentially all of it, which is what makes 25-35 GB model files runnable on a mini PC at all. The chips are Micron LPDDR5x rated at 8532 MT/s but run at **8000 MT/s**: the ceiling is AMD's AGESA firmware, not the silicon, and there is no accessible BIOS option to go higher.

## System: BIOS, kernel, Fedora

- **Fedora 44 Server**, headless, multi-user.
- **Kernel 6.19** (shipped by Fedora); the real minimum is 6.18.4 because earlier kernels have a stability bug on `gfx1151`.
- **BIOS 3.10** (not flashed). One setting matters: `UMA Frame Buffer Size = 1 GB`. On `Auto` the firmware carves out 64 GB for the GPU and big models stop fitting.
- **Kernel parameters**: `amdgpu.gttsize=126976 ttm.pages_limit=32505856`. This lets the GPU reach ~124 GB of the unified memory through the GTT.
- SELinux permissive; `tuned` profile `accelerator-performance`.
- **Power modes** come from the embedded controller: `quiet` 55 W / `balanced` 85 W (default) / `performance` (max). Idle draw is ~11 W.

## Temperature and fans

How the numbers in this repo are read:

- **GPU temperature and power** come from the kernel's hwmon sysfs: `/sys/class/drm/card*/device/hwmon/hwmon*/temp1_input` and `power1_average`. The `card` number changes between reboots, so the measurement scripts *search* for the sensor instead of hardcoding a path. A fixed path once made every watt read `None` while the benchmark looked healthy.
- **Fans** (three of them) are controlled through the `ec-su_axb35-linux` kernel module by **cmetz** (credit to the author; without it there is no fan control on Linux at all). Fan RPM lives at `/sys/class/ec_su_axb35/fan*/rpm`; each fan takes fixed levels or custom ramp curves, and the APU power modes are exposed at `/sys/class/ec_su_axb35/apu/power_mode`. It is installed via DKMS so it survives kernel updates (installed by hand, it once silently vanished after a kernel upgrade).
- **Policy**: a quiet custom curve at idle, the manufacturer's automatic curve under load (steps up at 78 °C, back down below 70 °C), and a manually pinned fan percentage is always respected. Benchmarks pin the fans before the first run and never touch them mid-comparison: decode speed on this machine is temperature-sensitive, and changing cooling halfway through invalidates the comparison.

## Serving models

Models are served by **llama-swap**, a small Go router that exposes an OpenAI-compatible HTTP API. Design: **one process per model**, each on its own port, plus a thin routing layer in front that only forwards requests. Reason, measured: inside one shared process, changing one model's configuration restarts every model it holds; with separate processes, editing one model never touches another.

Engines that run on this box:

- **llama.cpp**: the main engine, in two builds: a Vulkan fork (`strix-fork-vulkan`, v0.7.6, measured +56-80% prompt-reading speed over the previous Vulkan build) for the chat and coding models, and ROCm 7.14 builds (kyuz0 toolboxes) for embedding, reranking and vision models.
- **vLLM**: an ephemeral test bench for engine comparisons, not production.
- **whisper.cpp**: dedicated speech-to-text (Vulkan).
- **ComfyUI**: image generation, arbitrated against the language models for GPU time.

A few models stay resident; the rest load on demand and unload after 30 idle minutes. Every model is defined by its complete command line, so the flags used are recorded, not folklore.

## Measurement rules

These rules exist because this machine punishes sloppy numbers. Violating one invalidates the result. Two terms used throughout: **prefill** is the model reading your prompt, **decode** is the model generating the answer one token at a time.

1. **Report all three numbers together**: prefill speed (tok/s), decode speed (tok/s), and total wall-clock seconds of the request. A result missing any of the three is not presented.
2. **Discard the first request** after a model loads: it runs 2-3x slower (JIT compilation, first touch of GPU memory).
3. **Prefill is not decode.** The "1300 tok/s" myth was prefill; generation is a different number entirely.
4. **A model has two speeds, not one.** The same configuration measured 39.8 tok/s with an 84-token prompt and 25.9 tok/s on real work with ~25k tokens of context: decode slows as the key-value cache grows. Quote the number that matches the load you care about, and say which one it is.
5. **Say the full load**: concurrency, number of requests, prompt length, and whether prompts were distinct. The same concurrency with short vs. long prompts gave 38.6 vs 6.2 aggregate tok/s. The engine didn't regress, the test was different.
6. **The KV cache is a gift**: repeated prefixes make results look fantastic (98.8% hit rate measured in production). To measure honestly, use distinct prompts.
7. **Same day, same session, fixed fan percentage.** A number from another day is not a control. Measurement order alone biases results ~12% in favor of whatever runs second on a warmed GPU.
8. **Look at the response, not just the tok/s.** With the wrong build or thinking mode enabled, output can be empty or garbage while the tok/s looks beautiful: thinking mode measured 30-50% "faster" simply because it never answered.
9. **For speculative decoding, look at draft acceptance**, not just the result: two configurations with identical weights measured 35.8 vs 17.8 tok/s depending only on the draft strategy.
10. **Short benches.** 1-2 samples, and first look at what already happened (request logs cost zero GPU). Waiting 30 minutes to burn GPU is forbidden.

![Decode speed against prompt length](images/02-contexto-vs-decode.png)

*Rule 4 in data: two models, each measured with short prompts and with ~24k-token prompts. Decode speed depends on how much context is already loaded.*

![Prefill speed against decode speed](images/03-prefill-vs-decode.png)

*Rule 3 in data: prefill and decode speeds across 142 runs with real prompts. Reading and writing are different measurements; the two highlighted runs are the same model under very different prompt lengths.*

### Why the data is split the way it is

The CSVs in [`data/`](data/) mirror these rules:

- **`models`** is the *physics*: total vs. active parameters, quantization, file size. On a memory-bandwidth-bound machine, active parameters per token is what determines speed.
- **`runs`** is the *identity*: model + machine + backend + engine + the **full flag line**. A tok/s without its flags means nothing, so the flags travel with every run.
- **`measurements`** is the *iteration*: one row per sample, invalid samples included on purpose. A broken measurement is data to keep, not a row to delete.
- **`resumen`** (Spanish for "summary") is a query view: per-run medians over valid samples, with the discarded count visible, because a median over 1 of 2 samples is not comparable with one over 3 of 3.

Some column names and free-text comments in the CSVs are in Spanish, because that is the language the database was written in. The [data dictionary](data/README.md) is in English.

## Reproducing a number

The measurement tooling is a set of small Python scripts (not published in this repo; described here so the numbers can be understood and re-run on similar hardware):

- **The meter**: sends a request to a model instance, streams the response, and records prefill time, decode speed, prompt/completion token counts, wall clock, and samples GPU temperature and power from hwmon while it runs. It is the engine underneath everything else.
- **The bench driver** (`bench.py`): runs the whole cycle for a model file: spins up a disposable instance, validates flags against that binary's own `--help`, checks the memory budget, discards the first sample, checks output quality, and writes every run and sample to the database. It can sweep a single flag (e.g. speculative draft depth) and has a "long" mode (~24k-token prompts) that measures what real work feels like.
- **The per-request lens**: reads the server's own request log to show, per request, cache hits, draft tokens and acceptance: the *why* behind a tok/s figure.
- **GGUF inspectors** (`gguf-inspect-header.py`, `gguf-scan-mtp.py`): read a model file's header over HTTP range requests without downloading it, to verify what architecture and speculative (MTP) heads it actually contains. Metadata lies; tensors don't: one registry entry claimed an MTP head that wasn't there.
- **A four-level ladder** wraps all of this for day-to-day use: a 1-minute smoke gate (does the command line work, is the output readable), a 3-5 minute speed run (2k/10k/24k contexts, no cache), a 10-30 minute quality suite, and a 30-60 minute real-repository task suite. Each configuration gets a fingerprint (hash of its real command line) so identical configurations reuse measurements instead of repeating them.

## The data

[`data/`](data/) holds a snapshot (exported 2026-12-09) of the benchmark database: 55 models, 503 runs, 860 raw measurements, and a per-run summary view. [`data/README.md`](data/README.md) is the full column dictionary and explains the schema design. The live database keeps growing; the CSVs are a point-in-time copy. Machine names, addresses and local paths were replaced with neutral placeholders before publishing.

## Post-mortem: the ryzenadj hang

One incident taught more than any benchmark. On 2026-08-26:

1. A power-limit script invoked **ryzenadj** (a tool that talks to the CPU's power management controller) to set a mid power mode. This board has no `ryzen_smu` kernel module (it doesn't support Strix Halo yet), so ryzenadj falls back to poking the SMU through `/dev/mem`.
2. ryzenadj hung at 100% CPU mid-transaction, and someone killed it with `kill -9`, **in the middle of a conversation with the SMU**. The SMU waited forever for the rest of a command that never came and wedged.
3. From then on, *every* GPU sensor read (rocm-smi, sysfs, the driver itself) blocked in uninterruptible sleep instead of failing fast. Load average hit 200-300 with almost no real work; `dmesg` repeated `SMU: I'm not done with your previous command` every 5 seconds.
4. A software `reboot` didn't fix it: the shutdown hung inside the GPU driver's own teardown, leaving the machine pingable but dead. Only a **physical power cut** recovered it.

Lessons, now policy: never invoke ryzenadj without a timeout; SIGTERM first, SIGKILL only as a last resort; and with the SMU wedged, go straight for the power button. The final verdict was to **retire ryzenadj from this board entirely**: the race between the amdgpu driver and ryzenadj's `/dev/mem` backend is a known unfixed bug, and with models polling GPU sensors constantly the collision risk is permanent. Power modes now go through the embedded controller instead.

## What doesn't work

- **ryzenadj / `ryzen_smu`**: no Strix Halo support; the `/dev/mem` fallback wedges the SMU (see above). Retired from this machine.
- **Chassis RGB**: controlled by an independent microcontroller with no software path. Case closed.
- **Memory above 8000 MT/s**: the chips are rated 8532, but AMD's AGESA caps it and the BIOS exposes no way past 8000.
- **ROCm with two or more models loaded**: the iGPU pins at 100% / ~39 W with zero traffic (an AMD queue bug on `gfx1151`). Workaround: `GPU_MAX_HW_QUEUES=1` on the ROCm engine: idle drops from 39 W to 11 W. Vulkan doesn't have the problem.
- **`amd_iommu=off`**: would give +5-12% performance but kills the NPU, so it stays off.

## License

The text and the data in [`data/`](data/) are licensed under [CC BY 4.0](LICENSE-DATA). Any code is licensed under the [MIT License](LICENSE).

Built and measured by Jesús González Asenjo.
