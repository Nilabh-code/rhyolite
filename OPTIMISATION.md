# Optimisation report — RTX 5060 Ti 16 GB (sm_120)

Protocol: hill-climb with theoretical ceilings, one change per experiment, interleaved controls,
median of 6 decode samples per run, ledger, needle stability gates.

Environment (fixed): i5-13400F (10 physical cores), 31 GB RAM, RTX 5060 Ti 16 GB
(sm_120) at +300 MHz core / +5600 MHz memory OC, 198 W, driver 620.85, CUDA 13.x, NVMe.
Model: Cyber-Frost-35B-MLfix-v3.1.basalt (Qwen4-35B-A3B / qwen4exp family, 34.4 GB NVFP4,
256 routed experts top-8, 40 layers, DFlash-2 drafter, `--kv int8`).

## Ceiling (measured D2D copy bandwidth 449.8 GB/s)

| | 4K ctx | 32K | 256K |
|---|---:|---:|---:|
| decode, no spec | 151 | 138 | 80 |
| decode, spec(7 drafts, 3.5 accept) | 257 | 245 | 179 |

Prefill practical ceiling 4K: ~15.8K tok/s.

## Baseline (warm, median of 6, ~2.8K prompt, thinking on)

| metric | value |
|---|---:|
| c1 decode median (8 runs) | **233 tok/s** (219–248, ±4.5%) |
| prefill, small prompt | ~3.0K tok/s |
| prefill @172K / 262K / 480K tokens | 8,275 / 9,015 / 6,263 tok/s |
| decode @172K / 262K / 480K tokens | 84 / 79 / 48 tok/s |
| TTFT short | 90–150 ms |
| server load | ~19 s |

Baseline sits at ~90% of the speculative-decoding decode ceiling.

## Experiments (one lever at a time, controls on both sides)

| lever | candidate | controls | verdict |
|---|---:|---:|---|
| `--ram-mode mmap` | 230.8 decode, prefill 649 | 232.9 / 230.9, prefill ~3050 | **rejected** as default: prefill −79%, decode neutral. Keep as low-RAM option (~5 GiB vs 9.5 GiB). |
| `--pool-workers 5` | 121.2 | — | rejected (settle incomplete, slower) |
| `--pool-workers 11` | 243.6 → repeat 217.8 | 226.2 / 219.2 | rejected (not reproducible) |
| `--prefill-cpu-share 0` | 226.6, prefill 2821 | prefill ~3050 | rejected (no gain) |
| `--spec 4` | 218.0 | 244.7 | rejected (worse) |
| `--vram-reserve-mib 1000` | 243.5 | 244.7 / 247.9 | rejected (no gain) |

## Stability gates (needle retrieval, exact match)

| prompt tokens | share of 512K window | retrieval | prefill | decode |
|---:|---:|---:|---:|---:|
| 172,091 | 33% | 3/3 | 8,275 | 83.9 |
| 262,629 | 50% | 3/3 | 9,015 | 79.3 |
| 480,319 | 92% | 3/3 | 6,263 | 47.8 |

## Verdict

All environment-controllable levers landed inside the ±4.5% noise band or below the controls.
The production configuration is the best found:

```
protected sampler, --ram-mode max (9.5 GiB resident), --pool-workers 9,
--kv int8, --prefill auto:32768, --max-context 524288, --vram-reserve-mib 1250,
--max-running 1
```

Not covered: kernel-level work (out of scope), `--kv nvfp4`/`k8v4` quality trades,
`--ple-io ram` (+11.2 GiB RAM), concurrent multi-request scaling.

## Docker container test (model baked in)

Image `rhyolite-cyberfrost:latest`, 37.9 GB: CUDA 13.4.3 runtime base + engine
(`bin/rhyolite-protected`, built in the devel stage) + Python server/venv + the
Cyber-Frost-35B pack. Built multi-stage on a 1 TB NVMe.

| metric | container |
|---|---:|
| c1 decode median (warm, 6 samples) | **243.1 tok/s** (311.6/244.6/210.2/241.7/320.8/215.2) |
| prefill, 2,809-token prompt | 3,155 tok/s |
| TTFT short | 75 ms |
| needle @131,338 tokens | 3/3, prefill 9,672 tok/s, decode 146 tok/s |
| time to healthy | ~8 s |

Container decode matches the host baseline (233 ± 10 tok/s) — no container overhead.
Note: video input needs ffmpeg libs (not installed in the image); images on.
