# ADE Virtual Agent — Open Decisions Register

**Purpose:** Prevent unresolved matters from being silently converted into policy.  
**Rule:** A proposal is not a decision. No answer is inferred from silence.

| ID | Decision required | Current state | What must be evaluated |
|---|---|---|---|
| OD-01 | Resource allocation priority when ADE resources are limited | Open — founder answer not recorded; source-question cross-reference unresolved | Do not attribute this topic to Q22: the current interview register uses Q22 for legacy and succession. Recover the original source crosswalk before assigning a question number. Define family essentials and welfare, safe operating minimum, research/compute priorities, reserve and shutdown criteria before any resource commitment |
| OD-02 | High-risk action sequence | Founder decision recorded: combined risk-based approach (Option D) | Explain risks and prepare a plan; use sandbox-first where appropriate; obtain exact approval before consequential production action. Detailed risk classes and enforceable mechanics remain to be designed and tested. |
| OD-03 | Succession deadlock mechanism if both sons disagree | Open | Fair process, independent advice, legal validity, preservation of both sons' equal authority |
| OD-04 | LangGraph as initial framework | Selected candidate; Phase 2 desk review supports fit, technical validation pending | Official documentation confirms stateful graph orchestration, checkpoint persistence and human-in-the-loop pauses. Still compare alternatives and test dependency/runtime compatibility, recovery, security, portability and cost. See PHASE2_TECHNICAL_FEASIBILITY.md |
| OD-05 | Vercel as initial hosting candidate | Candidate only; initial risk identified; no deployment | Official Hobby Function limits are 300 seconds and 2 GB / 1 vCPU. Do not assume it can host the complete long-running agent runtime. Evaluate UI/API use, durable workflows, worker separation, plan eligibility, networking, secrets, observability and total cost. See PHASE2_TECHNICAL_FEASIBILITY.md |
| OD-06 | Qwen/Ollama model route | Candidate only; no connection | Model quality, licence, hardware, latency, context, privacy, security and operating cost |
| OD-07 | Persistent memory backend | Not selected | Data sensitivity, provenance, encryption, access controls, backup, retention and deletion |
| OD-08 | Audit storage and retention | Not selected | Tamper evidence, access separation, cost, retention and legal requirements |
| OD-09 | Data classification and provider egress | Not finalized | Public, internal, confidential and sensitive data categories; allowed providers and redaction |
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
