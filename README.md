<p align="center">
  <img src="sb_background.png" alt="Stefan Beierle // Systems Architecture Banner" width="100%">
</p>


# Stefan Beierle

**Systems Architect | Mechanistic Interpretability & AI Safety Specialist | High-Throughput Inference Engineering**

Independent researcher and systems architect focusing on sovereign runtime resilience, local bare-metal inference, and mechanistic interpretability. My work bridges low-level accelerator telemetry (CUDA/ROCm, virtual memory management, distributed fabrics) with latent activation steering and critical infrastructure AI safety.

---

### 🔬 Core Architecture & Research Domains

- **Inference Engine Telemetry & Scaling:** Root-cause forensics for vLLM & SGLang (KV-cache thrashing, Radix-tree eviction, multi-process CUDA driver context taxes, distributed NCCL/IMEX topologies).
- **Mechanistic Interpretability & Latent Control:** Neural weight patching (`down_proj`, `lm_head`), activation steering, and deterministic safety override design for sovereign deployment.
- **Bare-Metal & Accelerated Infrastructure:** Custom ROCm builds, NVIDIA multi-node fabrics (MNNVL), kernel-level profiling, and memory-bandwidth bounded roofline optimization.
- **Adversarial Resilience & Evaluation:** White-box safety verification, constraint leakage analysis, and alignment stress-testing.

---

### 📦 Key Projects & Audits

- **[BlackSky-Havarie / Venom](https://github.com/sbeierle)** – Open-source frameworks for mechanistic interpretability, latent control steering, and runtime emergency override.
- **[mistral-downproj-rlhf-patch](https://github.com/sbeierle/mistral-downproj-rlhf-patch)** – Targeted activation steering and surgical representation patching via projection subgraphs.
- **Upstream Inference Telemetry** – Root-cause isolation for high-worker VMM initialization bottlenecks on next-gen multi-node architectures (SGLang).

---

### 🛠️ Technology Stack & Telemetry

- **Engines & Serving:** vLLM, SGLang, llama.cpp, Triton, PyTorch
- **Hardware & Drivers:** AMD ROCm (RDNA3 / CDNA), NVIDIA CUDA / MNNVL, Linux Bare-Metal, PCIe/Fabric Diagnostics
- **Languages:** Python, C/C++, Bash

---

### 🌐 Presence & Publications

- **Locations:** Karlsruhe, Germany | Makkah, Saudi Arabia
- **ORCID:** [0009-0005-8512-3839](https://orcid.org/0009-0005-8512-3839)
- **Languages:** 🇩🇪 German (Native) | 🇺🇸 English (Fluent) | 🇸🇦 Arabic (Professional)

---

# ستيفان بيرله

**مهندس معماري للأنظمة | باحث في أمن الذكاء الاصطناعي والتفسير الميكانيكي | متخصص في كفاءة الاستدلال عالي الأداء**

مهندس وباحث مستقل يركز على استقلالية تشغيل النماذج الكبيرة (LLMs)، وتحليل الآليات العصبية الداخلية (Mechanistic Interpretability)، والتحقق من موثوقية البنى التحتية الحساسة. يرتكز عملي على تحسين أداء المعالجات ومراقبة بروتوكولات الاتصال (CUDA / ROCm / MNNVL) وتوجيه التنشيط العصبي في النماذج محلياً.

### 🔧 مجالات التركيز التقنية:
- **تحليل أعطال بيئات الاستدلال:** تشخيص مشاكل الذاكرة وجدولة المهام في محركات الاستدلال المتقدمة (vLLM / SGLang).
- **التفسير الميكانيكي وتعديل الأوزان:** توجيه التنشيط العصبي الداخلي وهندسة بروتوكولات الأمان دون الاعتماد على السحابة.
- **البنى التحتية الصلبة (Bare-Metal):** بناء بيئات مخصصة لـ ROCm و CUDA، وتحليل كفاءة الذاكرة وعرض النطاق الترددي للشرائح الحوسبية.
