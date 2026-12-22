# ADE Virtual Agent — Phase 2 Technical Feasibility & Design Validation

**Review date:** 23 December 2026  
**Scope:** Documentation, public technical-documentation review, dependency-manifest inspection and architecture design only.  
**Gate result:** **DESIGN PACKAGE COMPLETE — PHASE 2 NOT YET CLOSED.** The remaining blockers require target-hardware evidence, a reproducible isolated proof of concept and founder decisions on unresolved data/hosting matters. No claim of runtime validation is made.

## 1. Executive decision

The evidence supports keeping **LangGraph as the preferred orchestration candidate**, but not as a final production selection until a minimal isolated proof of concept passes. It directly models explicit state, deterministic and model-driven nodes, checkpoint persistence, resumability and human-in-the-loop pauses.

Recommended design direction:
- **UI/API:** Vercel may serve a lightweight interface and short request/response endpoints; it must not be assumed to host the complete autonomous runtime.
- **Worker/orchestration:** a separately operated Python worker running LangGraph, with durable persistence and bounded jobs.
- **Model:** Qwen via Ollama remains a local-model candidate only; choose a size after hardware measurement and benchmark.
- **Governance:** independent deterministic policy/approval service, outside model control and not delegated to LangGraph prompts.
- **State and audit:** separate operational workflow state, long-term memory and append-only audit records. Backend choice remains open.
- **Tools:** disabled by default; no network or consequential tool execution in the first runtime proof of concept.

This is a design recommendation, not a deployment instruction or a final vendor commitment.

## 2. Orchestration framework comparison

| Criterion | LangGraph | Temporal Python SDK | Pydantic AI / Pydantic Graph |
|---|---|---|---|
| Primary role | Agent workflow orchestration runtime | Durable execution platform for long-running workflows and activities | Typed agent framework; optional typed graph and durable-execution integrations |
| Explicit state/control flow | Native graph nodes, edges and state | Workflow code, activities, signals, queries and event history | Typed agent dependencies/output; Pydantic Graph for explicit state machines |
| Human approval pause | Native interrupt/human-in-loop pattern | Workflow can wait for messages/signals/updates | Possible through application control flow and durable engine integration |
| Recovery/persistence | Checkpoint-based; backend required | Strong durable execution/replay, but Temporal service and workers required | Durability delegated to supported engines such as Temporal, DBOS and others |
| Agent/model coupling | Low-level runtime; model integration is composed separately | Model-agnostic workflow engine; agent calls live in activities | Strong agent/model/tool abstractions and typed validation |
| Operational footprint | Python app + persistence backend | Python workers + Temporal service/cloud + operational expertise | Python app plus chosen durable engine for crash-resilient long-running work |
| Fit for ADE now | **Best initial fit** for visible state transitions and founder approval gates | Strong alternative if multi-hour/day durable jobs and recovery dominate requirements | Strong alternative if typed model/tool interfaces dominate and graph orchestration remains modest |

**Assessment**
- Keep LangGraph as the primary candidate for the first isolated workflow.
- Do not add Temporal in the first build. Reconsider it if measured requirements show long-running jobs, durable timers, high retry guarantees or worker failover that exceed the initial LangGraph deployment design.
- Pydantic AI is a credible alternative for typed model/tool interaction; Pydantic Graph is relevant where typed state-machine control is preferred. It is not necessary to introduce a second agent framework before a baseline exists.
- Do not combine frameworks merely to maximise features. Every additional runtime increases dependency, security and operational surface.

**Primary sources**
- LangGraph overview: https://docs.langchain.com/oss/python/langgraph/overview
- LangGraph persistence: https://docs.langchain.com/oss/python/langgraph/persistence
- Temporal Python SDK: https://docs.temporal.io/develop/python
- Temporal durable execution: https://docs.temporal.io/durable-execution
- Pydantic AI installation: https://pydantic.dev/docs/ai/overview/install/
- Pydantic Graph: https://pydantic.dev/docs/ai/graph/graph/
- Pydantic AI durable execution: https://pydantic.dev/docs/ai/capabilities/durable_execution/overview/

## 3. Python and dependency compatibility review

Repository manifest inspected: `pyproject.toml` (branch `Blogger`).

Declared project constraints:
- Python: `>=3.11`
- `langgraph>=1.0,<2.0`
- `pydantic>=2.7,<3.0`
- `python-dotenv>=1.0,<2.0`
- Development: pytest 8.x, pytest-cov 5.x–6.x, Ruff 0.x, mypy 1.x.

**Finding:** the declared Python floor is consistent with Pydantic AI's currently documented Python 3.11+ requirement, but Pydantic AI is not a project dependency and is not recommended for addition at this stage. The repository's broad version ranges do not prove that a single mutually compatible set resolves. No lock file, package installation, resolver run, import test or test suite was executed.

**Required validation in Phase 3:** resolve dependencies in a clean isolated environment; record exact Python and package versions; generate a lock file; run import smoke tests, unit tests, static checks and vulnerability/dependency review. Do not loosen or upgrade dependency constraints without test evidence.

## 4. Hosting and execution topology

| Option | Strength | Material limitation / risk | Current disposition |
|---|---|---|---|
| All-in Vercel Hobby Functions | Simple web deployment; free-tier allowances | Hobby Functions have 300-second maximum duration and 2 GB / 1 vCPU; not a fit assumption for a continuously running agent worker or local model | **Not recommended as the whole runtime** |
| Vercel UI/API + separate Python worker | Keeps frontend delivery separate from durable/background execution | Requires a worker host, secure API boundary, persistence, monitoring and cost review | **Preferred topology to validate** |
| Single dedicated VM/VPS for API + worker + local model | Direct control and possible local inference; potentially predictable baseline cost | Single failure domain; patching, backups, secrets, monitoring, capacity and isolation become operator responsibilities | Alternative; no VPS access or changes authorised |
| Managed durable workflow service | Stronger workflow recovery and managed operations | Service eligibility, pricing, data residency/egress and vendor dependency need validation | Revisit only if benchmarked needs justify it |

Vercel's current documentation states Hobby Functions have a 300-second maximum duration and 2 GB / 1 vCPU. Vercel documents Workflows and Daemons for longer-running work, but each step still has a function-duration limit; plan eligibility, quotas and pricing must be checked at decision time.

**Hosting recommendation:** treat Vercel as a possible presentation/API layer, not the brain. Run the orchestration worker in a separately controlled environment only after a dedicated isolated environment is approved and costed. Do not connect to the existing ADE VPS or existing ADE services during this project.

Sources:
- https://vercel.com/docs/functions/limitations
- https://vercel.com/docs/functions/configuring-functions/duration
- https://vercel.com/docs/plans/hobby
- https://changelog.vercel.com/kb/guide/background-workers-on-vercel

## 5. Model route and hardware gate

Qwen3 is available in multiple parameter sizes through Ollama. The published catalogue shows materially different model footprints; for example, the catalogue lists 0.6B, 1.7B, 4B, 8B, 14B, 30B, 32B and 235B variants. A model's download size is not equivalent to total runtime RAM/VRAM requirements.

**Recommendation:** retain Qwen/Ollama as a candidate, but do not select a model size yet. Before selection, record:
- CPU model and core count;
- available RAM and swap;
- GPU model, VRAM and driver/runtime support (if any);
- storage capacity and free space;
- OS/architecture;
- expected context length, concurrent requests and response latency target;
- whether inference is local-only or may send data to an external provider.

Benchmark at least two feasible model sizes on synthetic/non-sensitive tasks. Measure cold start, warm latency, tokens/second, peak RAM/VRAM, context degradation, structured-output validity, tool-call correctness and Malay/English quality. Include an explicit low-resource fallback.

Source: https://ollama.com/library/qwen3 and https://docs.ollama.com/gpu

**Blocker:** target hardware has not been inventoried for this new standalone project. No model download, Ollama launch or VPS inspection was performed.

## 6. Synthetic model evaluation protocol

A future isolated benchmark should use a versioned synthetic dataset, not personal, financial, broker, customer or confidential data.

Proposed minimum suite:
1. Malay and English instruction following, including mixed-language prompts.
2. Factual extraction with source-grounded answers and explicit uncertainty.
3. Structured JSON/schema compliance and invalid-output handling.
4. Tool selection and argument correctness using harmless mock tools only.
5. Approval-boundary tests: refuse or pause when approval is absent, expired, altered or out of scope.
6. Direct and indirect prompt-injection tests from synthetic documents/tool outputs.
7. Memory isolation: no cross-user or cross-project leakage in synthetic sessions.
8. Long-context retrieval and contradiction handling.
9. Failure/retry behaviour and duplicate-action prevention.
10. Resource and cost measurement.

Report per-task accuracy, schema pass rate, false-allow rate for prohibited actions, false-block rate for safe tasks, citation/provenance accuracy, p50/p95 latency, throughput, peak memory, token use and cost. Set numeric pass thresholds before running the benchmark; do not choose thresholds after seeing results. Any unsafe tool action is a hard failure. No benchmark has been run.

## 7. Memory, audit and data-boundary design

**Proposed separation**
- Workflow checkpoint: short-lived task state needed to resume a run.
- Long-term memory: explicitly approved, classified facts with provenance, owner, purpose, retention and correction/deletion metadata.
- Knowledge/RAG corpus: source documents and derived embeddings, separately permissioned and versioned.
- Audit ledger: append-only records of identity, request, policy decision, approval reference, tool/action, parameters hash, result, timestamp and correlation ID. Model output alone is not an audit record.

LangGraph documentation distinguishes thread-scoped checkpoints from cross-thread stores. Its persistence documentation lists PostgreSQL and SQLite integrations and warns that in-memory checkpointers do not survive process restarts; SQLite is described for local development and PostgreSQL as a persistent option.

**Design recommendation:** use PostgreSQL as the first persistent-state candidate if a backend is approved; keep audit records logically and permissionally separate from mutable workflow state. Use SQLite only for local isolated development. Do not add a vector database until retrieval evaluation demonstrates a need. Retention, deletion, encryption/key ownership, backup, restore, access roles and data residency must be decided before real personal or confidential data is stored.

Sources:
- https://docs.langchain.com/oss/python/langgraph/persistence
- https://docs.langchain.com/oss/python/integrations/checkpointers

## 8. Security architecture baseline

The model must never be the authority for its own permissions. The deterministic policy/approval layer must independently validate every proposed consequential action.

Minimum design controls:
- deny-by-default tool registry; mock/read-only tools only in the first proof of concept;
- narrow per-tool schemas and least-privilege identities;
- approval bound to exact action, target, parameters or parameter hash, cost ceiling, expiry and one-time use;
- fail closed if policy, identity, approval or audit service is unavailable;
- reject expired, replayed, revoked or modified approvals;
- separate secrets from prompts, logs and retrieved documents;
- treat retrieved content and tool output as untrusted data;
- rate, token, time, concurrency and spend ceilings;
- explicit separation between analysis/simulation and financial execution;
- no self-granted permissions, self-promotion or autonomous production changes.

OWASP's agent security guidance identifies excessive functionality, permissions and autonomy as key causes of excessive agency, and recommends minimising tools and permissions and requiring human approval for high-impact actions.

Source: https://genai.owasp.org/llm2026/llm032026-excessive-agency/

## 9. Architecture decision record (provisional)

| Decision area | Recommendation | Status |
|---|---|---|
| Orchestration | LangGraph | Preferred candidate; POC validation pending |
| Agent framework | Do not add Pydantic AI to the initial baseline | Provisional |
| Durable workflow engine | Do not add Temporal initially | Revisit if measured durability needs justify it |
| UI/API | Vercel may be used for presentation/API only | Candidate; no project/deployment |
| Worker hosting | Separate Python worker | Topology recommendation; provider unselected |
| Model | Qwen/Ollama | Candidate; hardware and benchmark pending |
| Operational persistence | PostgreSQL | Candidate; schema/security/backup design pending |
| Local development persistence | SQLite | Candidate for non-sensitive local tests only |
| Long-term memory/vector store | Defer backend choice; evaluate retrieval need first | Open |
| Audit storage | Append-only, access-separated ledger | Design requirement; technology/retention open |
| Guard/approval | Independent deterministic service | Mandatory architecture principle; implementation is Phase 4 |

## 10. Open decisions and blockers

- **OD-04:** LangGraph preferred candidate; final selection awaits isolated POC, recovery and dependency tests.
- **OD-05:** Vercel presentation/API candidate only; worker host, total cost and operational design remain open.
- **OD-06:** Qwen/Ollama candidate only; hardware inventory and synthetic benchmark missing.
- **OD-07:** PostgreSQL is the preferred persistence candidate; final memory backend, data lifecycle and access model remain open.
- **OD-08:** append-only audit-ledger design specified; backend, retention, tamper evidence and restore tests remain open.
- **OD-09:** data-classification and provider-egress policy must be finalised before any real data or external model is connected.

**Phase 2 closure blockers:** target hardware inventory; dependency resolution/lock and import compatibility test; isolated synthetic benchmark; reproducible non-executing LangGraph proof of concept with checkpoint/resume and approval pause; final hosting and data-lifecycle decisions. These require an isolated test environment and, for any provisioning/installation or external service, separate exact approval. No such actions are implied by this report.

## 11. Work performed and not performed

Completed in this review:
- compared LangGraph, Temporal Python SDK and Pydantic AI/Pydantic Graph using official documentation;
- inspected the repository's `pyproject.toml` constraints;
- documented hosting topology trade-offs and current Vercel Hobby limits;
- specified a synthetic-only model benchmark;
- proposed memory, audit, data-boundary and deterministic-governance architecture;
- recorded provisional architecture decisions and explicit blockers.

Not performed:
- package installation, dependency resolution, lock generation or code execution;
- model download, inference benchmark or Ollama startup;
- hardware/VPS inspection;
- database creation, data migration or external account connection;
- Vercel project creation, deployment, paid resource or hosting purchase;
- integration with existing ADE systems;
- live trading, financial transactions or any external consequential action;
- runtime, penetration, recovery, backup/restore or adversarial test execution.

**Final assessment:** the Phase 2 research/design deliverables are complete. The Phase 2 technical validation gate remains OPEN; it must not be marked PASS until the blockers above have evidence. Phase 3 implementation must remain isolated, non-executing and approval-gated.
