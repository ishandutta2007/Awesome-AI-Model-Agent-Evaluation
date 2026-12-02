# Awesome-AI-Model-Agent-Evaluation

# Awesome AI Model & Agent Evaluation [![Awesome](https://awesome.re)](https://awesome.re)



Top AI Model Agent Evaluation (Opensource) 🌟 Star if you like it! 🌟



A curated list of the best open-source AI model & agent evaluation software, LLM-as-a-Judge & trajectory scoring frameworks, agent tracing & observability platforms with built-in evals, RAG & context retrieval evaluation libraries, red-teaming & safety testing scanners, standard model & agent benchmark suites, and commercial SaaS evaluation platforms.



## Contents



- [Open-Source Software](#open-source-software)

  - [Model & Agent Evaluation Frameworks (LLM-as-a-Judge & Trajectory Evals)](#model--agent-evaluation-frameworks-llm-as-a-judge--trajectory-evals)

  - [Tracing, Telemetry & Observability Platforms with Evals](#tracing-telemetry--observability-platforms-with-evals)

  - [RAG, Groundedness & Context Retrieval Evaluation Libraries](#rag-groundedness--context-retrieval-evaluation-libraries)

  - [AI Red-Teaming, Safety, Hallucination & Guardrail Testing](#ai-red-teaming-safety-hallucination--guardrail-testing)

  - [Standard Foundation Model & Agent Benchmark Harnesses](#standard-foundation-model--agent-benchmark-harnesses)

- [SaaS / Hosted Platforms](#saas--hosted-platforms)

- [Contributing](#contributing)

- [License](#license)



---



## Open-Source Software



### Model & Agent Evaluation Frameworks (LLM-as-a-Judge & Trajectory Evals)



* [DeepEval](https://confident-ai.com) - Open-source LLM and agent evaluation framework providing Pytest-style unit testing with research-backed metrics for tool correctness, task completion, faithfulness, and hallucination. ([Source Code](https://github.com))

* [Promptfoo](https://promptfoo.dev) - Open-source CLI and library for evaluating, regression-testing, and red-teaming LLM prompts, multi-turn agents, and tool-calling accuracy side-by-side. ([Source Code](https://github.com))

* [Inspect AI (UK AISI)](https://aisi.org.uk) - Open-source framework created by the UK AI Safety Institute for evaluating large language models and multi-step tool-using agents across custom sandboxes and scorers. ([Source Code](https://github.com))

* [OpenAI Evals](https://github.com) - Open-source framework for evaluating LLMs and LLM systems with an open registry of benchmarks and custom model-graded evaluation templates.

* [Giskard](https://giskard.ai) - Open-source testing and quality assurance framework for AI models, agents, and RAG pipelines, automatically scanning for hallucinations, prompt injections, and robustness flaws. ([Source Code](https://github.com))

* [Agenta](https://agenta.ai) - Open-source LLMOps platform featuring prompt playgrounds, human-in-the-loop annotation, LLM-as-a-Judge evaluators, and side-by-side experiment comparison. ([Source Code](https://github.com))

* [OpenEvals (LangChain)](https://github.com) - Open-source collection of pre-built evaluators for scoring agent trajectories, tool calls, conciseness, and correctness.

* [Evidently AI](https://evidentlyai.com) - Open-source ML and LLM evaluation framework for testing model quality, text descriptors, semantic similarity, and production drift. ([Source Code](https://github.com))



### Tracing, Telemetry & Observability Platforms with Evals



* [Arize Phoenix](https://arize.com) - Open-source AI observability and evaluation platform built on OpenTelemetry for tracing multi-step agent trajectories, spans, and running automated LLM evals. ([Source Code](https://github.com))

* [Comet Opik](https://comet.com) - Open-source LLM and agent evaluation and tracing platform enabling nested trace inspection, dataset management, and automated CI/CD evaluation pipelines. ([Source Code](https://github.com))

* [Langfuse](https://langfuse.com) - Open-source LLM engineering platform providing nested agent trace visualization, prompt versioning, user feedback collection, and model-based evaluation scoring. ([Source Code](https://github.com))

* [OpenLIT](https://openlit.io) - OpenTelemetry-native LLM and AI agent observability stack capturing traces, token costs, GPU metrics, and hallucination/guardrail evaluations. ([Source Code](https://github.com))

* [Traceloop OpenLLMetry](https://traceloop.com) - Set of open-source OpenTelemetry extensions giving instant end-to-end visibility into LangChain, CrewAI, AutoGen, and vector DB agent executions. ([Source Code](https://github.com))

* [Lunary](https://lunary.ai) - Open-source observability, prompt management, and evaluation toolkit for production AI agents and chatbots. ([Source Code](https://github.com))

* [Helicone](https://helicone.ai) - Open-source LLM observability gateway logging requests, latency, costs, and custom evaluation scores with minimal proxy integration. ([Source Code](https://github.com))



### RAG, Groundedness & Context Retrieval Evaluation Libraries



* [Ragas](https://ragas.io) - Leading open-source evaluation framework for Retrieval-Augmented Generation (RAG) and agentic retrieval pipelines measuring faithfulness, answer relevancy, and context recall. ([Source Code](https://github.com))

* [TruLens](https://trulens.org) - Open-source software for systematically evaluating and tracking LLM and agent applications using Feedback Functions for groundedness, context relevance, and harmlessness. ([Source Code](https://github.com))

* [Continuous Eval](https://github.com) - Open-source data-centric evaluation pipeline for modular RAG and multi-step agent systems combining deterministic, semantic, and LLM-based metrics.

* [RAGChecker](https://github.com) - Open-source fine-grained diagnostic framework from Amazon Science for evaluating both retrieval and generation modules in RAG agents.



### AI Red-Teaming, Safety, Hallucination & Guardrail Testing



* [Garak (NVIDIA)](https://garak.ai) - Open-source LLM vulnerability scanner and red-teaming probe suite testing models and agents for prompt injection, data leakage, jailbreaks, and toxicity. ([Source Code](https://github.com))

* [PyRIT (Microsoft)](https://github.com) - Python Risk Identification Tool for generative AI, an open-source automation framework for red-teaming AI models and multi-turn agents.

* [NeMo Guardrails](https://github.com) - Open-source toolkit by NVIDIA for adding and testing programmable topical, safety, fact-checking, and jailbreak guardrails on LLM agents.

* [Guardrails AI](https://guardrailsai.com) - Open-source Python framework for validating structured outputs, detecting PII/hallucinations, and enforcing reliability contracts on agent responses. ([Source Code](https://github.com))

* [CyberSecEval (Meta Purple Llama)](https://github.com) - Open-source benchmark suite evaluating LLM and agent cybersecurity risks, insecure code generation, and prompt injection susceptibility.



### Standard Foundation Model & Agent Benchmark Harnesses



* [EleutherAI lm-evaluation-harness](https://github.com) - Unified open-source framework to test generative language models across hundreds of academic, reasoning, and knowledge evaluation tasks.

* [Lighteval (Hugging Face)](https://github.com) - Lightweight, all-in-one open-source evaluation suite for benchmarking LLMs locally or on clusters with custom metric definitions.

* [SWE-bench](https://swebench.com) - Standard open-source benchmark evaluating autonomous coding agents on real-world GitHub issues and pull requests across popular Python repositories. ([Source Code](https://github.com))

* [OSWorld](https://github.io) - Open-source scalable real-computer environment for benchmarking multimodal GUI and computer-use agents across Ubuntu, Windows, and macOS tasks. ([Source Code](https://github.com))

* [Tau-bench (τ-bench)](https://github.com) - Benchmark emulating dynamic conversations between a user and a tool-augmented agent governed by domain-specific policy rules.

* [GAIA Benchmark](https://huggingface.co) - Benchmark for General AI Assistants evaluating real-world questions requiring multi-step reasoning, web browsing, and tool-use proficiency.

* [Berkeley Function Calling Leaderboard (BFCL)](https://berkeley.edu) - Open-source benchmark and evaluation dataset specifically measuring LLM tool-calling and parallel function execution accuracy. ([Source Code](https://github.com))



---



## SaaS / Hosted Platforms

### Sector Overview & Market Dynamics

The AI model evaluation and LLM observability sector is estimated at ~$3.2B–$3.8B in 2025 and projected to reach ~$5.05B in 2026 (~$2.36B for AI model evaluation platforms and ~$2.69B for LLM observability, growing at ~27%–36% YoY). The market is **moderately fragmented at the innovation/startup layer**—with numerous specialized point-solutions and open-source frameworks—while **rapidly concentrating at the enterprise layer** as cloud hyperscalers and legacy APM incumbents (e.g., Dynatrace's $915M acquisition of Arize AI) consolidate AI evaluation into unified observability suites.

| Platform | Description | Starting Paid Pricing | Free Tier Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| [Palantir AIP Evaluation & Simulation Tools](https://palantir.com) | Enterprise AI evaluation, simulation, and model governance suite inside Palantir AIP for validating LLM pipelines and agent workflows against operational data. | Enterprise contracts typically start at $100,000+/year (custom-scoped by data volume and compute capacity). | **Developer Tier (Free forever):** $0/mo, no credit card required; restricted compute, storage, and model execution capacity with hard usage caps for prototyping/evaluation only. | ~$400B–$415B market cap ($4.48B FY2025 revenue) |
| [LangSmith](https://langchain.com) | Unified DevOps platform for LangChain and custom agents featuring trace debugging, online/offline evaluation datasets, annotation queues, and prompt testing. | **Plus Plan:** $39/seat/month (includes 10,000 base traces/mo and 1 Small Serverless Agent Server; overages ~$2.50/1,000 base traces). | **Developer Plan (Free forever):** $0/mo, max 1 seat, 5,000 base traces/month, personal prototyping only with lower hourly ingestion limits. | $3B valuation (Nov 2026 Series C; ~$16M ARR) |
| [Arize AX (Arize AI)](https://arize.com) | Enterprise AI observability and LLM evaluation platform providing automated root-cause analysis, drift detection, and guardrail monitoring at scale. | **AX Pro:** $50/month (unlimited seats, 50,000 trace spans/mo, 10 GB ingestion storage/mo, 30-day retention, 25 Signal issues/mo). | **AX Free (Free forever):** $0/mo, unlimited users/evals/experiments, 25,000 trace spans/month, 1 GB ingestion storage/mo, 15-day retention, 10 Signal issues/mo. | $915M acquisition by Dynatrace (Aug 2026; ~$10M–$15M est. ARR) |
| [Braintrust](https://braintrust.dev) | End-to-end AI evaluation, prompt playground, and observability platform enabling teams to score model outputs and agent traces, manage golden datasets, and gate CI/CD deployments. | **Pro Plan:** $249/month (unlimited users/projects, 5 GB processed data/mo, 50,000 scores/mo, 100 credits/mo, 30-day retention). | **Starter Plan (Free forever):** $0/mo, unlimited users/projects, 1 GB processed data/mo (~1M spans), 10,000 scores/mo, 10 credits/mo, 14-day retention, 1 human-review scorer/project. | $800M valuation (Feb 2026 Series B) |
