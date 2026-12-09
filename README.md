**Local LLM benchmarking on a Radeon RX 7900 XTX: from 4K to nearly 1M input tokens**  
**An exploratory, single-workstation study (December 2026).** This report compares llama.cpp and Ollama with Vulkan and ROCm, weight quantisation, KV-cache precision, synthetic tests and real-document workloads. It is a report of observed results, not a model leaderboard, a legal qualification or a fully reproducible benchmark release.  
**TL;DR**  
- No backend won for every model. In the synthetic runtime screen, llama.cpp Vulkan with Qwen4 Q4_K_M and q8_0 KV finished in 63.8 seconds; llama.cpp ROCm was faster overall for the Q6_K and Q8_0 variants.  
- Qwen4 Q8_0 processed 958,814 actual input tokens and scored 80/80 on a limited synthetic linked-record test. Q6_K scored 80/80 at 479,836 input tokens but only 32/80 at the next depth. These are not measures of exhaustive reasoning.  
- With real published litigation documents, all 40 recorded objective responses passed the revised structural checks. Across 2,956 scheduled answer slots, 2,952 had assessable values, 2,591 were correct under the recorded scoring policy and 2,219 had required-source support on the first pass.  
- At approximately 982K actual input tokens, first-pass supported accuracy was only 58.1% across four completed configurations. A single complete workload took 3.6–4.9 hours. Being able to fit a million-token context does not mean it is efficient or reliable.  
- Grammar-constrained generation, source IDs instead of copied quotations, and deterministic verification were more useful engineering changes than repeatedly increasing model precision. The reference-answer generator also needs further correction.  
**1. Hardware and software**  
  
|  |  |  
| - | - |  
| **Component** |  **Configuration** |  
| GPU |  AMD Radeon RX 7900 XTX, 24 GB GDDR6 (gfx1100 / RDNA 3) |  
| CPU |  AMD Ryzen 9 7900X, 12 cores / 24 threads |  
| RAM |  64 GB DDR5-5200 (installed) |  
| Model storage |  PCIe 5.0 NVMe SSD |  
| OS |  Linux Mint 22.3 |  
| Swap |  2 GiB configured |  
| llama.cpp |  Build b12969, commit `74e7f4465` |  
| Ollama |  0.40.21, as recorded in the test environment |  
| ROCm |  10.0.0, as recorded in the test environment |  
| Mesa |  25.2.8, as recorded in the test environment |  
  
   
Models are identified by the locally recorded tags and quantisations, not by a claim about a newer upstream release. The Qwen4 Q4 model was `qwen4:latest` (Q4_K_M); Q6 and Q8 were imported `ggml-org/Qwen4-35B-A3B-GGUF` variants. The other models were `qwen3.8:27b` (Q4_K_M) and `inkling-2-mini:26b-a5b-iq4_NL`. The last model was included in the runtime screen only. A changing `latest` tag is not a reproducible identifier.  
**2. Synthetic runtime/backend screen**  
The repaired screen recorded 40 combinations: five models, four runtime/backend combinations, two symmetric KV types (f16 and q8_0). Allocated context was 131,072 tokens, with actual input and output recorded separately. The test used a synthetic linked-record workload with 108 scored fields, automatic memory placement, high reasoning effort control, one parallel slot and Flash Attention. The harness classified 39/40 configurations as eligible and 34/40 as perfect. The remaining configuration, Inkling/Ollama Vulkan/q8_0, did not deliver an eligible result; its throughput is not a successful-answer benchmark.  
For comparison, the table below uses q8_0 KV throughout. Each entry is prompt processing tok/s / generation tok/s / setup-and-run seconds, rounded. See [runtime-screen.csv for f16 results, counts and eligibility.](runtime-screen.csv "runtime-screen.csv")  
  
|  |  |  |  |  |  
| - | - | - | - | - |  
| **Model** |  **llama.cpp Vulkan** |  **llama.cpp ROCm** |  **Ollama Vulkan** |  **Ollama ROCm** |  
| Qwen4 Q4_K_M |  2109 / 93.2 / 63.8 |  2382 / 70.2 / 67.4 |  2100 / 92.6 / 65.5 |  2227 / 67.7 / 72.9 |  
| Qwen4 Q6_K |  732 / 52.1 / 148.0 |  1181 / 44.5 / 123.7 |  711 / 49.3 / 147.0 |  1096 / 42.8 / 124.6 |  
| Qwen4 Q8_0 |  417 / 37.0 / 223.0 |  808 / 35.3 / 167.5 |  437 / 34.9 / 232.4 |  768 / 34.0 / 173.6 |  
| Qwen3.8 27B |  658 / 32.7 / 283.3 |  862 / 32.5 / 233.8 |  660 / 32.6 / 279.5 |  856 / 32.7 / 252.5 |  
  
   
The faster generation backend was not always the faster end-to-end backend. Prompt processing matters particularly for document analysis. Generated lengths also differ, so total runtime is a workload observation, not a pure throughput comparison. These are individual observations rather than independent repeated estimates. Ollama raw-prompt tests were used in some cases to control rendering; those results should not be assumed to represent default chat behaviour.  
**Practical runtime lessons**  
- Inspect the rendered prompt and response boundaries, not just whether an API accepts `think: "xhigh"`. Imported GGUF chat templates and native renderers can behave differently. An accepted API setting alone does not prove that the intended reasoning instruction reaches the model.  
- Measure prompt processing, generation, time to final answer, and complete wall time separately. A long reasoning stream can produce impressive tok/s while never delivering an answer.  
- Check the discrete GPU device, particularly on AM5 systems with an integrated GPU. Record actual allocation and offloading; don't assume that requested GPU layers mean the entire model is resident in VRAM.  
- Do not silently downgrade reasoning settings or classify unsupported configurations as zero factual accuracy.  
**3. Synthetic long-context test (llama.cpp ROCm, q8_0 KV)**  
  
|  |  |  |  |  |  |  
| - | - | - | - | - | - |  
| **Model** |  **Allocated context** |  **Actual input tokens** |  **Factual fields** |  **Prompt tok/s** |  **Generation tok/s** |  
| Qwen4 Q6_K |  524,288 |  479,836 |  80/80 |  410.4 |  15.6 |  
| Qwen4 Q6_K |  1,048,576 |  958,814 |  32/80 |  240.3 |  8.2 |  
| Qwen4 Q8_0 |  524,288 |  479,836 |  80/80 |  356.9 |  14.7 |  
| Qwen4 Q8_0 |  1,048,576 |  958,814 |  80/80 |  221.4 |  8.0 |  
| Qwen3.8 27B |  262,144 |  240,031 |  80/80 |  425.7 |  7.4 |  
  
   
The successful 80/80 results use a documented offline scoring correction: the unambiguous `_disclosure` field alias was accepted for `_status`, while the original strict score remained 64/80. This is not a claim of strict schema compliance. The Qwen3.8 corrected context result is from the final deployment-profile report; the underlying completed run archive was not available for this public export. The Q6_K 1M result remains unqualified. [synthetic-context.csv includes all ten recorded depths, including the corrected profile results and the Q6 failure.](synthetic-context.csv "synthetic-context.csv")  
Additional synthetic task screens and validation runs are in [synthetic-tasks.csv. Q6_K achieved 192/192 on catalogue extraction with all three KV types and 160/160 on the limited reasoning task with f16 and q8_0. Q8_0 achieved 74/74 on the coding tests with all three KV types, but its verification performance varied markedly between runs. These results are not general coding or reasoning benchmarks.](synthetic-tasks.csv "synthetic-tasks.csv")  
**4. Real-document workload**  
The later test used frozen workloads derived from **Multi-LexSum**, a published US litigation dataset (not private case files). It tested printed factual values, date ordering and source-claim verification, plus separate open-ended legal analysis. The questions and documents change by stage; this is not a controlled same-task context-length ablation. Qwen3.8 was not tested beyond its recorded native context limit, and the adaptive process routed only Q6_K and Q8_0 to the larger stages.  
**Settings**  
- llama.cpp ROCm, discrete GPU selected, automatic fitting, batch/ubatch 512/512, one slot, Flash Attention enabled.  
- `xhigh` requested, explicit thinking budgets, speculative decoding disabled, temperature 0, seed 800. Actual thinking-budget compliance is not established for every call.  
- Symmetric f16, q8_0 and q4_0 K/V types; no claim about asymmetric cache types or alternative inference engines.  
- No context shifting, no external RAG arm, no fine-tuning.  
- Objective extraction and legal synthesis in separate calls. Schema-constrained JSON answer records with stable source IDs and a bounded assisted repair for failed items. Python extracts the source text rather than requiring models to reproduce it verbatim.  
The exact build-specific launch options for a representative 120K run included:  
```  
--device ROCm0 -c 163840 -b 512 -ub 512 -fa on  
 -ctk q8_0 -ctv q8_0 -np 1 --jinja --offline  
 --reasoning-effort xhigh --reasoning-budget 4096  
 --cache-ram 0 --no-context-shift --fit on --fit-target 1536  
 --fit-ctx 163840 --spec-type none  
   
```  
These are recorded options, not a universal command. Check your build's `--help`, available devices, native model context, and memory headroom first. Use local loopback if running a server.  
**Recorded accuracy (primary configurations only)**  
  
|  |  |  |  |  
| - | - | - | - |  
| **Input stage** |  **Correct / scheduled, first pass** |  **Supported / scheduled, first pass** |  **Supported after assisted repair** |  
| \~4K |  28/28 (100%) |  28/28 (100%) |  28/28 (100%) |  
| \~120K |  612/672 (91.07%) |  561/672 (83.48%) |  659/672 (98.07%) |  
| \~240K |  408/480 (85.00%) |  361/480 (75.21%) |  425/480 (88.54%) |  
| \~480K |  597/672 (88.84%) |  513/672 (76.34%) |  641/672 (95.39%) |  
| \~950K |  543/656 (82.77%) |  381/656 (58.08%) |  576/656 (87.80%) |  
  
   
The repair stage supplied relevant source spans. Its results are **assisted**, not independent retrieval, and must not be pooled with first-pass scores. Counts are per scheduled answer slot, not independent cases or statistical samples. The eight additional 120K document-order checks are included in the CSV, but excluded from this table.  
**Speed and accuracy at \~120K**  
Selected fastest complete workload for each model in this stage; includes setup, extraction, analysis and any assisted repair. All three KV types are in the data file.  
  
|  |  |  |  |  |  
| - | - | - | - | - |  
| **Model** |  **KV** |  **First-pass correct** |  **Supported after repair** |  **Complete workload** |  
| Qwen4 Q4_K_M |  q4_0 |  51/56 |  56/56 |  7.6 min |  
| Qwen4 Q6_K |  q4_0 |  50/56 |  54/56 |  10.2 min |  
| Qwen4 Q8_0 |  f16 |  51/56 |  56/56 |  15.4 min |  
| Qwen3.8 27B |  q4_0 |  51/56 |  54/56 |  15.8 min |  
  
   
A notable outlier: Qwen3.8 with f16 KV generated only 4.92 tok/s at \~120K compared with 28.43 tok/s with q4_0. This is a single observed workload, not a guaranteed speedup.  
**Nearly 1M input tokens**  
All four completed objective requests received 982,233 actual input tokens. The total workload included further assisted repair and legal synthesis requests. Q6_K/q8_0 was interrupted during prompt processing and Q6_K/q4_0 was not started; neither is counted as a factual failure.  
  
|  |  |  |  |  |  |  |  |  
| - | - | - | - | - | - | - | - |  
| **Model** |  **KV** |  **Correct / assessed** |  **First-pass supported** |  **Supported after repair** |  **Objective prompt tok/s** |  **Objective generation tok/s** |  **Full workload min** |  
| Qwen4 Q6_K |  f16 |  137/164 |  97/164 |  143/164 |  195.3 |  8.05 |  282.0 |  
| Qwen4 Q8_0 |  f16 |  133/164 |  84/164 |  150/164 |  176.5 |  6.72 |  294.7 |  
| Qwen4 Q8_0 |  q8_0 |  136/163 |  95/164 |  142/164 |  210.5 |  7.76 |  249.4 |  
| Qwen4 Q8_0 |  q4_0 |  137/163 |  105/164 |  141/164 |  229.8 |  10.37 |  215.4 |  
  
   
Four completed near-1M tests consumed 17h 21m of recorded full-workload time, versus 31h 44m across all 40 recorded real-document observations. The interrupted run reached 747,567 prompt tokens before orderly cancellation, not a hardware fault.  
**5. Memory lessons**  
An earlier guard stopped a Q8 run after ongoing swap-out, even though Linux reported approximately 59.18 GiB `MemAvailable` and 1,357 MiB free swap. `MemAvailable` is an estimate including reclaimable cache, not unused physical RAM. Model hashing and model switching also populate file cache. The revised local launcher used file-specific `POSIX_FADV_DONTNEED` advice after hashing and when moving away from previously used verified weights; that advice is not guaranteed eviction.  
The revised monitor considered swap activity alongside RAM headroom and sustained memory pressure (PSI), retaining protections for low available RAM, OOM events and GPU faults. This was a local experimental policy change, not a recommendation to disable swap or relax guards on other machines. In the 40 recorded observations, there were no new safety stops. Maximum observed VRAM was 23.11 GiB, minimum available RAM was 38.74 GiB, and maximum additional swap was 315.12 MiB. These are sampled observations, not guarantees of future stability.  
**6. Benchmark design lessons and limitations**  
1. Separate runtime completion, structural output validity, exact-value correctness, source support and task coverage. An unparseable response is not proof of zero knowledge.  
2. Use schema constraints and compact independent records, but remember grammar cannot guarantee a complete response before the token cap. Separate objective extraction from long synthesis.  
3. Use source IDs and verify their text locally. Valid IDs do not prove semantic entailment. Keep first-pass scores separate from targeted repair.  
4. Audit reference answers before ranking models. Many chronological errors were correct date pairs in reverse order: at 240K, 37/96 were in the correct order, but 91/96 contained both exact dates regardless of order. Deterministic sorting can handle this part. Other suspected errors include incomplete monetary amounts such as `$57` versus `$57.4 billion`; these have not been silently rescored.  
5. Avoid generalising a synthetic 80/80 score to real-document reasoning. Of 32 recorded legal-analysis requests, 29 were parseable; 18 of those had duplicate analysis IDs. All 3,117 recorded source IDs in parseable analyses existed in the relevant source register, but material contradictions, legal application, omissions and exhaustive issue discovery were not independently adjudicated.  
6. Do not treat 40 cells as independent replications. There are repeated questions, adaptive selection, different document scopes, prompt changes and limited repetitions. Higher quantisation precision did not consistently improve the recorded objective scores. The selected hardware, software and workload may not generalise.  
**7. Suggested starting points, not universal winners**  
- **Fast extraction:** Qwen4 Q4_K_M, q4_0 or q8_0 KV, manageable document sets. The 120K q4_0 result was particularly efficient on this setup.  
- **Larger investigation:** Qwen4 Q6_K with q8_0 as a balanced starting point; use q4_0 if speed and memory are more important and the task-specific results remain adequate.  
- **Difficult findings:** Qwen4 Q8_0 for selected evidence, rather than assuming that higher precision warrants a million-token pass.  
- **Independent review:** Qwen3.8 27B with quantised KV is a candidate for a second model; independent legal verification was not qualified by these tests.  
- Prefer an indexed evidence pipeline and deterministic checks over routine million-token prompts. No RAG comparison was run, so the magnitude of any benefit remains to be measured.  
**8. Included data and provenance**  
  
|  |  |  
| - | - |  
| **File** |  **Description** |  
| [runtime-screen.csv](runtime-screen.csv "runtime-screen.csv") |  40 final repaired synthetic runtime/KV observations |  
| [synthetic-context.csv](synthetic-context.csv "synthetic-context.csv") |  10 synthetic context observations, with strict versus corrected scoring noted |  
| [synthetic-tasks.csv](synthetic-tasks.csv "synthetic-tasks.csv") |  28 role, coding and validation observations; phases retained separately |  
| [real-documents.csv](real-documents.csv "real-documents.csv") |  40 recorded real-document cells plus two unfinished configurations |  
| [real-document-task-groups.csv](real-document-task-groups.csv "real-document-task-groups.csv") |  120 per-cell objective question-group summaries |  
  
   
These are selected, allowlisted numeric and configuration fields from the final saved experiment reports, not raw inference transcripts. Blank fields mean not recorded or not applicable, not zero. Earlier superseded runs, source documents, prompts, responses, full logs, local paths and personal information are not distributed. The original harness and exact frozen evidence/questions are not included, so this is a transparent results summary rather than a turnkey reproduction package. The synthetic and real-document phases used different prompts and scoring rules and must not be pooled.  
[Inference projects:](https://github.com/multilexsum/dataset "https://github.com/multilexsum/dataset") [llama.cpp,](https://github.com/ggml-org/llama.cpp "https://github.com/ggml-org/llama.cpp") [Ollama. No third-party dataset or model weights are redistributed here.](https://github.com/ollama/ollama "https://github.com/ollama/ollama")  
Feedback is welcome on AMD backend performance, long-context memory placement, structured output constraints and reliable task-specific evaluation.  


## December 2026 - RDNA 3 profiling follow-up

Following technical feedback from the llama.cpp community, I completed isolated matrix multiplication tests alongside Vulkan and ROCm operation profiling.

Q6_K exhibited a particularly large isolated performance gap, with ROCm delivering 48.66% higher throughput for the tested matrix dimensions.

[Read the complete profiling report and results](./rdna3-profiling/README.md)

The report includes reproduction commands, individual measurements, numerical correctness results, profiling traces and experimental limitations.
