# Ajin Baby

**AI Platform & Cloud Infrastructure Architect** · 15+ years in cloud architecture · 2x founder before architect

I design and ship AI-enabled cloud platforms — **agentic infrastructure, Model Context Protocol
(MCP) servers, context/graph infrastructure, and internal developer platforms** — for
safety-critical and regulated industries. My research asks what it takes for AI agents to
operate production infrastructure *reliably*: what the tool-call plane actually delivers, when
autonomous remediation loops go unstable, and how much authority an agent should hold.

Every repository here is runnable, tested and tied to a paper, a book chapter or a long-form post.

→ [cloudandsre.com](https://cloudandsre.com) · [LinkedIn](https://www.linkedin.com/in/ajinbaby) · [YouTube](https://www.youtube.com/@cloudandsre)
→ [ORCID 0009-0007-6190-9516](https://orcid.org/0009-0007-6190-9516) · [Google Scholar](https://scholar.google.com/citations?user=fvftnCwAAAAJ) · [Semantic Scholar](https://www.semanticscholar.org/author/Baby-Ajin/100714919) · [ResearchGate](https://www.researchgate.net/profile/Ajin-Baby-6)

---

## Start here

**[`devops-to-ai-engineer`](https://github.com/ajinb/devops-to-ai-engineer)** — a free, vendor-neutral roadmap for
DevOps, SRE and platform engineers moving into AI engineering: 14 phases, 119 lessons and 5 projects, from how models
behave to evals, agents, MCP, model serving and governance. Every lesson points to a primary source and ends in a
hands-on task with a measurable result.

## Research artifacts

Code and data behind my papers. Each reproduces its paper's results from a clean checkout. Full text of the self-published preprints, with citation metadata: **[ajinb.github.io/research](https://ajinb.github.io/research/)**.

| Repository | Companion to | What it shows |
|---|---|---|
| [`mcp-task-reliability`](https://github.com/ajinb/mcp-task-reliability) | [*Stateless Protocol, Stateful Problem: Durability, Retry, and Retention Policy for MCP Tasks*](https://ajinb.github.io/research/stateless-protocol-stateful-problem/) | A measured study of the policy the MCP Tasks extension leaves open — durability, poll cost, failure classification — and a client/server coupling that silently cancels live work. Ships the reliability layer: durable store, retry classes, orphan reaping, adaptive polling. [DOI 10.20944/preprints202612.0061.v1](https://doi.org/10.20944/preprints202612.0061.v1) |
| [`remediation-stability-sim`](https://github.com/ajinb/remediation-stability-sim) | [*Stable by Design: A Control-Theoretic Account of AI-Driven Self-Healing Remediation Loops*](https://ajinb.github.io/research/stable-by-design-remediation-loops/) | Dead-time alone flips a correct-by-construction remediation loop into oscillation; the settle/diverge frontier follows a delay–gain product law. [DOI 10.5281/zenodo.22786822](https://doi.org/10.5281/zenodo.22786822) |
| [`autonomy-budget`](https://github.com/ajinb/autonomy-budget) | [*Error Budgets for Autonomy: SLO-Driven Authority Management for Autonomous AI Operators*](https://ajinb.github.io/research/error-budgets-for-autonomy/) | Error-budget semantics for agent authority: a blast-radius-weighted budget and a fast-down/slow-up authority ladder |
| [`agent-incident-corpus`](https://github.com/ajinb/agent-incident-corpus) | [*From Incident to Failing Build: Incident-Derived Regression Testing for AI-Agent Guardrails*](https://ajinb.github.io/research/incident-derived-regression-testing/) | Public AI-agent production failures as a versioned corpus — each incident with a runnable offline reproduction and a CI gate that fails when your guardrails stop containing it |
| [`mcp-schema-drift`](https://github.com/ajinb/mcp-schema-drift) | *Pinning the Version Is Not Pinning the Tools: Deployment-Induced Schema Loss in MCP Servers* (manuscript) | Of 116 working release-pairs of the official MCP servers, 18 advertise different tool schemas depending on dependency resolution — 17 with every schema emptied. Ships `mcp-surface`, a CLI and GitHub Action that catches it |

## MCP and agent infrastructure

| Repository | What it is |
|---|---|
| [`catalog-context-graph`](https://github.com/ajinb/catalog-context-graph) | Backstage software catalog → operational context graph for agents over MCP: blast radius, ownership, change risk, catalog drift. Neo4j optional. Measured against flat retrieval |
| [`mcp-chaos`](https://github.com/ajinb/mcp-chaos) | Chaos engineering for the MCP tool-call plane: fault injection and reliability SLIs for agent tool use |
| [`agent-spend-guard`](https://github.com/ajinb/agent-spend-guard) | Runtime spend circuit breaker for agent trajectories, with OpenTelemetry GenAI cost attribution |
| [`durable-agent-loop`](https://github.com/ajinb/durable-agent-loop) | A durable agent loop in one SQLite-backed file, SIGKILLed at every step boundary to show what checkpoints, journals and idempotency keys each buy |
| [`inference-slo`](https://github.com/ajinb/inference-slo) | SLO-aware admission control for LLM inference serving — what to shed, when, against which SLO |
| [`sre-harness`](https://github.com/ajinb/sre-harness) | Minimal reference harness for SRE agents: tools, verification, memory, guardrails, observability |
| [`context-assembler`](https://github.com/ajinb/context-assembler) | Context engineering reference: typed segments, enforced token budget, reranking, compaction |
| [`cloudandsre-skills`](https://github.com/ajinb/cloudandsre-skills) | Agent Skills for SRE work with output contracts, guardrails-as-code, golden evals and an MCP server |
| [`agentsmd-lint`](https://github.com/ajinb/agentsmd-lint) | Lints an AGENTS.md or CLAUDE.md against the repository it describes: dead paths, unknown scripts, unverifiable instructions. Stdlib only |

## AI for operations

| Repository | What it is |
|---|---|
| [`alert-explainer`](https://github.com/ajinb/alert-explainer) | Alertmanager → AI triage brief service: dedup, enrichment cache, PagerDuty/Opsgenie/Teams/Slack, Prometheus metrics, Helm chart |
| [`incident-scribe`](https://github.com/ajinb/incident-scribe) | Slack thread → blameless incident report with deterministic timelines, local secret redaction and a published JSON Schema |
| [`sre-ai-toolkit`](https://github.com/ajinb/sre-ai-toolkit) | CLI tools: alert explainer, log anomalies, Terraform plan review with a CI risk gate, Kubernetes event triage |
| [`runbook-rag-starter`](https://github.com/ajinb/runbook-rag-starter) | The smallest useful RAG, in 40 lines — a Markdown folder, sqlite-vec, and a CLI |
| [`cloudandsre-python`](https://github.com/ajinb/cloudandsre-python) | Shared utilities: async circuit breaker, retry, throttle, a token-cost meter and OpenTelemetry GenAI attributes |
| [`agent-adam`](https://github.com/ajinb/agent-adam) | Agentic personal assistant: least-privilege Google OAuth, keychain token storage, queued destructive actions |

## AI engineering, measured

From-scratch implementations and benchmarks. Each one measures a claim instead of repeating it.

| Repository | What it measures |
|---|---|
| [`tokens-from-scratch`](https://github.com/ajinb/tokens-from-scratch) | A byte-pair-encoding tokenizer from scratch, and what prose, code, JSON, identifiers and non-English text actually cost in tokens |
| [`llm-sampling-lab`](https://github.com/ajinb/llm-sampling-lab) | Temperature, top-k, top-p and min-p implemented from scratch on a real small model, plus a repeatability test of greedy decoding |
| [`constrained-decoding-from-scratch`](https://github.com/ajinb/constrained-decoding-from-scratch) | JSON-Schema-constrained decoding: schema → automaton → masked tokenizer vocabulary, and what guaranteed-valid output does and does not buy |
| [`chunking-bench`](https://github.com/ajinb/chunking-bench) | Chunking strategies on SQuAD with answer-span ground truth, compared at fixed k and at a fixed token budget |
| [`hybrid-retrieval-bench`](https://github.com/ajinb/hybrid-retrieval-bench) | BM25, dense, reciprocal rank fusion and cross-encoder reranking on three BeIR datasets, with paired confidence intervals |
| [`semantic-cache-eval`](https://github.com/ajinb/semantic-cache-eval) | How often a semantic cache answers the wrong question: threshold sweeps on Quora and PAWS, base-rate-adjusted precision, cheap guards |
| [`eval-compare`](https://github.com/ajinb/eval-compare) | Two LLM eval runs compared case by case: exact McNemar test, paired confidence interval, sample-size planning and a CI gate |
| [`multi-agent-breakeven`](https://github.com/ajinb/multi-agent-breakeven) | Closed-form break-even models for voting, verifier-and-retry, pipelines and fan-out under correlated failures, checked against Monte Carlo |

The code repositories share one engineering baseline: CI with tests, CodeQL, OpenSSF Scorecard,
SHA-pinned actions, Dependabot and a citation file. Most tagged releases also carry
build-provenance attestations.

**In progress:** `mcp-gateway` — identity and scope-token exchange, Cedar authorization, schema
firewall, quarantine queue for destructive calls, provenance ledger
([design](https://cloudandsre.com/blog/the-mcp-gateway-pattern)).

## Book

**[*Self-Healing Infrastructure: Building Autonomous Cloud Systems with AI*](https://leanpub.com/self-healing-infra-with-ai)** —
free on Leanpub · [DOI 10.5281/zenodo.22245770](https://doi.org/10.5281/zenodo.22245770) · companion labs in
[`self-healing-infra-labs`](https://github.com/ajinb/self-healing-infra-labs)

---

## Production stack

**AI platform:** Azure OpenAI / Azure AI Foundry · Anthropic Claude · MCP servers · GraphRAG
**Cloud & infra:** AWS (ECS/Fargate) · Azure · Kubernetes · Terraform · Databricks
**Graph & context:** Neo4j · Cypher · knowledge-graph-backed retrieval
**Platform engineering:** Backstage · SwaggerHub · OpenTelemetry · Prometheus
**Languages:** Python (primary) · Go · Bash · SQL / Cypher

## Writing

Every post ships with working code: **[cloudandsre.com](https://cloudandsre.com)**.

## Background

- 15+ years architecting and operating cloud systems at scale
- Currently Staff Software Engineer at a global aviation-SaaS platform (a Fortune-500 aviation technology company); previously Computing Architect there for 8 years
- 2x founder before architect — Veeble SoftTech (scaled 3→20, $500→$500K ARR, 110+ countries) and ExTravelMoney Technosol (CEO)
- MS Management Information Systems, University of Arizona · MS Artificial Intelligence, Indiana Wesleyan University (in progress)
- Azure AI Engineer Associate · AWS Solutions Architect Associate · Azure Administrator Associate · Neo4j Certified Professional · CNSS 4011/4012/4013
- IEEE member for 15+ years · Senior Member application in progress
