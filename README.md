# ADE Virtual Agent

A new, standalone ADE agent project. This repository is intentionally isolated from the existing ADE Ecosystem and the existing `ade-agent` repository.

## Project status

**Phase:** Phase 1 documentation/design gate closed (PASS); Phase 2 research/design package complete; technical validation gate OPEN  
**Primary orchestration framework:** LangGraph (preferred candidate; isolated proof of concept pending)  
**Hosting direction:** Vercel UI/API candidate plus separate worker (provider unselected; deployment not authorized)  
**Model route to evaluate:** Qwen through Ollama; hardware inventory and synthetic benchmark pending. No existing ADE VPS connection is authorised.  
**Cost principle:** RM0/free-first  
**Trading mode:** Research, analysis, simulation and backtesting only; no live execution.

No production agent, model connection, VPS connection, database, deployment, or external integration is implemented. Phase 1 closure confirms the documentation/design baseline only; it does not certify working capabilities.

## Non-negotiable project boundaries

1. Develop and validate this project independently.
2. Do not connect to, modify, import runtime state from, or depend on the existing ADE Ecosystem or `ade-agent` during development and testing.
3. Any future integration requires separate, explicit approval of its exact scope and actions.
4. Do not execute financial, trading, account, infrastructure, paid-resource, or other high-impact actions without specific approval.
5. Audit first; preserve evidence; explain risks, costs, rollback and verification before approved changes.
6. Do not claim a capability is implemented until code, tests and evidence demonstrate it.

## Initial repository layout

```text
agent/                 Agent roles and orchestration nodes
core/                  Identity, mission and principles
governance/             Approval, permissions and audit controls
memory/                 Memory, retrieval and knowledge systems
models/                 Model routing and provider adapters
tools/                  Tool registry and isolated adapters
evolution/              Sandboxed improvement and benchmarking
tests/                  Functional, safety, governance and performance tests
docs/                   Architecture, decisions and project documentation
```

Directories will be added with implementation work. This initial commit establishes project documentation and configuration only.

## Development principles

- Founder authority and transparent instruction handling.
- Explicit approval gates for consequential actions.
- Independent guard/veto review for safety, legality, security and technical feasibility; the guard must explain constraints and propose permissible alternatives rather than silently evade instructions.
- Islamic ethical foundations: Amanah, Adil, Syura, Tabayyun, Hikmah, Maslahah, Maqasid Syariah, Muhasabah and Tawakal. Distinguish primary religious sources, authenticity, scholarly interpretation, madhhab differences and AI-generated analysis.
- Preserve ADE's existing mission and aspirations, including advanced knowledge, lawful sustainable income generation, family legacy, governance, succession and self-improvement.
- FinTech, Trading Intelligence and Business Intelligence are additional priority capability areas, not replacements for the wider mission.
- No guaranteed-income claims. Protect family welfare and manage risk.
- Learn from evidence and experience; changes must be versioned, tested and reversible.

## Getting started

See [Project Charter](docs/PROJECT_CHARTER.md), [Governance and Approval Policy](governance/APPROVAL_POLICY.md), and [Architecture Status](docs/ARCHITECTURE_STATUS.md).

The project is not yet ready for deployment. Technical choices, threat modelling, architecture, model compatibility, tests and operational controls must be validated before implementation or hosting.


## Phase 2 status

The research/design package and architecture comparison are documented in `docs/PHASE2_TECHNICAL_FEASIBILITY.md`. Phase 2 is **not closed**: dependency resolution, isolated LangGraph proof of concept, target-hardware inventory, model benchmark and final hosting/data-lifecycle decisions remain unverified. No installation, model download, VPS access, external connection or deployment has been performed.
