# Architecture Decision Log

## ADR-001 — Standalone project boundary

**Decision:** ADE Virtual Agent is a new, standalone project.

**Reason:** It must be built and validated independently before any possible future integration with the existing ADE Ecosystem.

**Consequence:** No dependency, credential, runtime service, memory store, database or agent connection to existing ADE systems during this phase. Future integration requires a separate explicit approval.

## ADR-002 — Primary orchestration candidate

**Decision:** LangGraph is the selected primary framework candidate.

**Status:** Selected for evaluation; implementation and compatibility are not yet validated.

## ADR-003 — Hosting candidate

**Decision:** Vercel is the initial hosting candidate.

**Status:** Not configured. No project creation or deployment is authorized by this decision.

## ADR-004 — Initial model route

**Decision:** Evaluate Qwen via Ollama on an existing ADE VPS.

**Status:** Candidate only. No connection to the existing ADE VPS or runtime is authorized during standalone development. A separate isolated test environment and explicit approval are required before any infrastructure access.

## ADR-005 — Cost strategy

**Decision:** RM0/free-first.

**Consequence:** Prefer existing permitted resources and free/open-source options; disclose unavoidable costs and obtain approval before incurring them.
