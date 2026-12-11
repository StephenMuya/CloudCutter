# CloudCutter

> **Status:** Early Development / Initial Architecture Setup  
> Autonomous, headless FinOps rightsizing engine that load-tests containerized workloads in isolated sandboxes, eliminates CPU/memory over-provisioning in IaC manifests, verifies stability, and opens human-reviewed Pull Requests.

---

## Why CloudCutter?

Engineering teams routinely over-provision Kubernetes pods and Docker containers by **2x to 5x** to avoid Out-of-Memory (`OOMKill`) crashes and CPU throttling during traffic spikes. Existing FinOps tools fall short in two ways:

1. **Static dashboards** report waste but leave engineers to manually profile, edit manifests, and test every microservice.
2. **Live production mutators** resize clusters on the fly, creating Git drift and raising reliability concerns for SRE and security teams.

**CloudCutter bridges the gap.** It operates strictly at the Infrastructure-as-Code (IaC) layer—spinning up an isolated replica of your service, running real load tests, calculating safe resource bounds, verifying the new manifest under stress, and opening a GitHub Pull Request backed by telemetry proof.

---

## How It Works

```text
[Trigger: CLI / Webhook]
        │
        ▼
[1. IaC Scan] ──────────► Locates allowlisted manifests (deployment.yaml, docker-compose.yml)
        │
        ▼
[2. Baseline Load Test] ► Boots service in isolated sandbox + runs k6 stress test
        │
        ▼
[3. Sizing Engine] ─────► Computes P95/P99 CPU, Max Working-Set RAM, burstiness & ROI
        │
        ▼
[4. LLM Patching] ──────► NVIDIA Nemotron applies surgical YAML diff via Nebius Token Factory
        │
        ▼
[5. Verification Loop] ─► Re-deploys & stress-tests candidate (up to 3 self-healing retries)
        │
        ▼
[6. GitHub PR] ─────────► Opens PR with diff, telemetry comparison, and cost savings
```

---

## Core Safety Invariants

CloudCutter is designed around strict engineering guardrails rather than blind LLM trust:

Deterministic Sizing, Semantic LLM: A deterministic Python policy engine computes exact CPU and memory targets from cgroup/Prometheus metrics. The LLM handles manifest AST patching, crash-log diagnosis, and PR summaries.

Strict File Allowlist: Write access is hardcoded exclusively to approved infrastructure manifests. Application source code is never modified.

Closed-Loop Sandbox Verification: Every candidate manifest must survive a full re-deployment and identical k6 load test with zero OOMKills, zero crashes, and SLA-compliant latency before a PR is opened.

Bounded Retries (Circuit Breaker): Failed verification runs trigger log diagnosis and up to 3 bounded retries before safely tearing down the sandbox and aborting.

ROI Gate: Skips services whose projected monthly savings fall below a configurable minimum threshold.

Headless & Git-Native: No separate dashboard to maintain. Developers interact via CLI, REST API/webhooks, and standard GitHub Pull Requests.

---

## Planned Tech Stack

Core & API: Python 3.12+, FastAPI, Pydantic v2

State & Queue: PostgreSQL (SQLAlchemy 2.0, Alembic), Redis

Sandbox Runtime: Docker SDK (docker-py) for local/CI isolation; Kubernetes + Prometheus/cAdvisor for cluster-scale runs

Load Generation: Grafana k6

IaC Parsing: ruamel.yaml (comment-preserving round-trip YAML editing)

AI Reasoning: Nebius Token Factory API (NVIDIA Nemotron)

Git Automation: GitPython, PyGithub

---

## Project Roadmap

[x] System architecture, sizing policy, and safety contract specification

[ ] Phase 1: Repository scaffolding, Docker sandbox runner, k6 telemetry collector, and deterministic sizing engine

[ ] Phase 2: Nebius Token Factory / Nemotron integration, YAML diff guardrails, and self-healing OOM recovery loop

[ ] Phase 3: GitHub PR publisher, FastAPI webhook control plane, and CLI (cloudcutter run)

[ ] Phase 4: Kubernetes ephemeral namespace runner, Prometheus PromQL collector, and benchmark suite

---

## License

This project is open-source under the license included in the repository.

---
