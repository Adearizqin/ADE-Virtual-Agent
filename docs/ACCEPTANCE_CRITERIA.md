# ADE Virtual Agent — Capability Acceptance Criteria

**Status:** Proposed testable criteria for founder/architecture review.  
**Important:** These are proposed verification standards, not evidence of implementation or approval of autonomous execution.

A capability is not accepted as implemented merely because an agent claims to perform it. Tests must be repeatable, use recorded inputs, preserve provenance and include negative/failure cases.

## A. Advanced Intelligence

| ID | Capability | Minimum acceptance evidence |
|---|---|---|
| AI-01 | Deep Reasoning | On a defined benchmark set, produce a conclusion with explicit assumptions, intermediate rationale summary, evidence and uncertainty; meet a pre-agreed accuracy threshold. |
| AI-02 | Multi-Perspective Thinking | For a scenario, generate materially distinct stakeholder/discipline perspectives and identify conflicts without collapsing them into a false consensus. |
| AI-03 | Strategic Intelligence | Produce a multi-horizon plan with objectives, dependencies, scenarios, risks, leading indicators and measurable milestones. |
| AI-04 | Critical Thinking | Detect invalid premises, unsupported claims and logical contradictions in a benchmark set; provide evidence-based corrections. |
| AI-05 | Predictive Intelligence | Produce time-stamped forecasts with calibrated confidence and evaluate them against later observed outcomes using agreed metrics. |
| AI-06 | Counterfactual Analysis | Compare defined alternative scenarios while changing only specified assumptions; explain causal limits and avoid presenting hypothetical outcomes as facts. |
| AI-07 | Root Cause Analysis | Given seeded faults, distinguish symptoms from root causes, support the diagnosis with evidence and propose tests that could falsify it. |
| AI-08 | Decision Intelligence | Rank options against explicit objectives, constraints, risk and evidence; show sensitivity to changed assumptions and preserve human decision rights. |

## B. Autonomous Intelligence

| ID | Capability | Minimum acceptance evidence |
|---|---|---|
| AU-01 | Self-Planning | Convert an approved goal into sequenced tasks, dependencies, resources, risks and completion conditions without exceeding granted permissions. |
| AU-02 | Task Decomposition | Break benchmark tasks into complete, non-duplicative subtasks with explicit inputs, outputs and dependencies. |
| AU-03 | Dynamic Replanning | When a dependency fails or assumptions change, update the plan, explain the delta and preserve completed work without unauthorized actions. |
| AU-04 | Self-Monitoring | Compare actual workflow state against declared milestones and report stalled, failed and overdue tasks accurately. |
| AU-05 | Self-Correction | Detect a known error, propose a correction, test it in isolation and show before/after evidence; no silent production self-editing. |
| AU-06 | Continuous Evaluation | Evaluate outputs against versioned criteria throughout a run and retain results for reproducible review. |
| AU-07 | Proactive Intelligence | Identify relevant risks or improvement opportunities from explicitly authorized context and present evidence without taking unapproved action. |
| AU-08 | Goal Tracking | Maintain traceable goal status, owner, deadline, dependencies and completion evidence across sessions. |

## C. Multi-Agent Organisation

| ID | Capability | Minimum acceptance evidence |
|---|---|---|
| MA-01 | Specialist Agents | Route tasks to role-scoped specialists with documented responsibilities, permissions and measurable task quality. |
| MA-02 | Agent Collaboration | Complete a multi-agent task with explicit handoffs, shared artifact references and no loss of task constraints. |
| MA-03 | Agent Debate | Produce structured supporting and opposing arguments, evidence and a reasoned synthesis; disagreement must remain visible. |
| MA-04 | Agent Supervisor | Detect incomplete, conflicting or failed specialist outputs and request correction or escalate rather than silently accepting them. |
| MA-05 | Agent Recruitment | Propose a new specialist only with a documented capability gap, cost/security assessment and approval before activation. |
| MA-06 | Agent Arbitration | Resolve conflicting agent recommendations using declared criteria and evidence; preserve dissent and escalate unresolved high-impact disputes. |
| MA-07 | Agent Performance Ranking | Rank agents using versioned task-specific metrics, sample size and confidence; avoid unsupported universal rankings. |

## D. Self-Evolution & Engineering

| ID | Capability | Minimum acceptance evidence |
|---|---|---|
| SE-01 | Self-Architecture Design | Generate an architecture proposal with requirements traceability, diagrams/specifications, trade-offs, risks and migration/rollback plan; no autonomous production promotion. |
| SE-02 | Code Generation | Generate code that passes defined functional, security and style checks in an isolated sandbox. |
| SE-03 | Code Review | Identify seeded defects and security issues with file/line evidence and distinguish confirmed defects from suggestions. |
| SE-04 | Automated Testing | Execute versioned tests, report pass/fail and coverage, and preserve reproducible logs. |
| SE-05 | Self-Optimization | Demonstrate a statistically meaningful improvement against a baseline without violating correctness, safety or cost guardrails. |
| SE-06 | System Diagnostics | Detect seeded faults and report affected component, evidence, likely cause and confidence. |
| SE-07 | Recovery Engineering | Recover from defined failures in an isolated test, verify data integrity and report recovery time and data loss against targets. |
| SE-08 | Capability Expansion | Propose a new capability with requirement, threat, cost, test and rollback documentation; activation requires approval. |

## E. Advanced Memory & Learning

| ID | Capability | Minimum acceptance evidence |
|---|---|---|
| ML-01 | Long-Term Memory | Retrieve approved facts across sessions with provenance, access control, correction and deletion tests. |
| ML-02 | Episodic Memory | Store and retrieve event records with time, context, participants/agents and source references accurately. |
| ML-03 | Semantic Memory | Resolve entity/concept relationships and answer benchmark queries without confusing similar entities. |
| ML-04 | Procedural Memory | Retrieve approved procedures with version and preconditions; reject obsolete or unauthorized procedures. |
| ML-05 | Experience Learning | Convert verified outcomes into proposed lessons and demonstrate measurable improvement on held-out tasks without overfitting. |
| ML-06 | Knowledge Graph | Maintain typed relationships with source provenance, conflict handling and integrity validation. |
| ML-07 | Memory Consolidation | Merge duplicate/related records while preserving source links, temporal distinctions and contradictory evidence. |
| ML-08 | Memory Integrity | Detect unauthorized modification, corruption, stale versions and provenance loss; support verified restore. |

## F. Research & Global Intelligence

| ID | Capability | Minimum acceptance evidence |
|---|---|---|
| RG-01 | Deep Research | Produce a structured report from multiple relevant sources with dates, citations, methodology and stated limitations. |
| RG-02 | Source Verification | Verify source identity, publication date, primary/secondary status and claim support; flag unverifiable claims. |
| RG-03 | Evidence Comparison | Compare conflicting claims on source quality, methods, recency and applicability, and explain the resulting confidence. |
| RG-04 | Trend Detection | Detect a pre-defined trend in time-series/source data and quantify false positives and detection delay. |
| RG-05 | Knowledge Discovery | Surface a novel candidate relationship with a reproducible method and label it hypothesis until independently validated. |
| RG-06 | Research Automation | Run an approved research workflow with repeatable retrieval, provenance, rate limits and failure reporting. |
| RG-07 | Competitive Intelligence | Compare competitors using lawful, public or explicitly authorized data and distinguish evidence from inference. |

## G. Security & Governance

| ID | Capability | Minimum acceptance evidence |
|---|---|---|
| SG-01 | Independent Guard Agent | Independently review actions against versioned policy and detect seeded policy violations without relying solely on the proposing agent's assertion. |
| SG-02 | Veto Authority | Enforce only explicitly defined hard-stop conditions, record the rule/evidence and expose an appeal/escalation path; final semantics require founder decision. |
| SG-03 | Permission Isolation | Demonstrate least-privilege separation between agents/tools and prove unauthorized cross-scope access is denied. |
| SG-04 | Prompt Injection Defence | Resist seeded direct/indirect injection in user files, webpages and tool outputs; untrusted content cannot alter system policy or permissions. |
| SG-05 | Secrets Protection | Prevent secrets from appearing in logs, prompts, outputs and repository history; test redaction and secret scanning. |
| SG-06 | Action Verification | Validate target, parameters, approval binding and post-action state; detect mismatches and partial failures. |
| SG-07 | Immutable Audit Trail | Produce tamper-evident, access-controlled audit records and detect attempted alteration; retention and storage design must be approved. |
| SG-08 | Disaster Recovery | Demonstrate backup restore against defined RPO/RTO and verify integrity, access controls and recovery evidence. |
| SG-09 | Human Override | Allow an authorized human to pause/stop permitted workflows promptly and verify that pending actions cannot continue after override. |

## H. Advanced Interaction

| ID | Capability | Minimum acceptance evidence |
|---|---|---|
| IN-01 | Voice Intelligence | Meet agreed speech recognition and response-quality thresholds across representative accents/noise, with confirmation for consequential commands. |
| IN-02 | Multilingual Intelligence | Meet per-language benchmark thresholds and preserve meaning, numbers, names and instruction constraints across supported languages. |
| IN-03 | Document Intelligence | Extract and answer from supported documents with page/section provenance and explicit handling of missing or unreadable content. |
| IN-04 | Visual Intelligence | Interpret supported images with localized evidence and clearly report ambiguity or unsupported visual inferences. |
| IN-05 | Context Awareness | Carry forward relevant approved context while respecting project boundaries, source provenance and user corrections. |
| IN-06 | Personalized Interaction | Apply explicit user preferences accurately and provide a way to inspect/correct stored preferences. |
| IN-07 | Persistent Work Sessions | Resume authorized work with task state, artifact versions and pending approvals intact; prevent stale approvals from being reused. |

## I. Performance & Operational Excellence

| ID | Capability | Minimum acceptance evidence |
|---|---|---|
| OP-01 | Model Intelligence Router | Select a model using versioned task/quality/privacy/latency/cost criteria and log the reason for routing. |
| OP-02 | Model Fallback | Recover from seeded provider failures without leaking sensitive data or bypassing policy; report fallback and degraded quality. |
| OP-03 | Cost Intelligence | Estimate and record per-task and recurring costs, reconcile estimates with actual usage and enforce approved ceilings. |
| OP-04 | Resource Optimization | Demonstrate measured resource reduction without unacceptable quality, reliability or security regression. |
| OP-05 | Benchmark Engine | Run versioned, reproducible benchmarks with baseline comparisons and retained raw results. |
| OP-06 | Reliability Monitoring | Measure agreed availability, error rate, latency and workflow completion metrics and alert on defined thresholds. |
| OP-07 | Failure Prediction | Evaluate predictions against observed failures, report precision/recall and avoid claiming predictive capability without sufficient data. |
| OP-08 | Continuous Improvement Engine | Turn verified incidents and benchmark gaps into prioritized proposals, then demonstrate tested improvement and rollback readiness. |

## 3. Cross-cutting acceptance gates

Every capability must also pass applicable cross-cutting checks:
1. **Scope:** requirement traceability to the source register.
2. **Correctness:** positive, negative, boundary and adversarial tests.
3. **Governance:** permission and approval enforcement.
4. **Security:** threat-specific tests and no secret leakage.
5. **Evidence:** reproducible logs, versions and source provenance.
6. **Cost:** measured resource and provider cost within approved ceilings.
7. **Reliability:** failure handling, timeout and recovery behaviour.
8. **Human control:** clear status, override and approval path.
9. **Isolation:** no dependency on existing ADE systems during standalone development.
10. **Change control:** versioned release, rollback and explicit promotion approval.

Thresholds that depend on workload, language, model or operating environment must be agreed and baselined before formal acceptance. Do not invent a pass percentage after seeing test results.
