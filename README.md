<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header.svg" alt="El Mehdi El Kasmi. Applied AI, ML engineering, AI research." width="900">
</picture>

**Now:** AI researcher at Inria, Paris · Applied mathematics & AI at **Mines Paris – PSL** × Master in Management at **HEC Paris** · Cornell Johnson exchange, Fall 2026

[LinkedIn](https://www.linkedin.com/in/el-mehdi-el-kasmi-70840b291/) · [Email](mailto:elmehdi.elkass@gmail.com) · Open to Applied AI Engineering, Forward Deployed Engineering and ML Engineering roles, and an end-of-studies internship (6 months, 2027).

## About

I build LLM systems meant for production (agents, gateways, guardrails) and measure them with real evals, backed by research on time series and anomaly detection.

- **Applied AI:** agents with tool use and MCP, LLM routing and fallbacks, guardrails, human-in-the-loop review.
- **LLM evals:** held-out sets, LLM judges, cost/quality trade-offs, confidence intervals.
- **Research:** LLMs for time-series analysis (Inria); unsupervised image anomaly detection with Extreme Value Theory (Mines Paris); deep learning in PyTorch.
- **Production:** FastAPI, Docker, PostgreSQL, Redis, OpenTelemetry.

## Selected work

### [RescueBase](https://github.com/MentaNew/nvidia_dell_hackathon): winner, Dell × NVIDIA BuilderBase hackathon (Cornell, 2026)

<a href="https://mentanew.github.io/nvidia_dell_hackathon/"><img src="assets/rescuebase.png" alt="RescueBase demo: the external internet is offline and an aerial photo still becomes a draft event" width="520" align="right"></a>

- Offline incident log for disaster response: drone imagery and radio audio become source-linked draft events, analysed entirely on a local Dell Pro Max with GB10.
- My part: chose and tested the local models (Qwen3-VL for vision and reasoning, Whisper for radio, served by vLLM), configured to use 45% of the GB10's memory. Team of four.
- **[Live demo](https://mentanew.github.io/nvidia_dell_hackathon/)** · [repo](https://github.com/MentaNew/nvidia_dell_hackathon)

<br clear="right">

### [Blinky](https://github.com/MentaNew/blinky-cleaner-agent): #113 of 4,094, HackerRank Orchestrate AI agent hackathon (2026)

<a href="https://mentanew.github.io/blinky-cleaner-agent/"><img src="assets/blinky.png" alt="Blinky demo: a case the workflow claimed COMPLETE, rebuilt as an INCOMPLETE plan that matches the submitted answer" width="520" align="right"></a>

- Agent that proves whether a customer's data is really deleted: it finds every copy across databases, logs, PDFs and screenshots, and writes the ordered plan to finish the deletion.
- The model investigates, code verifies: 32/32 correct verdicts and 0 wrong steps on the public samples, about $0.33 for the full 518-case run. Solo.
- **[Live demo](https://mentanew.github.io/blinky-cleaner-agent/)** · [repo](https://github.com/MentaNew/blinky-cleaner-agent)

<br clear="right">

### LLM Router

<img src="assets/llm-router.png" alt="LLM Router architecture: API layer, cache, analyzer, policy and adapters, with an offline evaluation harness that tunes the policy" width="520" align="right">

- OpenAI-compatible gateway that sends each request to the cheapest model that can handle it, with fallbacks, circuit breakers shared through Redis, an exact-match cache and per-request cost logging.
- Routing policy learned from an offline eval (LLM judge, policy replay on cost against quality); every request traced with OpenTelemetry.

<br clear="right">

### [Countersign](https://github.com/MentaNew/Countersign): Build What's Next with PayPal and AI hackathon

- Payment gateway for AI agents: the user signs a permission, and the agent can only pay through the gateway, which prices the cart from the merchant catalog and enforces deterministic spending rules before any payment.
- Several agents can shop for the same person at once, each with its own key and limits; disputes go to a review desk. Solo.

## Open source

- [ruflo](https://github.com/ruvnet/ruflo): locking for the claims, tasks, agents and workflows JSON stores ([#4981](https://github.com/ruvnet/ruflo/pull/4981)); embeddings initialisation fix ([#4830](https://github.com/ruvnet/ruflo/pull/4830)). Merged.
- Time-Series-User-Study (a private research repository): motif discovery. Merged.
- [vibe-therapist](https://github.com/puddles-convo/vibe-therapist): serving the helper model on Modal with vLLM ([#79](https://github.com/puddles-convo/vibe-therapist/pull/79)), the overnight research loop and its evaluation ([#50](https://github.com/puddles-convo/vibe-therapist/pull/50), [#60](https://github.com/puddles-convo/vibe-therapist/pull/60), [#84](https://github.com/puddles-convo/vibe-therapist/pull/84)). Merged.
- [pgmpy](https://github.com/pgmpy/pgmpy): General Social Survey dataset ([#3740](https://github.com/pgmpy/pgmpy/pull/3740)). In review.

## Hackathons

| | |
|---|---|
| Dell × NVIDIA BuilderBase, Cornell | **Winner** · [RescueBase](https://github.com/MentaNew/nvidia_dell_hackathon) |
| HackerRank Orchestrate | **#113 of 4,094** · [Blinky](https://github.com/MentaNew/blinky-cleaner-agent) |
| SF AI Research Hackathon | [Vibe Therapist](https://github.com/puddles-convo/vibe-therapist): a support helper that improves its own rules under a fixed safety gate |
| Build What's Next with PayPal and AI | [Countersign](https://github.com/MentaNew/Countersign) |
| Mistral × ClickHouse "Ahead of Time" | Maintenance-window scheduler: a Mistral agent plans, a critic checks every number in code |

## Experience

**AI Researcher, Inria** · May 2026 – present · Paris  
Benchmarking LLMs on time-series tasks against established baselines, for sequential financial-style data; implementing state-of-the-art methods for anomaly detection, motif discovery and segmentation.

**AI Researcher, Centre Statistique et Images (STIM), Mines Paris** · Mar – May 2026 · Paris  
Unsupervised image anomaly detection from the latent representations of models trained on normal data, with Extreme Value Theory for detection thresholds.

**Data Scientist, ChargeViz (EV and energy startup)** · Mar – May 2026 · Paris  
End-to-end demand forecasting model with 80%+ long-term accuracy; A/B experiments to validate model changes.

## Expertise

| Domain | What | Evidence |
|---|---|---|
| LLM applications & agents | Tool calling, MCP, agent loops, guardrails | [RescueBase](https://github.com/MentaNew/nvidia_dell_hackathon), [Blinky](https://github.com/MentaNew/blinky-cleaner-agent), [Countersign](https://github.com/MentaNew/Countersign) |
| LLM evaluation | Held-out sets, LLM judges, Wilson intervals | LLM Router, [Blinky](https://github.com/MentaNew/blinky-cleaner-agent), [Vibe Therapist](https://github.com/puddles-convo/vibe-therapist) |
| LLM infrastructure | Routing, fallbacks, caching, tracing, serving with vLLM | LLM Router, [RescueBase](https://github.com/MentaNew/nvidia_dell_hackathon) |
| Time series | Forecasting with conformal intervals, anomaly detection, motif discovery, LLM benchmarking | Inria, [EVSE forecasting](https://github.com/MentaNew/EVSE-Forecasting), Time-Series-User-Study |
| Deep learning & vision | CNNs, LSTMs, encoder fine-tuning, latent-space anomaly detection | STIM, [Image captioning](https://github.com/MentaNew/Image-captioning) |
| Statistics | Extreme Value Theory, A/B testing, confidence intervals | STIM, ChargeViz |

## Stack

**LLMs & agents:** OpenAI, Anthropic and Mistral APIs · MCP · LangGraph · vLLM · OpenRouter  
**Backend & data:** Python · FastAPI · PostgreSQL · Redis · SQLite · DuckDB · ClickHouse  
**ML:** PyTorch · scikit-learn · LightGBM · XGBoost  
**Observability:** OpenTelemetry · Prometheus · Grafana · Langfuse · Phoenix  
**Engineering:** uv · ruff · pytest · GitHub Actions · Docker Compose

## Earlier projects

- [NBA Intelligence Platform](https://github.com/MentaNew/basketball-perso): resumable scraper → PostgreSQL → XGBoost, clustering and LSTM models → Streamlit dashboard, over 47 seasons.
- [EVSE session forecasting](https://github.com/MentaNew/EVSE-Forecasting): 100-day forecasts for 62K+ charging points with conformal intervals; LightGBM, DuckDB, S3.
- [Fraud detection](https://github.com/MentaNew/Fraud-Detection): LightGBM tuned with Optuna and tracked in MLflow, served by FastAPI with SHAP explanations.
- [Image captioning](https://github.com/MentaNew/Image-captioning): ResNet50 + LSTM on Flickr8k; fine-tuning the encoder tripled BLEU-4.

## Current focus

```yaml
learning: [CS285 deep RL, LLM training (CS336, QLoRA, vLLM), CMU 11-768 AI agents]
building: [LLM Router, public-tender intelligence for SMEs, GSoC 2027 preparation]
open_to:
  - Applied AI Engineering · Forward Deployed Engineering · ML Engineering
  - End-of-studies internship (6 months, 2027)
```

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MentaNew/MentaNew/output/github-contribution-grid-snake-dark.svg">
  <img src="https://raw.githubusercontent.com/MentaNew/MentaNew/output/github-contribution-grid-snake.svg" alt="Contribution graph, animated" width="100%">
</picture>
