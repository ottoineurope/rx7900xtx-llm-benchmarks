# RX 7900 XTX: Vulkan vs ROCm short-prompt profiling follow-up

Exploratory measurements on a single RDNA 3 workstation. This follow-up responds to a suggestion that quantized matrix multiplication may explain Vulkan prefill performance gaps on AMD GPUs. No patch was applied. Final follow-up including the completed supplementary stock isolated matrix-operation timings.

## Environment and protocol

- Radeon RX 7900 XTX (24 GiB VRAM), Ryzen 9 7900X, 64 GB DDR5 installed.
- Linux 7.0.0-44-generic; RADV Mesa 25.2.8; Vulkan API reported 1.4.318.
- llama.cpp b12969, commit 74e7f4465 on both backends; GNU 11.4.0 (Vulkan) and GNU 13.3.0 (ROCm).
- ROCm 10.0.0; rocprofv3 1.3.5, as reported by the profiler.
- Vulkan1 / ROCm0 explicitly selected. Vulkan device log reports 64 KiB shared memory and KHR_coopmat support; this does not prove the exact shader path of every operation.
- Existing local GGUFs reported as qwen4exp 35B.A3B; model files selected by previously recorded blob name, size and GGUF magic, not freshly hashed.
- `llama-bench`: `-fa on -ctk f16 -ctv f16 -p 512,2048 -n 128 -b 2048 -ub 512 -t 12 -o json -v --fit-target 1536 --fit-ctx 4096`, plus model/device selection and `-r 3` baseline or `-r 1` trace. Actual context 4096. Synthetic inputs, separate pp and tg tests, not a single combined workload.
- Vulkan profiling: `GGML_VK_PERF_LOGGER=1`; ROCm profiling: rocprofv3 kernel and memory-copy tracing. Timing comparisons use only uninstrumented baselines.
- 12/12 model benchmark jobs successful, 36 timing rows (18 baseline, 18 instrumented). The initial isolated test was blocked by missing executables. Both stock test executables were subsequently compiled and the run-only recovery completed the requested isolated performance cases. Hardware occupancy and bank-conflict counters were not collected.

## Baselines (tokens/s, mean of 3 repetitions)

| GGUF | pp512 Vulkan | pp512 ROCm | pp2048 Vulkan | pp2048 ROCm | tg128 Vulkan | tg128 ROCm |
|---|---:|---:|---:|---:|---:|---:|
| Q4_K_M | 2436.77 | 2820.41 | 3118.97 | 3440.17 | 107.10 | 91.87 |
| Q6_K | 736.73 | 1520.72 | 1135.08 | 1667.32 | 59.85 | 55.68 |
| Q8_0 | 414.38 | 792.63 | 676.71 | 1176.41 | 39.63 | 40.90 |

ROCm prefill is faster for all three files: at pp2048, by 10.3%, 46.9%, and 73.8% respectively relative to Vulkan. Vulkan decode is faster for Q4_K_M (+16.6%) and Q6_K (+7.5%); ROCm leads Q8_0 decode (+3.2%). The separate short decode test does not establish long-context decode speed. Exact repeat samples are provided.

## Vulkan operation timings

The following sums use only the selected, logged multi-token operation rows. They cover the profiling invocation, including warmup and multiple pp workloads, not a clean pp2048 interval. The count is the logged multiplicity, not the number of lines. Times are summed as printed, not wall time or a complete GPU utilization breakdown.

| GGUF | MUL_MAT ms | MUL_MAT_ID ms | FLASH_ATTN_EXT ms |
|---|---:|---:|---:|
| Q4_K_M | 648.67 | 644.40 | 33.26 |
| Q6_K | 982.99 | 762.79 | 35.72 |
| Q8_0 | 965.39 | 666.33 | 36.73 |

A useful matched expert-matmul shape is `MUL_MAT_ID m=512 n=8 k=2048 n_expert=256 batch=512` (780 logged operations per file). Weighted means: q4_K 531.36 us, q6_K 648.13 us, q8_0 559.04 us. This is a diagnostic comparison, not a controlled isolated kernel benchmark. Matrix multiplication dominates these selected multi-token timings; Flash Attention is a smaller contributor for these short prompts. The Q8 file has similar or lower summed logged matrix timings than Q6 despite lower end-to-end prefill throughput, so the selected GPU timings alone do not explain the full performance gap. Host work, scheduling, memory placement, transfers and different execution paths remain candidates. No evidence here establishes LDS bank conflicts, occupancy limits, or a particular `BK_STEP` as the cause.

## ROCm traces

The kernel summary covers all traced dispatches across the invocation, not just prefill. The largest summed kernel entry in Q6_K is `mul_mat_q` (555.15 ms), followed by `gated_delta_net_cuda` (541.26 ms, including an unusually long single dispatch); Q8_0's largest entry is `mul_mat_vec_q` (435.14 ms). Full sanitized kernel-name summaries and memory-copy direction counts/durations are provided. Host-to-device copy event counts rise from 3,756 to 19,443 to 32,977 across Q4/Q6/Q8. Copy bytes, precise phase boundaries and GPU busy time are not established. Kernel and copy durations may overlap and must not be added to infer end-to-end speed or compared directly to Vulkan op sums. Initialization and model loading may be included.

## Limitations / interpretation

- Q4_K_M reports 56,376,690,560 parameters and 42/42 layers, versus 55,518,065,792 parameters and 41/41 layers for Q6_K/Q8_0. These are existing model files, not a verified same-checkpoint quantization series. Across-model comparisons are therefore confounded.
- Auto-fit model placement differs across backends. For example, the final Q6_K load reports Vulkan 22,234.96 MiB GPU and 26,401.09 MiB CPU-mapped model buffers; ROCm 21,811.31 MiB GPU and 26,824.74 MiB CPU-mapped. Layer counts alone do not prove all weights reside on GPU. Compiler versions also differ.
- Free swap fell to 333.55 MiB at the lowest recorded point; no job was stopped by memory guards. Baseline job wall times include model loading/fitting and can depend on OS cache state.
- One profiled repetition; profiling changes speed. No patch A/B test or hardware occupancy counters. Small stock correctness cases passed; exact large-shape correctness was not available. No conclusion about long-context accuracy.
- The isolated results below support prioritising Q6_K shader investigation. Only if a candidate patch becomes available would a matched stock/patched comparison and exact-shape correctness check be useful. No further broad benchmarking is necessary.

## Files

- `timings.csv`: checked against original llama-bench JSON; 36 rows with individual samples.
- `placement.csv`: last logged model load buffers and job-level memory/wall metrics; 12 rows.
- `vulkan-*-operation-lines.txt`: selected original operation timing lines, verified present in corresponding stderr, excluding paths and unrelated log data.
- `vulkan-shapes.csv`, `vulkan-operation-summary.csv`: aggregations of those lines. Phase labels inferred from operation shapes, not timed phase markers.
- `rocm-kernel-summary.csv`: profiler-derived dispatch counts and durations by kernel name.
- `rocm-memory-copy-summary.csv`: counts and summed/max durations calculated from original copy event traces.
- No raw ROCm traces, agent IDs, timestamps, personal paths, hostnames, private evidence, or model weights are published.

This is an exploratory follow-up, not a general backend ranking or a validated optimization.

## Completed isolated `MUL_MAT` comparison

Stock source commit: `74e7f44650e264c311e777cd894e24f9847dc050`; tracked source diff empty at recovery. No LLM loaded, no shader or ROCm kernel patch applied. Explicitly selected RX 7900 XTX devices Vulkan1 and ROCm0. Both executable builds succeeded after locally supplying SPIR-V headers and a separate ROCm 10 development SDK. Initial launcher enumeration rejected a deliberately empty filter (exit 1); this was a harness defect, resolved without recompilation. The historical build status is retained separately.

The contributor's exact filter was used on both backends. Three separate uninstrumented invocations each tested four formats. `test-backend-ops` reports its average elapsed time per internal iteration; the table below takes the median of the three invocation averages, not the median of individual kernel dispatches.

```sh
./test-backend-ops perf -b Vulkan1 -o MUL_MAT \
  -p 'type_a=(q8_0|q4_K|q5_K|q6_K),type_b=f32,m=4096,n=512,k=14336,bs=\[1,1\]'
# Same command with the ROCm build and -b ROCm0.
# Repeat each three times with profiling disabled.
# For a separate diagnostic invocation:
GGML_VK_PERF_LOGGER=1 ./test-backend-ops perf -b Vulkan1 -o MUL_MAT \
  -p 'type_a=(q8_0|q4_K|q5_K|q6_K),type_b=f32,m=4096,n=512,k=14336,bs=\[1,1\]'
```

| Format | Vulkan median us/run | ROCm median us/run | Vulkan effective TFLOPS | ROCm effective TFLOPS | ROCm throughput advantage |
|---|---:|---:|---:|---:|---:|
| q4_K | 1224.48 | 1125.86 | 49.11 | 53.41 | 8.76% |
| q5_K | 1272.68 | 1169.17 | 47.25 | 51.43 | 8.85% |
| q6_K | 1625.31 | 1093.34 | 37.00 | 55.00 | 48.66% |
| q8_0 | 1167.87 | 1066.54 | 51.49 | 56.38 | 9.50% |

Effective TFLOPS = 2*m*n*k / elapsed seconds / 1e12 (conventional matrix-operation count, not hardware-counter FLOPS). Throughput advantage = Vulkan time / ROCm time - 1. The three Q6_K measurements were Vulkan 1616.06, 1625.31, 1634.19 us/run and ROCm 1093.72, 1091.49, 1093.34 us/run. This is a clear format-specific outlier for this shape and these builds. It is consistent with the hypothesis that quantized Vulkan matmul merits optimization on RDNA 3, independently of LLM model loading and expert placement. It does not identify the executed shader variant, confirm occupancy or LDS bank conflicts, or establish that RDNA 2 fixes transfer to RDNA 3. Q8_0's isolated gap (9.50%) is much smaller than its pp2048 model-level gap (73.84%), so the isolated shape cannot explain the entire model-level difference.

Small stock CPU-reference correctness cases (`m=16,n=1,k=256`) passed 15/15 on each backend, including repeated/layout variants. The exact performance-shape `test` filter returned "no test case matches the filters" on both; numerical correctness at m=4096,n=512,k=14336 is unassessed, not failed or passed. Perf-mode OK is not a correctness check. One additional instrumented Vulkan invocation was recorded separately; it is not included in the median.

### Additional files

- `isolated-operations.csv`: 24 uninstrumented timing observations, four instrumented timings, and 30 small correctness results. Repeated stock test cases are retained.
- `isolated-summary.csv`: per-format medians, ranges, effective TFLOPS and throughput comparison.
- `vulkan-isolated-operation-lines.txt`: 1,512 original selected Vulkan profiling timing lines.
- `isolated-build-status.csv`: historical build/launcher attempt only, not the final outcome.
- `isolated-recovery-status.csv`: final run-only job outcomes, including unavailable exact correctness cases.

The 36 earlier model timing records were checked against their original benchmark JSON, and isolated result details against the original logs. Only allowlisted timing, shape, status and hardware/software data are included. Raw logs, paths, hostnames, timestamps, prompts, legal material and model weights are excluded.

### Practical interpretation

For this workstation, use ROCm as a starting point for prefill-heavy Q6_K/Q8_0 workloads; consider Vulkan for short Q4_K_M/Q6_K decode. These are measured stock-backend differences, not gains from a new patch. Do not extrapolate short benchmarks to million-token contexts, or claim that smaller quantizations always provide the same accuracy. Normal inference should not enable performance instrumentation. Use the smallest sufficient context and preserve verified memory headroom. Driver or kernel modifications are not recommended without controlled validation.
