# ADE Virtual Agent — Open Decisions Register

**Purpose:** Prevent unresolved matters from being silently converted into policy.  
**Rule:** A proposal is not a decision. No answer is inferred from silence.

| ID | Decision required | Current state | What must be evaluated |
|---|---|---|---|
| OD-01 | Resource allocation priority when ADE resources are limited | Open — founder answer not recorded; source-question cross-reference unresolved | Do not attribute this topic to Q22: the current interview register uses Q22 for legacy and succession. Recover the original source crosswalk before assigning a question number. Define family essentials and welfare, safe operating minimum, research/compute priorities, reserve and shutdown criteria before any resource commitment |
| OD-02 | High-risk action sequence | Founder decision recorded: combined risk-based approach (Option D) | Explain risks and prepare a plan; use sandbox-first where appropriate; obtain exact approval before consequential production action. Detailed risk classes and enforceable mechanics remain to be designed and tested. |
| OD-03 | Succession deadlock mechanism if both sons disagree | Open | Fair process, independent advice, legal validity, preservation of both sons' equal authority |
| OD-04 | LangGraph as initial framework | Preferred candidate; final selection pending isolated proof of concept | Compared with Temporal Python SDK and Pydantic AI/Pydantic Graph. LangGraph best matches explicit graph state and human approval pauses for the initial baseline. Dependency resolution, checkpoint/resume, recovery, security and portability tests remain outstanding. See PHASE2_TECHNICAL_FEASIBILITY.md |
| OD-05 | Vercel as initial hosting candidate | Presentation/API candidate only; worker host unselected; no deployment | Current Hobby Functions are limited to 300 seconds and 2 GB / 1 vCPU. Preferred topology is Vercel UI/API plus a separately operated Python worker, subject to cost, security, networking, plan eligibility and operational review. See PHASE2_TECHNICAL_FEASIBILITY.md |
| OD-06 | Qwen/Ollama model route | Candidate only; hardware inventory and benchmark pending | Qwen3 variants are available; do not choose model size from download size alone. Record target CPU/RAM/GPU/VRAM/storage/OS and run synthetic Malay/English, tool-use, safety, latency and memory benchmarks before selection. No model download or connection |
| OD-07 | Persistent memory backend | PostgreSQL preferred candidate for persistent workflow state; long-term memory backend open | Separate thread checkpoints, long-term memory and RAG corpus. SQLite only for local development. Final choice requires data classification, provenance, encryption, access, backup, retention and deletion design |
| OD-08 | Audit storage and retention | Append-only, access-separated audit ledger specified; backend and retention open | Record identity, request, policy result, approval, action/parameter hash, outcome, timestamp and correlation ID. Select backend, tamper-evidence controls, retention and restore process before real operation |
| OD-09 | Data classification and provider egress | Not finalized; blocks real-data and external-model use | Define public/internal/confidential/sensitive classes, provider allow-list, redaction, residency, retention and consent. Synthetic-only data for initial testing |
| OD-10 | Guard veto semantics | Principle recorded; implementation semantics open | Hard prohibition vs warning vs uncertainty vs technical inability; escalation and review |
| OD-11 | Performance targets | Not set | Task-specific accuracy, latency, availability, recovery, cost and benchmark sample sizes |
| OD-12 | Initial specialist-agent roster | Not selected | Workload demand, measured value, permission scope and resource cost |
| OD-13 | Hosting/deployment approval | Not granted | Exact target, environment, configuration, cost, security and rollback |
| OD-14 | Future integration with existing ADE | Not authorized | Must remain a separate later assessment and approval |

## Decision hygiene

For each closed decision, record:
- decision owner and date;
- exact decision;
- rationale and evidence;
- alternatives considered;
- risks and mitigations;
- affected requirements;
- review trigger;
- approval reference where consequential.

Never invent an answer for OD-01, OD-02 or OD-03. These are explicitly unresolved in the source requirements.


## Phase 2 technical review update — 2026-12-23

The Phase 2 research/design package is recorded in `docs/PHASE2_TECHNICAL_FEASIBILITY.md`. LangGraph is the preferred orchestration candidate after comparison with Temporal Python SDK and Pydantic AI/Pydantic Graph; this is not a final production selection. Vercel is limited to a possible presentation/API role, with a separate worker topology preferred. Qwen/Ollama and PostgreSQL remain candidates pending hardware, benchmark, security and data-lifecycle evidence. Phase 2 research/design deliverables are complete, but the technical validation gate remains OPEN pending isolated proof of concept, dependency resolution, hardware inventory, synthetic benchmark and unresolved hosting/data decisions. No install, VPS access, model download, external connection or deployment was performed.
