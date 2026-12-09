# AMADE — Adaptive Multi-Agent Development Research

**Status:** Independent research proposal / pre-implementation. No experimental results are claimed.

AMADE is a proposed experimental framework for studying the orchestration of heterogeneous AI agents in software engineering. Its central question is whether adaptive delegation, persistent task memory, verification and feedback-driven workflow improvement can improve reliability and resource efficiency relative to simpler agent workflows.

## Research objectives

- Compare single-agent, fixed multi-agent and adaptive multi-agent workflows under comparable budgets.
- Investigate task routing, agent coordination, persistent memory and automated error recovery.
- Measure correctness, reproducibility, resource consumption and human intervention.
- Explore whether logged outcomes can inform subsequent routing and verification policies without uncontrolled self-modification.

## Planned architecture

```mermaid
flowchart TD
    U[Human supervisor] --> O[Orchestrator]
    O --> P[Planner and resource policy]
    P --> A[Agent adapters]
    A --> W[Isolated workspaces]
    W --> V[Verification and tests]
    V --> L[Structured execution logs]
    L --> M[Task memory and evaluation]
    M --> O
    V --> H[Human approval for consequential changes]
```

The proposed adapters may support local models and authorized external agent services. All integrations must respect provider terms, quotas and access controls. Credentials and private project data must not be included in public artifacts.

## Research plan

See [research protocol](docs/RESEARCH_PROTOCOL.md), [architecture](docs/ARCHITECTURE.md) and [roadmap](docs/ROADMAP.md).

Expected outputs are a functional research prototype, reproducible benchmark scripts, sanitized experimental records and a technical report. These are proposed deliverables, not existing achievements. RC Studio may serve as a practical evaluation environment where permitted; reproducible public benchmark tasks will be maintained separately.

## Maintainer and affiliation

Independent project maintained by [Hallizen](https://github.com/Hallizen). No academic or institutional affiliation is claimed. The project is not affiliated with or endorsed by Google or any other model provider.

## Responsible use

Experiments must use authorized accounts and repositories, approved spending limits, isolated execution environments and documented human approval policies. Published material must not expose secrets, private source code or personal data. Research results, including negative outcomes, should be reported transparently.

## Current status

This repository documents the proposed research direction. Implementation, benchmark execution and publication are future work. No software license is selected at this stage; a license should be chosen before distributing reusable implementation code.
