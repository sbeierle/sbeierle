<p align="center">
  <img src="sb_background.png" alt="Stefan Beierle // Systems Architecture Banner" width="100%">
</p>

# Stefan Beierle

**Systems Architect | Mechanistic Interpretability & AI Safety Specialist | High-Throughput Inference Engineering**

Independent researcher and systems architect focusing on sovereign runtime resilience, local bare-metal inference, and mechanistic interpretability. My work bridges low-level accelerator telemetry (CUDA/ROCm, virtual memory management, distributed fabrics) with latent activation steering and critical infrastructure AI safety.

---

### 🔬 Core Architecture & Research Domains

- **Inference Engine Telemetry & Scaling:** Cross-layer root-cause forensics for vLLM, SGLang, TensorRT-LLM, and FlashInfer (speculative decoding & ragged-batch state synchronization, KV-cache & split-reduction mismatches, CUDA Graph lifecycle & varlen replay hazards, multi-process CUDA driver context taxes, distributed NCCL/MNNVL topologies).
- **Mechanistic Interpretability & Latent Control:** Neural weight patching (`down_proj`, `lm_head`), activation steering, and deterministic safety override design for sovereign deployment.
- **Bare-Metal & Accelerated Infrastructure:** Custom ROCm builds, NVIDIA Blackwell (`GB200` / `GB300` / `B200` / `GB10`) & MNNVL fabrics, low-precision microscaling (`NVFP4` / `FP8`) kernel dispatch auditing, and memory-bandwidth bounded roofline optimization.
- **Adversarial Resilience & Evaluation:** White-box safety verification, constraint leakage analysis, and alignment stress-testing.

---

### 📦 Key Projects & Audits

- **[gpu-kernel-forensics](https://github.com/sbeierle/gpu-kernel-forensics)** – Standalone diagnostic harnesses and cross-layer root-cause audits for production GPU inference runtimes (**vLLM**, **SGLang**, **TensorRT-LLM**, **FlashInfer**) across **NVIDIA Blackwell** (`GB200` / `B200` / `GB10`, `SM100`/`SM103`/`SM120`/`SM121`) and **AMD Instinct / Radeon** (`CDNA3.5` / `RDNA4`). Focuses on zero-dependency reproducers for CUDA Graph capture/replay faults, Split-K workspace bounds, distributed rank synchronization, and speculative decoding (`MTP` / `DFlash`) verification paths (`vllm#72991`).
- **[inference-fail-lab](https://github.com/sbeierle/inference-fail-lab)** *(Volume 1 — `CASE-001` through `CASE-019`)* – Systematic root-cause forensics, bare-metal verification matrices, and cross-layer dispatch audits across **vLLM**, **SGLang**, and **FlashInfer** on NVIDIA Blackwell (`GB10` / `GB300 NVL` / `B200`) and AMD CDNA/RDNA (`gfx90a`, `gfx942`/MI300X, `gfx950`/MI355X, `gfx1100`, `gfx1201`). Isolates Python scheduler-to-C++/ASM boundary failures, PTX barrier hazards, and CUDA Graph replay bugs (`vllm#67110` / PR `#66444`, `vllm#62697` / PR `#63735`, `vllm#70568` / PR `#70651`, `sglang#51278` / `ROCm/aiter#7613`, `sglang#53652` / PR `#53942`, `sglang#51009` / PR `#53947`, `flashinfer#9670` / PR `#10034`, `flashinfer#10120` / PR `#10126`).
- **BlackSky-Havarie / Venom** – Open-source frameworks for mechanistic interpretability, latent control steering, and runtime emergency override.
- **mistral-downproj-rlhf-patch** – Targeted activation steering and surgical representation patching via projection subgraphs.
- **Upstream Inference Telemetry** – Root-cause isolation for high-worker VMM initialization bottlenecks on next-gen multi-node architectures (`sglang#45345` / PR `#45384`).

---

### 🛠️ Technology Stack & Telemetry

- **Engines & Kernels:** vLLM, SGLang, TensorRT-LLM, FlashInfer, CUTLASS / CuTeDSL, Triton, llama.cpp, PyTorch
- **Hardware, Formats & Drivers:** NVIDIA CUDA / Blackwell (`GB200` / `B200` / `SM100`–`SM121`, `MNNVL`, `NVFP4` / `FP8`), AMD ROCm (`CDNA2` / `CDNA3` / `CDNA3.5` / `RDNA3` / `RDNA4`), Linux Bare-Metal, PCIe/Fabric Diagnostics
- **Languages:** Python, C/C++, CUDA/PTX, Bash

---

### 🌐 Presence, Audits & Contact

- **Advisory & Audits:** Available for independent cross-layer runtime audits, failure triage, and pre-deployment kernel-path verification (`CUDA` / `ROCm`).
- **Contact:** `stefan.beierle@pm.me` | [LinkedIn](https://www.linkedin.com/in/stefan-beierle/) | [ORCID `0009-0005-8512-3839`](https://orcid.org/0009-0005-8512-3839)
- **Locations:** Karlsruhe, Germany | Makkah, Saudi Arabia
- **Languages:** 🇩🇪 German (Native) | 🇺🇸 English (Fluent) | 🇸🇦 Arabic (Professional)

---

# ستيفان بيرله

**مهندس معماري للأنظمة | باحث في أمن الذكاء الاصطناعي والتفسير الميكانيكي | متخصص في كفاءة الاستدلال عالي الأداء**

مهندس وباحث مستقل يركز على استقلالية تشغيل النماذج الكبيرة (LLMs)، وتحليل الآليات العصبية الداخلية (Mechanistic Interpretability)، والتحقق من موثوقية البنى التحتية الحساسة. يرتكز عملي على تحسين أداء المعالجات ومراقبة بروتوكولات الاتصال (`CUDA` / `ROCm` / `MNNVL`) وتوجيه التنشيط العصبي في النماذج محلياً.

### 🔧 مجالات التركيز التقنية:
- **التحليل الجنائي لنوى المعالجات ([gpu-kernel-forensics](https://github.com/sbeierle/gpu-kernel-forensics)):** أدوات تشخيص مستقلة وتحليل جذري للأعطال في محركات الاستدلال (`vLLM` و `SGLang` و `TensorRT-LLM` و `FlashInfer`) على معماريات `NVIDIA Blackwell GB200` (`NVFP4` / `FP8`) و `AMD Instinct MI355X`.
- **مختبر تحليل أعطال الاستدلال ([inference-fail-lab](https://github.com/sbeierle/inference-fail-lab)):** أرشيف الحالات المرجعية (`CASE-001` إلى `CASE-019`) لتشخيص أعطال الذاكرة وجدولة المهام وتكامل الطبقات البرمجية (`Python / C++ / CUDA / ROCm`) مع مساهمات برمجية مفتوحة المصدر.
- **التفسير الميكانيكي وتعديل الأوزان:** توجيه التنشيط العصبي الداخلي وهندسة بروتوكولات الأمان دون الاعتماد على السحابة.
- **البنى التحتية الصلبة (Bare-Metal):** بناء بيئات مخصصة لـ `ROCm` و `CUDA`، وتحليل كفاءة الذاكرة وعرض النطاق الترددي للشرائح الحوسبية.
- **للتواصل والاستشارات المعمارية المستقلة:** `stefan.beierle@pm.me` | [ORCID `0009-0005-8512-3839`](https://orcid.org/0009-0005-8512-3839)
