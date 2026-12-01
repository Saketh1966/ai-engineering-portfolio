<div align="center">
  <img src="assets/banner.svg" alt="AI Engineering Portfolio Banner" width="100%" />
</div>

# AI, ML, Quantitative Research & Systems Engineering Portfolio

**Author:** Pochampally Saketh — B.S. (Hons.) Physics, IIT Kharagpur  
**GitHub:** [github.com/Saketh1966](https://github.com/Saketh1966)

This showcase organizes **12 independent open-source software products** built from scratch alongside my existing university/internship work, spanning **AI Engineering, Deep Learning Internals, Quantitative Research, LLM Infrastructure & Observability, AI Product Management, and Computational Physics**.

> **Engineering Integrity Note:** Every test pass count and benchmark below reflects measured runs on local CPU hardware in each repository. Simulated LLM providers, synthetic trading histories, and demonstration product datasets are explicitly labeled inside each repository (`is_synthetic: true` / demo mode).

---

## Portfolio Matrix (12 Independent Repositories)

| # | Project | Domain | Repository | Verified Tests | Measured Highlights |
|---:|---|---|---|---|---|
| 1 | **LLMRouter** | AI Infra & Observability | [Saketh1966/llm-router](https://github.com/Saketh1966/llm-router) | `11/11` pytest + Vite | `0.439 ms` P50 gateway overhead, `93.66x` cache speedup, `97.37%` sim savings |
| 2 | **RepoMind** | AI Engineering & Agents | [Saketh1966/repomind](https://github.com/Saketh1966/repomind) | `3/3` pytest + Vite | `300.82 ms` Tree-sitter + Qdrant index, `0.73 ms` P50 hybrid search |
| 3 | **AgentForge** | AI Engineering & Agents | [Saketh1966/agentforge](https://github.com/Saketh1966/agentforge) | `2/2` pytest + Vite | `37.694 ms` LangGraph compile, `92.666 ms` P50 multi-agent run |
| 4 | **QuantLab** | Quant & Scientific Computing | [Saketh1966/quantlab](https://github.com/Saketh1966/quantlab) | `3/3` pytest + Vite | `69.57 ms` 3-asset backtest, zero look-ahead/leakage checks, `70.06 ms` 500-path MC |
| 5 | **TensorLite** | ML & Deep Learning | [Saketh1966/tensorlite](https://github.com/Saketh1966/tensorlite) | `6/6` pytest + Vite | Pure NumPy autograd `197.55 ms` (`100.0%` acc) vs `256.45 ms` PyTorch CPU baseline |
| 6 | **ResearchOS** | AI Engineering & Agents | [Saketh1966/research-os](https://github.com/Saketh1966/research-os) | `2/2` pytest + Vite | `0.335 ms` avg literature discovery, `0.014 ms` citation verification |
| 7 | **DataPilot** | AI Product & Data | [Saketh1966/datapilot](https://github.com/Saketh1966/datapilot) | `2/2` pytest + Vite | `11.15 ms` dataset profile (1k rows), `25.14 ms` read-only SQL, `10.73 ms` AST sandbox |
| 8 | **ModelArena** | AI Infra & Observability | [Saketh1966/model-arena](https://github.com/Saketh1966/model-arena) | `1/1` pytest + Vite | `165.07 ms` 3-model evaluation harness |
| 9 | **API Sentinel** | AI Infra & Observability | [Saketh1966/api-sentinel](https://github.com/Saketh1966/api-sentinel) | `1/1` pytest + Vite | `29.5 ms` ingest 500 OTel spans, `0.059 ms` RCA |
| 10 | **NeuralScope** | ML & Deep Learning | [Saketh1966/neuralscope](https://github.com/Saketh1966/neuralscope) | `1/1` pytest + Vite | `7075.05 ms` 50-epoch hook telemetry (`95.2%` val acc, `healthy_fit`) |
| 11 | **ProductPulse** | AI Product & Data | [Saketh1966/product-pulse](https://github.com/Saketh1966/product-pulse) | `3/3` pytest + Vite | `0.0396 ms` two-proportion A/B Z-test, `0.1108 ms` power calc, PM case study |
| 12 | **PhysicsLab AI** | Quant & Scientific Computing | [Saketh1966/physicslab-ai](https://github.com/Saketh1966/physicslab-ai) | `3/3` pytest + Vite | `1.603 ms` 1D Schrödinger (`2.5e-05` err), `3e-06%` RK4 drift vs `122.77%` Euler |

---

## Visual Gallery (Verified Headless UI Captures)

| LLMRouter | RepoMind | AgentForge |
|---|---|---|
| ![LLMRouter](assets/screenshots/01_llm_router.png) | ![RepoMind](assets/screenshots/02_repomind.png) | ![AgentForge](assets/screenshots/03_agentforge.png) |

| QuantLab | TensorLite | ResearchOS |
|---|---|---|
| ![QuantLab](assets/screenshots/04_quantlab.png) | ![TensorLite](assets/screenshots/05_tensorlite.png) | ![ResearchOS](assets/screenshots/06_research_os.png) |

| DataPilot | ModelArena | API Sentinel |
|---|---|---|
| ![DataPilot](assets/screenshots/07_datapilot.png) | ![ModelArena](assets/screenshots/08_model_arena.png) | ![API Sentinel](assets/screenshots/09_api_sentinel.png) |

| NeuralScope | ProductPulse | PhysicsLab AI |
|---|---|---|
| ![NeuralScope](assets/screenshots/10_neuralscope.png) | ![ProductPulse](assets/screenshots/11_product_pulse.png) | ![PhysicsLab AI](assets/screenshots/12_physicslab_ai.png) |

---

## Role Alignment Matrix

- **AI / ML Engineer**: `LLMRouter`, `AgentForge`, `ModelArena`, `RepoMind`, `ResearchOS`
- **Deep Learning Researcher / Framework Engineer**: `TensorLite` (NumPy autograd + Conv2d/BatchNorm parity against PyTorch), `NeuralScope` (forward/backward activation & gradient flow diagnostics)
- **Quantitative Researcher**: `QuantLab` (event-driven zero-leakage backtesting, HMM/ML market regime classification, walk-forward CV, Monte Carlo risk), `PhysicsLab AI` (RK4/Velocity-Verlet solvers, stochastic Ising Monte Carlo)
- **AI Product Manager & Analytics**: `ProductPulse` (A/B Z-test & power design, RICE prioritization, complete PRD & case study), `DataPilot` (NL-to-SQL/Python analytical copilot)
- **Backend / MLOps / Observability Engineer**: `API Sentinel` (OpenTelemetry distributed tracing, anomaly detection & RCA), `LLMRouter` (circuit breakers, semantic caching, PII redaction)
