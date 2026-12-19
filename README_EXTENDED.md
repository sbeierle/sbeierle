← [Back to Overview](README.md)

<p align="center">
  <img src="banner_gpu_blueprint.png" alt="Stefan Beierle // Systems Architecture Banner" width="100%">
</p>

# Stefan Beierle

Independent GPU inference and runtime systems analyst, Makkah, Saudi Arabia (remote).

I trace failures in LLM serving engines (vLLM, SGLang, TensorRT-LLM, FlashInfer) from the visible symptom down to the kernel, dispatch or synchronization path that causes it. Each case ends in a standalone reproduction or a code-level analysis, and where the cause is clear, in a fix submitted upstream.

## Upstream contributions

Status as of 2026-12-19. "open" means submitted and under review, not merged.

| Project | PR | Status | What it addresses |
|---|---|---|---|
| FlashInfer | [#10784](https://github.com/flashinfer-ai/flashinfer/pull/10784) | **merged** (2026-12-15) | `mm_fp4` cuDNN backend: refuse a non-contiguous `out` when the override-shape path is unavailable |
| FlashInfer | [#10498](https://github.com/flashinfer-ai/flashinfer/pull/10498) | open | `mega_mhc`: refuse `split_barriers` shared across plans with separate launch epochs |
| FlashInfer | [#10489](https://github.com/flashinfer-ai/flashinfer/pull/10489) | open | `merge_state_in_place`: validate a float32 `s` and a contiguous byte mask |
| FlashInfer | [#10126](https://github.com/flashinfer-ai/flashinfer/pull/10126) | open | `MixedCommHandler`: broadcast the NVSHMEM uid on device |
| vLLM | [#75825](https://github.com/vllm-project/vllm/pull/75825) | open | Multi-slice FP8 LoRA kernels ([#75787](https://github.com/vllm-project/vllm/issues/75787)): preserve `WEIGHT_DTYPE` and gate `b_scale_ptr` on `use_fp8_w8a8` |
| vLLM | [#71294](https://github.com/vllm-project/vllm/pull/71294) | open | Tracing: delegate OTLP gRPC TLS/insecure selection to the OpenTelemetry SDK |
| vLLM | [#70651](https://github.com/vllm-project/vllm/pull/70651) | open | `dsv3_fused_a_gemm`: guard `mbarrier.init` to lane 0 |
| SGLang | [#53942](https://github.com/sgl-project/sglang/pull/53942) | open | ROCm: native FP8 quantization fallbacks with token padding |
| TensorRT-LLM | [#23140](https://github.com/NVIDIA/TensorRT-LLM/pull/23140) | open, approved, formatter fix pushed | Trace replay: end the steady-state window in completion order |
| SGLang | [#53947](https://github.com/sgl-project/sglang/pull/53947) | closed | QSA pending index-key ring sizing; closed in favour of the earlier [#46125](https://github.com/sgl-project/sglang/pull/46125) |
| LiteLLM | [#55509](https://github.com/BerriAI/litellm/pull/55509) | closed | OpenRouter image-only model routing; superseded by a fix on `main` |

## From issue to fix

Selected cases with the full chain: upstream issue, root-cause write-up, fix.

| Case | Upstream issue | Analysis | Fix |
|---|---|---|---|
| NVSHMEM uid broadcast | [flashinfer#10120](https://github.com/flashinfer-ai/flashinfer/issues/10120) | [case_010](https://github.com/sbeierle/inference-fail-lab/blob/main/cases/case_010_flashinfer_10120_nvshmem_uid_nccl.md) | [flashinfer#10126](https://github.com/flashinfer-ai/flashinfer/pull/10126) |
| `mbarrier.init` race | [vllm#70568](https://github.com/vllm-project/vllm/issues/70568) | [case_011](https://github.com/sbeierle/inference-fail-lab/blob/main/cases/case_011_vllm_70568_dsv3_mbarrier_init.md) | [vllm#70651](https://github.com/vllm-project/vllm/pull/70651) |
| ROCm FP8 padding | [sglang#53652](https://github.com/sgl-project/sglang/issues/53652) | [case_012](https://github.com/sbeierle/inference-fail-lab/blob/main/cases/case_012_sglang_53652_rocm_fp8_padding.md) | [sglang#53942](https://github.com/sgl-project/sglang/pull/53942) |
| QSA pending ring | [sglang#51009](https://github.com/sgl-project/sglang/issues/51009) | [case_013](https://github.com/sbeierle/inference-fail-lab/blob/main/cases/case_013_sglang_51009_qsa_pending_ring.md) | [sglang#53947](https://github.com/sgl-project/sglang/pull/53947) (closed, see above) |

## Repositories

- [**gpu-kernel-forensics**](https://github.com/sbeierle/gpu-kernel-forensics): cross-layer root-cause analysis and standalone diagnostic harnesses for GPU inference runtimes.
- [**inference-fail-lab**](https://github.com/sbeierle/inference-fail-lab): edge-case verification, failure telemetry and kernel invariants in LLM serving engines; home of the case files above.

## Stack

- **Inference engines & kernel libraries:** vLLM, SGLang, TensorRT-LLM, FlashInfer, LiteLLM, PyTorch
- **Kernels, compilers & collectives:** CUDA, ROCm / HIP, Triton, CuTe DSL, PTX (`mbarrier`, `NVSHMEM`, `NCCL`, CUDA Graphs)
- **Hardware & languages:** NVIDIA Hopper / Blackwell (`SM90`, `SM100`, `SM103`, `SM120`, `SM121` / `GB10`), AMD CDNA / RDNA (`gfx942` / `MI300X`, `gfx950` / `MI355X`, `gfx1100`), Python, C/C++

## Model audits

Independent, self-funded measurements of sovereign and open-weight models.

- [**kolibri1-praxistest**](https://github.com/sbeierle/kolibri1-praxistest): Aleph Alpha Kolibri-1 (78B MoE) on H200 with vLLM: throughput, prompt injection, NIS2 compliance questions.
- [**arabic-llm-faraid**](https://github.com/sbeierle/arabic-llm-faraid): Jais-3 vs. Qwen on Islamic inheritance law (Fara'id), citation traps and tokenizer cost.
- [**falcon3-uae-audit**](https://github.com/sbeierle/falcon3-uae-audit): Falcon3-7B-Instruct under UAE statutory frameworks, pilot measurements on one Blackwell MIG slice.
- [**probe-sentinel**](https://github.com/sbeierle/probe-sentinel): probe-based monitoring and counterfactual rewind for studying reward hacking in open-weight code models.

## Contact

- Available for independent runtime audits, failure triage and pre-deployment kernel-path verification (CUDA / ROCm).
- `stefan.beierle@pm.me` · [LinkedIn](https://www.linkedin.com/in/stefan-beierle/) · [ORCID `0009-0005-8512-3839`](https://orcid.org/0009-0005-8512-3839)
- Languages: German (native) · English (fluent) · Arabic (professional)

---

# ستيفان بيرله

محلل مستقل لأنظمة الاستدلال على وحدات معالجة الرسومات وبيئات التشغيل، مكة المكرمة (عن بُعد).

أتتبع أعطال محركات تشغيل النماذج الكبيرة (`vLLM` و `SGLang` و `TensorRT-LLM` و `FlashInfer`) من العرَض الظاهر حتى مسار النواة أو التوزيع أو التزامن المسبب له، وأوثق كل حالة بإعادة إنتاج مستقلة أو تحليل على مستوى الشيفرة، وأقدّم الإصلاح للمشروع الأصلي حين يتضح السبب.

- **التحليل الجنائي لنوى المعالجات ([gpu-kernel-forensics](https://github.com/sbeierle/gpu-kernel-forensics)):** أدوات تشخيص مستقلة وتحليل جذري للأعطال في محركات الاستدلال.
- **مختبر تحليل أعطال الاستدلال ([inference-fail-lab](https://github.com/sbeierle/inference-fail-lab)):** أرشيف الحالات المرجعية مع المساهمات البرمجية المقدّمة للمشاريع مفتوحة المصدر.
- **للتواصل والاستشارات المستقلة:** `stefan.beierle@pm.me` | [ORCID `0009-0005-8512-3839`](https://orcid.org/0009-0005-8512-3839)
