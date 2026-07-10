# Awesome Self-Hosted AI Tools [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of open-source, self-hosted AI tools for developers who want to own their infrastructure.

## Contents

- [LLM Routing & Proxy](#llm-routing--proxy)
- [Deployment Automation](#deployment-automation)
- [AI Infrastructure](#ai-infrastructure)
- [Model Serving](#model-serving)
- [Monitoring & Observability](#monitoring--observability)

---

## LLM Routing & Proxy

*Route requests across multiple LLM providers with failover and load balancing.*

- **[AI API Router](https://github.com/anxovatomica/ai-api-router)** — Smart proxy with auto-fallback across Groq, Together, and Fireworks. OpenAI-compatible. Health checks every 60s. Free tier. `Python` `FastAPI`
- [LiteLLM](https://github.com/BerriAI/litellm) — Universal LLM API with 100+ providers. Advanced retry policies. `Python`
- [OpenRouter](https://openrouter.ai/) — Hosted LLM aggregator with 200+ models. Per-token pricing. `SaaS`
- [Cloudflare AI Gateway](https://developers.cloudflare.com/ai-gateway/) — Enterprise LLM proxy with caching and analytics. `SaaS`

## Deployment Automation

*Auto-generate deployment configs for any project.*

- **[Deploy Button Generator](https://github.com/anxovatomica/deploy-button-generator)** — Paste a GitHub repo → get Dockerfile + render.yaml + README badge. Auto-detects 6+ stacks. `Python` `FastAPI`
- [Dokku](https://dokku.com/) — Docker-powered PaaS. Git push to deploy. `Docker` `Bash`
- [Coolify](https://coolify.io/) — Self-hosted Heroku alternative. `PHP` `Laravel`

## AI Infrastructure

*Tools for running AI workloads at scale.*

- [Ollama](https://ollama.com/) — Run LLMs locally. Simple CLI. `Go`
- [vLLM](https://github.com/vllm-project/vllm) — High-throughput LLM serving. `Python` `CUDA`
- [TGI (HuggingFace)](https://github.com/huggingface/text-generation-inference) — Production LLM serving. `Python` `Rust`
- [LocalAI](https://localai.io/) — Self-hosted OpenAI API compatible server. `Go`
- [Off Grid AI Desktop](https://github.com/off-grid-ai/off-grid-ai-desktop) — Local-first macOS app: LLM chat, image gen, dictation, RAG memory, MCP. No cloud. `Electron` `llama.cpp`

## Prediction & Forecasting

*ML models as a service — predict churn, demand, fraud, and more.*

- **[Prophet AI](https://github.com/anxovatomica/prophet-ai)** — 8 ML models in one API: virality, fraud, lead scoring, demand forecasting, price optimization, churn, API failure, sentiment. Real-time. Self-hosted. `Python` `FastAPI` `scikit-learn`

## Model Serving

- [BentoML](https://bentoml.com/) — Model serving framework. `Python`
- [MLflow](https://mlflow.org/) — ML lifecycle management. `Python`

## Monitoring & Observability

- [Langfuse](https://langfuse.com/) — LLM observability. `TypeScript`
- [Phoenix (Arize)](https://github.com/Arize-ai/phoenix) — AI observability. `Python`

---

## Why Self-Hosted?

- **Privacy** — Your data never leaves your infrastructure
- **Cost** — No per-token markup or SaaS fees
- **Control** — No vendor lock-in, no API changes breaking your app
- **Reliability** — No dependency on third-party uptime

## Contributing

PRs welcome! Add your favorite self-hosted AI tool.

1. Fork this repo
2. Add your tool to the relevant section
3. Include: name, link, description, tech stack
4. Keep descriptions under 100 characters

## License

[CC0-1.0](https://creativecommons.org/publicdomain/zero/1.0/)

---

*Maintained by [anxovatomica](https://github.com/anxovatomica). Star this repo if you find it useful!*
