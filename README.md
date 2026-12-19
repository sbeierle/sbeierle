<p align="center">
  <img src="banner_gpu_blueprint.png" alt="Stefan Beierle // Systems Architecture Banner" width="100%">
</p>

### GPU Inference & Runtime Debugging — Fixed-Scope, Async, Remote

> **Stuck serving bugs burn GPU cluster rent and tie up senior engineers.**  
> I isolate cross-layer root causes across **vLLM, SGLang, TensorRT-LLM, and FlashInfer** (NVIDIA CUDA & AMD ROCm) — delivering exact failure boundaries, minimal reproducers, and actionable fix paths.  
> **Written deliverables only · No meeting overhead · Contact:** `stefan.beierle@pm.me`

| Track Record | Target Stacks | Hardware | Mode |
| :---: | :---: | :---: | :---: |
| **27 Cases · 10 PRs (1 Merged)** | **vLLM · SGLang · TRT-LLM · FlashInfer** | **Blackwell / Hopper · ROCm** | **100% Async** |

| Cross-Layer Focus | Coverage | Typical Pain Points |
| :--- | :---: | :--- |
| **Runtime, CUDA Graphs & VMM** | `██████████` | Capture/replay crashes, stale pointers, worker startup OOM |
| **Dispatch & Bindings** | `█████████░` | Strided views, ABI drift, wrong backend routing |
| **Kernels & Memory Bounds** | `█████████░` | `SMEM` cliffs (`sm_120` vs `sm_100`), barriers, spills |
| **Multi-GPU & Collectives** | `███████░░░` | `NCCL` / `NVSHMEM` mismatches, hangs, MNNVL / `IMEX` |

---

### Proof & Deep Dive (For Engineering Teams)

- **[Full Technical Profile & Upstream PRs →](README_EXTENDED.md)** — Complete PR ledger, issue-to-fix chains, stack details, and model audits.
- **[`gpu-kernel-forensics` →](https://github.com/sbeierle/gpu-kernel-forensics)** — Current cross-layer root-cause audits and standalone reproduction harnesses.
- **[`inference-fail-lab` →](https://github.com/sbeierle/inference-fail-lab)** — Archive Volume 1 (`CASE-001`–`CASE-019`) and bare-metal verification matrices.
- **[Overview Page (`sbeierle.github.io`) →](https://sbeierle.github.io)** — Compact non-GitHub summary for decision-makers.

---

`stefan.beierle@pm.me` · [LinkedIn](https://www.linkedin.com/in/stefan-beierle/) · [ORCID `0009-0005-8512-3839`](https://orcid.org/0009-0005-8512-3839) · Karlsruhe & Makkah · DE / EN / AR

<details>
<summary>العربية</summary>

<div dir="rtl">

**ستيفان بايرلي — تحليل أعطال أنظمة الاستدلال على وحدات معالجة الرسومات (عن بُعد)**  
عزل الأسباب الجذرية للأعطال العابرة للطبقات في `vLLM` و `SGLang` و `TensorRT-LLM` و `FlashInfer` (`NVIDIA CUDA` / `AMD ROCm`) مع نصوص إعادة إنتاج مصغّرة وتقارير مكتوبة بالكامل دون اجتماعات.  
**للتواصل:** `stefan.beierle@pm.me` · [الملف التقني الكامل وسجل المساهمات](README_EXTENDED.md)

</div>
</details>
