<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header.svg" alt="El Mehdi El Kasmi. Applied AI, ML engineering, AI research." width="900">
</picture>

**Now:** AI researcher at Inria, Paris  
**Studies:** Applied mathematics & AI at Mines Paris – PSL × Master in Management at HEC Paris · Cornell Johnson exchange, Fall 2026  
**Open to:** Applied AI Engineering · Forward Deployed Engineering · ML Engineering · end-of-studies internship (6 months, 2027)

[LinkedIn](https://www.linkedin.com/in/el-mehdi-el-kasmi-70840b291/) · [Email](mailto:elmehdi.elkass@gmail.com)

## About

I build LLM systems meant for production (agents, gateways, guardrails) and measure them with real evals, backed by research on time series and anomaly detection.

- **Applied AI:** agents with tool use and MCP, LLM routing and fallbacks, guardrails, human-in-the-loop review.
- **LLM evals:** held-out sets, LLM judges, cost/quality trade-offs, confidence intervals.
- **Research:** LLMs for time-series analysis (Inria); unsupervised image anomaly detection with Extreme Value Theory (Mines Paris); deep learning in PyTorch.
- **Production:** FastAPI, Docker, PostgreSQL, Redis, OpenTelemetry.

## Selected work

<table>
<tr>
<td width="50%" valign="middle">
<h3><a href="https://github.com/MentaNew/nvidia_dell_hackathon">RescueBase</a></h3>
<ul>
<li><b>Winner</b>, Dell × NVIDIA BuilderBase hackathon (Cornell, 2026). Offline incident log for disaster response: drone imagery and radio become source-linked draft events, analysed on a local Dell GB10.</li>
<li>My part, in a team of four: chose and tested the local models (Qwen3-VL and Whisper, served by vLLM), configured to use 45% of the GB10's memory.</li>
</ul>
<p><b><a href="https://mentanew.github.io/nvidia_dell_hackathon/">▶ Live demo</a></b> · <a href="https://github.com/MentaNew/nvidia_dell_hackathon">Code</a></p>
</td>
<td width="50%" valign="middle"><a href="https://mentanew.github.io/nvidia_dell_hackathon/"><img src="assets/rescuebase.png" alt="RescueBase demo: the external internet is offline and an aerial photo still becomes a draft event" width="100%"></a></td>
</tr>
<tr>
<td width="50%" valign="middle">
<h3><a href="https://github.com/MentaNew/blinky-cleaner-agent">Blinky</a></h3>
<ul>
<li><b>#113 of 4,094</b>, HackerRank Orchestrate (2026). Solo. Finds every copy of a person's data across databases, logs, PDFs and screenshots, and proves whether a deletion is really complete.</li>
<li>The model investigates, code verifies: 32/32 correct verdicts and 0 wrong steps on the public samples, about $0.33 per full run.</li>
</ul>
<p><b><a href="https://mentanew.github.io/blinky-cleaner-agent/">▶ Live demo</a></b> · <a href="https://github.com/MentaNew/blinky-cleaner-agent">Code</a></p>
</td>
<td width="50%" valign="middle"><a href="https://mentanew.github.io/blinky-cleaner-agent/"><img src="assets/blinky.png" alt="Blinky demo: a case the workflow claimed COMPLETE, rebuilt as an INCOMPLETE plan that matches the submitted answer" width="100%"></a></td>
</tr>
<tr>
<td width="50%" valign="middle">
<h3>LLM Router</h3>
<ul>
<li>OpenAI-compatible gateway that sends each request to the cheapest model that can handle it, with fallbacks, a cache and per-request cost logging.</li>
<li>Routing policy learned from an offline eval (LLM judge, policy replay on cost against quality); circuit breakers shared through Redis; OpenTelemetry tracing.</li>
</ul>
<p><i>Code public soon</i></p>
</td>
<td width="50%" valign="middle"><img src="assets/llm-router.png" alt="LLM Router architecture: API layer, cache, analyzer, policy and adapters, with an offline evaluation harness that tunes the policy" width="100%"></td>
</tr>
<tr>
<td colspan="2" valign="middle">
<h3><a href="https://github.com/MentaNew/Countersign">Countersign</a></h3>
<ul>
<li>PayPal × AI hackathon (2026). Solo. A payment gateway for AI agents: an agent can only pay through it, under a permission the user signed.</li>
<li>Prices the cart from the merchant catalog and enforces deterministic spending rules; several agents per person, each with its own key and limits.</li>
</ul>
<p><a href="https://github.com/MentaNew/Countersign">Code</a></p>
</td>
</tr>
</table>

## Experience

### AI Researcher · Inria

<sub>May 2026 – present · Paris</sub><br>
Benchmarking LLMs on time-series tasks against established baselines, for sequential financial-style data; implementing state-of-the-art methods for anomaly detection, motif discovery and segmentation.

### AI Researcher · Centre Statistique et Images (STIM), Mines Paris

<sub>March – May 2026 · Paris</sub><br>
Unsupervised image anomaly detection from the latent representations of models trained on normal data, with Extreme Value Theory for detection thresholds.

### Data Scientist · ChargeViz, EV and energy startup

<sub>March – May 2026 · Paris</sub><br>
End-to-end demand forecasting model with 80%+ long-term accuracy; A/B experiments to validate model changes.

## Open source

- [ruflo](https://github.com/ruvnet/ruflo): locking for the claims, tasks, agents and workflows JSON stores ([#4981](https://github.com/ruvnet/ruflo/pull/4981)); embeddings initialisation fix ([#4830](https://github.com/ruvnet/ruflo/pull/4830)). Merged.
- [vibe-therapist](https://github.com/puddles-convo/vibe-therapist): serving the helper model on Modal with vLLM ([#79](https://github.com/puddles-convo/vibe-therapist/pull/79)), the overnight research loop and its evaluation ([#50](https://github.com/puddles-convo/vibe-therapist/pull/50), [#60](https://github.com/puddles-convo/vibe-therapist/pull/60), [#84](https://github.com/puddles-convo/vibe-therapist/pull/84)). Merged.
- Time-Series-User-Study (a private research repository): motif discovery. Merged.
- [pgmpy](https://github.com/pgmpy/pgmpy): General Social Survey dataset ([#3740](https://github.com/pgmpy/pgmpy/pull/3740)). In review.

## Hackathons

| Event | Result |
|---|---|
| Dell × NVIDIA BuilderBase, Cornell | **Winner** with [RescueBase](https://github.com/MentaNew/nvidia_dell_hackathon) |
| HackerRank Orchestrate | **#113 of 4,094** with [Blinky](https://github.com/MentaNew/blinky-cleaner-agent) |
| SF AI Research Hackathon | [Vibe Therapist](https://github.com/puddles-convo/vibe-therapist): a support helper that improves its own rules under a fixed safety gate |
| Build What's Next with PayPal and AI | [Countersign](https://github.com/MentaNew/Countersign): a payment gateway for AI agents |
| Mistral × ClickHouse "Ahead of Time" | A maintenance-window scheduler: a Mistral agent plans, a critic checks every number in code |

## Expertise

| Domain | What | Evidence |
|---|---|---|
| LLM applications & agents | Tool calling, MCP, agent loops, guardrails | [RescueBase](https://github.com/MentaNew/nvidia_dell_hackathon), [Blinky](https://github.com/MentaNew/blinky-cleaner-agent), [Countersign](https://github.com/MentaNew/Countersign) |
| LLM evaluation | Held-out sets, LLM judges, Wilson intervals | LLM Router, [Blinky](https://github.com/MentaNew/blinky-cleaner-agent), [Vibe Therapist](https://github.com/puddles-convo/vibe-therapist) |
| LLM infrastructure | Routing, fallbacks, caching, tracing, serving with vLLM | LLM Router, [RescueBase](https://github.com/MentaNew/nvidia_dell_hackathon) |
| Time series | Forecasting with conformal intervals, anomaly detection, motif discovery, LLM benchmarking | Inria, [EVSE forecasting](https://github.com/MentaNew/EVSE-Forecasting) |
| Deep learning & vision | CNNs, LSTMs, encoder fine-tuning, latent-space anomaly detection | STIM, [Image captioning](https://github.com/MentaNew/Image-captioning) |
| Statistics | Extreme Value Theory, A/B testing, confidence intervals | STIM, ChargeViz |

## Stack

<table>
<tr>
<td><b>LLMs & agents</b></td>
<td>
<img src="https://img.shields.io/badge/OpenAI%20API-24292f?style=flat-square" alt="OpenAI API"> <img src="https://img.shields.io/badge/Anthropic%20API-24292f?style=flat-square&logo=anthropic&logoColor=white" alt="Anthropic API"> <img src="https://img.shields.io/badge/Mistral%20API-24292f?style=flat-square&logo=mistralai&logoColor=white" alt="Mistral API"> <img src="https://img.shields.io/badge/MCP-24292f?style=flat-square&logo=modelcontextprotocol&logoColor=white" alt="MCP"> <img src="https://img.shields.io/badge/LangGraph-24292f?style=flat-square&logo=langgraph&logoColor=white" alt="LangGraph"> <img src="https://img.shields.io/badge/vLLM-24292f?style=flat-square&logo=vllm&logoColor=white" alt="vLLM"> <img src="https://img.shields.io/badge/OpenRouter-24292f?style=flat-square&logo=openrouter&logoColor=white" alt="OpenRouter">
</td>
</tr>
<tr>
<td><b>Backend & data</b></td>
<td>
<img src="https://img.shields.io/badge/Python-24292f?style=flat-square&logo=python&logoColor=white" alt="Python"> <img src="https://img.shields.io/badge/FastAPI-24292f?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI"> <img src="https://img.shields.io/badge/PostgreSQL-24292f?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL"> <img src="https://img.shields.io/badge/Redis-24292f?style=flat-square&logo=redis&logoColor=white" alt="Redis"> <img src="https://img.shields.io/badge/SQLite-24292f?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite"> <img src="https://img.shields.io/badge/DuckDB-24292f?style=flat-square&logo=duckdb&logoColor=white" alt="DuckDB"> <img src="https://img.shields.io/badge/ClickHouse-24292f?style=flat-square&logo=clickhouse&logoColor=white" alt="ClickHouse">
</td>
</tr>
<tr>
<td><b>ML</b></td>
<td>
<img src="https://img.shields.io/badge/PyTorch-24292f?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch"> <img src="https://img.shields.io/badge/scikit--learn-24292f?style=flat-square&logo=scikitlearn&logoColor=white" alt="scikit-learn"> <img src="https://img.shields.io/badge/LightGBM-24292f?style=flat-square" alt="LightGBM"> <img src="https://img.shields.io/badge/XGBoost-24292f?style=flat-square" alt="XGBoost"> <img src="https://img.shields.io/badge/MLflow-24292f?style=flat-square&logo=mlflow&logoColor=white" alt="MLflow">
</td>
</tr>
<tr>
<td><b>Observability</b></td>
<td>
<img src="https://img.shields.io/badge/OpenTelemetry-24292f?style=flat-square&logo=opentelemetry&logoColor=white" alt="OpenTelemetry"> <img src="https://img.shields.io/badge/Prometheus-24292f?style=flat-square&logo=prometheus&logoColor=white" alt="Prometheus"> <img src="https://img.shields.io/badge/Grafana-24292f?style=flat-square&logo=grafana&logoColor=white" alt="Grafana"> <img src="https://img.shields.io/badge/Langfuse-24292f?style=flat-square" alt="Langfuse"> <img src="https://img.shields.io/badge/Phoenix-24292f?style=flat-square" alt="Phoenix">
</td>
</tr>
<tr>
<td><b>Engineering</b></td>
<td>
<img src="https://img.shields.io/badge/uv-24292f?style=flat-square&logo=uv&logoColor=white" alt="uv"> <img src="https://img.shields.io/badge/ruff-24292f?style=flat-square&logo=ruff&logoColor=white" alt="ruff"> <img src="https://img.shields.io/badge/pytest-24292f?style=flat-square&logo=pytest&logoColor=white" alt="pytest"> <img src="https://img.shields.io/badge/GitHub%20Actions-24292f?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions"> <img src="https://img.shields.io/badge/Docker%20Compose-24292f?style=flat-square&logo=docker&logoColor=white" alt="Docker Compose">
</td>
</tr>
</table>

## Earlier projects

- [NBA Intelligence Platform](https://github.com/MentaNew/basketball-perso): resumable scraper → PostgreSQL → XGBoost, clustering and LSTM models → Streamlit dashboard, over 47 seasons.
- [EVSE session forecasting](https://github.com/MentaNew/EVSE-Forecasting): 100-day forecasts for 62K+ charging points with conformal intervals; LightGBM, DuckDB, S3.
- [Fraud detection](https://github.com/MentaNew/Fraud-Detection): LightGBM tuned with Optuna and tracked in MLflow, served by FastAPI with SHAP explanations.
- [Image captioning](https://github.com/MentaNew/Image-captioning): ResNet50 + LSTM on Flickr8k; fine-tuning the encoder tripled BLEU-4.

## Current focus

```yaml
learning: [CS285 deep RL, LLM training (CS336, QLoRA, vLLM), CMU 11-768 AI agents]
building: [LLM Router, public-tender intelligence for SMEs]
```

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MentaNew/MentaNew/output/github-contribution-grid-snake-dark.svg">
  <img src="https://raw.githubusercontent.com/MentaNew/MentaNew/output/github-contribution-grid-snake.svg" alt="Contribution graph, animated" width="100%">
</picture>
