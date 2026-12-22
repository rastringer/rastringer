# Hey, I'm Robin 👋

I'm an **AI Developer Advocate at [Verda](https://verda.com)**, based in the UK.

I build small, readable tools for the parts of AI infrastructure people usually wave their hands at — where latency actually goes in an LLM runtime, which GPU is holding up a collective, and how memory bugs turn into model behaviour. Then I turn what I learn into courses, notebooks and demos.

---

## 🔧 Selected projects

### [llama-lowlatency-runtime](https://github.com/rastringer/llama-lowlatency-runtime)

A low-latency C++20 LLM inference harness on top of `llama.cpp`. It streams tokens straight from `libllama` (no subprocess) and breaks latency down into **TTFT, prefill vs decode, and inter-token p50/p95/p99**, so you can see where the milliseconds actually go.

<sub>C++20 · CMake · llama.cpp</sub>

### [nccl-lens](https://github.com/rastringer/nccl-lens)

A lightweight NCCL communication profiler for distributed GPU workloads. Inject a synthetic slow rank, capture per-rank timing as JSONL, then get Plotly reports that make **tail latency and stragglers** obvious.

<sub>CUDA · MPI · NCCL · Python · Plotly</sub>

### [safe-infer](https://github.com/rastringer/safe-infer)

A tiny educational C++20 inference engine that treats **AI safety and security as systems problems**: memory ownership, unchecked sizes, invalid execution graphs, undefined behaviour. Comes with a nine-lesson course in [`docs/`](https://github.com/rastringer/safe-infer/tree/master/docs), runnable attack examples and a capstone.

<sub>C++20 · CMake · dependency-light</sub>

---

## 📚 Courses, notebooks & explainers

- **[AI Security: Principles & Practice](https://github.com/rastringer/ai_sec_course_resources)** — notebooks and materials for the free course.
- **[ML with JAX and TPUs](https://rastringer.github.io/turbocharge_ml_jax_tpu/)** — course notebooks on training models on TPUs with JAX.
- **[Unravelling Superposition](https://rastringer.github.io/unravelling_superposition_book/)** — a short course on interpreting superposition in neural networks.
- **[Introduction to GPUs and CUDA](https://rastringer.github.io/gpu_cuda_book/)** — GPU architecture and CUDA programming from the ground up.
- **[PromptCraft](https://rastringer.github.io/promptcraft/)** — from language model prompts to a working prototype in three days.

---

## 🧭 What I write about

- **Inference performance** — TTFT, inter-token latency, prefill vs decode, batching and quantisation trade-offs
- **Multi-GPU systems** — NCCL collectives, stragglers, NVLink/InfiniBand, and why it's always the slowest rank
- **AI security** — treating inference engines and agent stacks as attack surfaces
- **Learning by building** — small C++ and Python projects that make infrastructure legible

---

## 🤝 Follow along

I share what I build as I go — inference benchmarks, GPU profiling write-ups, course notes and the occasional code walkthrough.

⭐ **Follow [@rastringer](https://github.com/rastringer)** if you want more low-level AI infrastructure content made approachable. Building on **Verda** and want a walkthrough of something here? Open an issue on any repo and say hi.
