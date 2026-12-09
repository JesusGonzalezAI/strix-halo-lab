# Data

Benchmark results for local LLMs, exported read-only from a PostgreSQL database
(schema `bench_llm`). Exported **2026-12-09**. These CSVs are a snapshot: the
live database keeps growing.

The design principle behind the schema: a tok/s number without its context is
meaningless. So the data is split into three layers - the *physics* of each
model (`models`), the *identity* of each run (`runs`, including the full flag
line), and the *raw samples* (`measurements`, one row per iteration, invalid
samples included on purpose). `resumen` is a query view: per-run medians over
valid samples, with the discarded count visible.

Row counts at export time: `models` 55 · `runs` 503 · `measurements` 860 ·
`resumen` 503.

## models.csv - the physics of each model

| Column | Meaning |
|---|---|
| `id` | canonical id (canonical model id) |
| `nombre` | display name |
| `familia` | family (Qwen3.8, Qwen3.6, gpt-oss…) |
| `arquitectura` | `dense` or `moe` |
| `params_totales_b` | total parameters, billions |
| `params_activos_b` | parameters read **per token** - this is what determines speed on a memory-bandwidth-bound machine |
| `quant` | quantization (Q4_K_M, UD-Q4_K_XL, FP4…) |
| `tamano_gb` | real file size of the GGUF, GB |
| `tiene_mtp` | nextn head present (checked in the tensors, not metadata) |
| `arch_gguf` | GGUF architecture tag (qwen35, qwen3moe…) |
| `repo_hf` | Hugging Face repo |
| `fichero` | file name |
| `comentarios` | free-form notes |
| `creado` | row creation timestamp |

## runs.csv - one execution = model + machine + backend + flags + power profile

| Column | Meaning |
|---|---|
| `id` | run id |
| `ts` | timestamp |
| `maquina` | machine: `395` (the Strix Halo box), `mini-host`, `desktop`, `laptop` |
| `modelo_id` | FK to `models.id` |
| `etiqueta` | label (C3-mtp3, W1-winner-full…) |
| `backend` | `rocm`, `vulkan` or `cpu` |
| `perfil_potencia` | `quiet`, `balanced` or `performance` |
| `motor` | engine: `llama.cpp`, `vllm`, `ollama` |
| `build` | image/tag/commit |
| `flags` | the **full flag line** - the identity of the experiment (a tok/s without its flags means nothing) |
| `env` | relevant environment variables (JSON) |
| `ctx_size` | context **assigned** (≠ used) |
| `spec_type` | speculative decoding: `draft-mtp`, `ngram-mod`, `draft-dflash`, `none` |
| `spec_n_max` | max draft tokens |
| `metodo` | how it was measured (script, prompt, criterion) |
| `origen` | origin: `manual`, `hal0-bench`, `arena`, `bench.py`, `modelo.py` |
| `comentarios` | free-form notes |
| `estado` | `ok`, `no_carga` or `medida_fallida` - every attempt is recorded, win or lose |
| `detalle_fallo` | raw error if `estado != 'ok'` |
| `params` | structured parameter dict as consumed by the compiler (JSON); NULL for older runs |
| `posicion` | measurement position in its batch (1 = first; position biases results ~12%); NULL before 2026-08-27 |
| `gpu_c_inicial` | GPU temperature at the start of its measurement |
| `slot` | slot name (candidate identity) |
| `huella` | fingerprint (speed-affecting config) |
| `orden_real` | real order |
| `nivel` | measurement level |
| `condiciones` | conditions (JSON) |
| `huella_calidad` | quality fingerprint = fingerprint without speed-only flags |

## measurements.csv - one row per iteration (invalid samples included on purpose)

| Column | Meaning |
|---|---|
| `id` | measurement id |
| `run_id` | FK to `runs.id` |
| `iteracion` | iteration number |
| `profundidad_ctx` | context tokens **used** (speed drops with this; it explains the same slot at 39.8 and 25.9 tok/s) |
| `decode_toks` | decode speed, tok/s (wide numeric on purpose: a broken measurement is data to keep, not an insert error) |
| `prefill_s` | prefill time, seconds |
| `prompt_tokens` | prompt tokens |
| `completion_tokens` | completion tokens |
| `total_s` | wall clock, seconds |
| `valida` | explicit validity: a discarded sample is a DATUM, not a row to delete |
| `motivo_descarte` | why it was discarded ('only 1 token', '0 tokens (broken backend)'…) |
| `draft_tokens` | speculative decoding: draft tokens |
| `accepted_tokens` | accepted tokens |
| `drafts` | number of drafts |
| `acceptance` | accepted/draft ratio |
| `accept_por_posicion` | acceptance by draft position (JSON) - why n-max=3 wins |
| `gpu_w` | GPU power draw, watts |
| `gpu_c` | GPU temperature, °C |
| `ts` | timestamp |
| `comentarios` | free-form notes |

## resumen.csv - query view: per-run medians over VALID samples + discarded count

One row per run. The discarded count is visible on purpose: a median over 1 of
2 samples is not comparable with one over 3 of 3.

| Column | Meaning |
|---|---|
| `run_id`, `ts`, `maquina`, `modelo_id` | from `runs` |
| `arquitectura`, `params_activos_b`, `quant`, `tamano_gb` | from `models` |
| `etiqueta`, `backend`, `perfil_potencia`, `spec_type`, `spec_n_max` | from `runs` |
| `decode_toks_mediana` | median decode speed over valid samples, tok/s |
| `muestras_validas` | valid sample count |
| `muestras_descartadas` | discarded sample count |
| `acceptance_media` | mean draft acceptance over valid samples |
| `gpu_w_media` | mean GPU power over valid samples |
| `flags`, `comentarios` | from `runs` |
| `prompt_tokens_mediana` | median prompt length (the variable that moves decode the most and was never recorded) |
| `profundidad_ctx_mediana` | median KV depth at the end |
| `estado`, `detalle_fallo` | from `runs` |
| `pp_toks_mediana` | median prefill speed: per-sample prompt_tokens/prefill_s (not medians divided - avoids the ratio-of-medians bias) |
| `prefill_s_mediana` | median prefill time, seconds |
