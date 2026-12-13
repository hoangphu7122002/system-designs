# System designs

Architecture diagrams of projects whose code is private.

## GMCO — web platform on AWS

Serverless web platform for a meditation community: React apps on CloudFront + S3, API Gateway HTTP to FastAPI functions, Supabase Postgres and Auth, campaign email through SQS and SES, scheduled jobs on EventBridge, Terraform + SAM delivery for dev and prod.

![GMCO architecture](gmco/gmco-architecture.png)

## Landingly — design search over real landing pages

SvelteKit on EC2 (Docker Compose), semantic search with OpenAI embeddings and pgvector on Supabase, images through Cloudinary, offline Python pipelines that crawl, label and embed landing-page sections.

![Landingly architecture](landingly/landingly-architecture.png)

## CallBot — Vietnamese AI voice agent for phone calls

![CallBot architecture](callbot/callbot-architecture.png)

Phone calls land on FreeSWITCH. A listener queues each call on RabbitMQ when a worker is free, or parks it in Redis with hold music until a pusher frees it. Workers run on Docker Swarm, one call each: voice detection, ASR, LLM, text normalization for speech, then in-house TTS, played back over ESL until hang-up. Every stage logs its latency to Postgres; Prometheus, Grafana and Alertmanager watch the fleet. Offline, recorded and labelled audio trains the TTS voices and benchmarks ASR options.

## Production LLM services — generic view

Generalized diagrams of LLM services I run in production (no internal names, numbers or schemas).

**Review-reply agent:** a LangChain + LangGraph state machine on serverless containers. Router, parallel matcher and context prefetch, loyalty incentive from a prefetched profile, generation with a cached prompt prefix, deterministic rule checks, a bounded repair loop and one fallback model.

![Review-reply agent](llm-production/reply-agent-architecture.png)

**LLM platform:** a shared Python/TypeScript SDK for gateway calls, an AI Gateway with per-service access and budgets, direct fallback when the gateway is down, and one CI/CD template from staging to prod in two regions with one-step rollback.

![LLM platform](llm-production/llm-platform-architecture.png)

**Tracing and monitoring, two flows:** first a self-hosted Langfuse on EC2 (Postgres, ClickHouse, Redis) with an hourly export to Delta; now OTLP spans written straight into a Unity Catalog table. An hourly job prices every call and feeds dashboards and alerts.

![Tracing and monitoring](llm-production/observability-architecture.png)

**Evaluation:** one framework, two ways to grade. Single-turn replies and summaries are replayed from production and scored by LLM rubric judges; agents run each question up to k times with real tools and are graded by oracles against live SQL (pass^k). Weekly monitoring scores sampled live traffic with a judge job per service. Judges are audited with Cohen's kappa. dbt scorecards feed a score dashboard and a ship-or-roll-back gate, and an optimization loop re-runs evals to find the cheapest model or prompt that still passes.

![Evaluation](llm-production/eval-architecture.png)
