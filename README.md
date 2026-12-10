# Hi, I'm Pyae Sone

**SUTD Computer Science & Design '30 · Trailblazers Scholar · Incoming Director of ROOTech · Undergraduate Researcher (UROP) · Former AI/ML Engineer Intern**

[![Portfolio](https://img.shields.io/badge/Portfolio-Interactive_3D-7c3aed?style=flat&logo=web)](https://pyaesonep.github.io/neural-network-portfolio)
[![Blog](https://img.shields.io/badge/Blog-dev.to-0A0A0A?style=flat&logo=devdotto&logoColor=white)](https://dev.to/pyaesonep)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?style=flat&logo=linkedin)](https://linkedin.com/in/pyaesonep)
[![Email](https://img.shields.io/badge/Email-Contact-ea4335?style=flat&logo=gmail)](mailto:pyaesone.perfect2014@gmail.com)

---

I build and evaluate AI systems for high-stakes domains, particularly **healthcare and education**.

My path into computing followed more than five years of medical education and clinical training at the University of Medicine 1, Yangon, including Final Part II postings in Obstetrics & Gynaecology and Paediatrics.

I later graduated from Singapore Polytechnic with a **Diploma in Computer Engineering, Diploma with Merit, and a 3.94/4.00 GPA**. During a cybersecurity internship at Singapore's Land Transport Authority, I worked on endpoint hardening, security monitoring, and adversarial testing, improving measured CIS compliance from **44% to 89%**.

At **Tiny Equations** (Jun–Oct 2026), an EdTech startup building a Learning OS for K-12 mathematics, I led a 3-engineer team that shipped a GraphRAG-based question-generation and grading pipeline in 9 days, owning the architecture and all production hardening. I also built the OCR/VLM benchmark that replaced their production document-AI baseline: a locally-run Qwen3-VL-4B beat it on both handwriting CER (0.022 vs 0.108) and word-level IoU (0.718 vs 0.611).

I am now at **SUTD** reading Computer Science and Design as a **Trailblazers International Scholar**, and do undergraduate research with Dr. Rui Cao on diffusion-VLM weaknesses in visual verification.

## Research interests

- Trustworthy multimodal AI and rigorous model evaluation
- OCR, document intelligence, and evidence-preserving AI
- Medical and educational AI
- Vision-language models and their evaluation harnesses
- Local and privacy-conscious inference under real hardware constraints
- Agentic orchestration and cost-aware model routing
- AI security, auditability, and safe failure modes

## Research

### UROP: Diffusion-VLM vs AR-VLM on Visual Verification (with Dr. Rui Cao, SUTD ISTD)

Running ViVerBench (ICLR 2026 Oral; 3,594 rows, 16 tasks) as the first diffusion-vs-autoregressive comparison on a published benchmark with published AR reference numbers.

- Reproduced AR references within tolerance on an 8×A40 box: Qwen2.5-VL-7B 0.5824 (paper 0.570), OmniVerifier-7B 0.6265 (paper 0.653)
- Diagnosed DiffusionVL-Qwen2.5VL-7B's apparent 0.0689 collapse as a **format artifact, not a vision failure**: stripping the JSON scaffold recovers a 91.7% parse rate, but the model then answers True 97% of the time and lands at 51% accuracy, statistically indistinguishable from always-True
- Conclusion so far: the AR-to-diffusion conversion destroys structured-instruction following while the vision encoder itself stays intact
- Current phase: likelihood probes over the 520-row physics slice

## Selected work

### [VLM-OCR for Handwritten Essay Feedback](https://github.com/PyaesoneP/vlm-ocr-research)

Empirical evaluation of 14 OCR and vision-language models for handwritten document understanding.

- Built evaluation pipelines for CER, WER, bounding-box IoU (vs 1,891 IAM XML words), and reading order (Kendall's τ)
- Detected a dataset confound that allowed models to read printed text instead of handwriting, then rebuilt the benchmark around cropped handwriting
- Named the **"Truthfulness Confound"**: fluent models silently auto-correct student errors (`minuts` → `minutes`) before the grading stage ever sees them

### [VRAM-Planner](https://github.com/PyaesoneP/VRAM-Planner)

Zero-dependency Python tool that predicts how any GGUF model fits on your GPU *before* you load it.

- Parses GGUF files byte-level for exact tensor sizes, so dense, MoE, sliding-window, hybrid-SSM, and multimodal layouts all come out right
- Emits the exact layer split, expert offload, and maximum context; the one estimated term is re-fittable to your machine with a sweep/fit harness
- Every config is badged `measured` or `estimated`, and when the two disagree the tool says why
- ~18.6k lines, stdlib only, CLI plus self-served web UI; validated on an RTX 5070 Ti Laptop 12GB

### [Aegis-MD](https://github.com/PyaesoneP/Aegis-MD)

A local-first emergency-department triage research prototype combining deterministic safety rules, MedGemma, RAG, computer vision, and adversarial safeguards.

- Designed around local inference and privacy-conscious deployment; patient data never leaves the device
- 332 backend tests with 94% coverage; CI/CD, Docker deployment, monitoring, and prompt-injection defences
- Research prototype only; not clinically validated

### [Real-time ASL Fingerspelling Recognition](https://github.com/PyaesoneP/ASL-recognition-with-PyTorch)

A webcam-to-text ASL fingerspelling recogniser: browser-side MediaPipe hand tracking, a MobileNetV2 classifier on ONNX Runtime, and a live sentence transcript streamed over WebSocket.

- Diagnosed and fixed a broken stratified split that had left several of the 29 classes entirely untrained, then rebuilt training on MediaPipe hand crops to remove a train/serve skew
- Hardened the public FastAPI service: per-connection sessions, CORS lockdown, and decompression-bomb guards
- Honest evaluation: the 99.54% held-out accuracy is within-distribution; the repo documents the single-environment dataset's real-world generalisation gap rather than overstating the number

### [Convolutional Neural Network from Scratch](https://github.com/PyaesoneP/custom-nn)

A CNN implemented in pure NumPy without deep-learning frameworks: manual forward/backward propagation through Conv2D, MaxPool, and Dense layers, vectorised convolution with `im2col`/`col2im`, Adam, and FastAPI deployment. Documents failed experiments alongside the ones that worked.

### [Interactive Neural-Network Portfolio](https://github.com/PyaesoneP/neural-network-portfolio)

A Three.js portfolio that represents my projects, skills, and career progression as an animated neural network with real-time data flow and BFS path tracing.

## Writing

- [Same weights, same prompt, different triage level](https://dev.to/pyaesonep/same-weights-same-prompt-different-triage-level-475i) — why quantised models produce different outputs across hardware, and what that means for reproducibility in safety-sensitive AI
- [I opened a PR from bed using a 4-bit local model as the orchestrator](https://dev.to/pyaesonep/i-opened-a-pr-from-bed-using-a-4-bit-local-model-as-the-orchestrator-4e61) — a 35B-A3B MoE at 4-bit handles intent and dispatch while stronger agents implement; honest limitations included

## Leadership

### Incoming Director of ROOTech, 15th ROOT (SUTD Robotics Club)

Selected 7 Dec 2026 following the EnROOT leadership trial. ROOTech is ROOT's tech department: it owns the club website (root.sutd.edu.sg), digital forms, internal tools for other departments, event tech support, and *What The Hack* — with a seat on the club cabinet.

- Scope from day one: leading a team, not shipping solo — my output is the team's output plus department health
- Term begins with the DIVE: Into Leadership camp in January 2027

## Community

**AI လေ့လာကြမယ် (Let's Learn AI Together)** — a free Burmese-language AI/ML education initiative I run on Facebook and TikTok, translating ML/DL concepts for students in Myanmar with limited access to English-language resources.

## Technical toolkit

**ML and research:**  
`Python` · `PyTorch` · `TensorFlow` · `NumPy` · `Hugging Face` · `OpenCV` · `Scikit-learn`

**ML systems:**  
`FastAPI` · `Docker` · `llama.cpp` · `GGUF` · `GraphRAG` · `Neo4j` · `RAG` · `Prometheus` · `CI/CD`

**Cloud and infrastructure:**  
`Google Cloud` · `Cloud Run` · `Vertex AI` · `Linux` · `Kubernetes fundamentals`

**Security:**  
`Endpoint hardening` · `CrowdStrike Falcon` · `Microsoft Sentinel` · `Red/Purple Teaming` · `AI Security`

## Currently

- Finishing SUTD Term 1, then deepening UROP work on diffusion-VLM physics evaluation
- Preparing to take over as Director of ROOTech (Jan 2027): handover with the outgoing team and a listen-first first month
- Keeping local-inference tooling and honest benchmarking going on a 12GB laptop
- Open to **undergraduate research (RA/UROP)** in trustworthy AI, computer vision, medical AI, and educational AI
- Targeting AI/ML internships for late 2027
