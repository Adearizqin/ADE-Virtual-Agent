# Requirement Traceability Matrix

This matrix connects every accepted capability ID to a proposed subsystem and the acceptance criteria document. Mapping is provisional architecture, not an implementation claim.

| Requirement IDs | Proposed subsystem | Acceptance evidence |
|---|---|---|
| AI-01–AI-08 | Reasoning and Decision Engine | `ACCEPTANCE_CRITERIA.md` section A |
| AU-01–AU-08 | Master Agent / Supervisor | `ACCEPTANCE_CRITERIA.md` section B |
| MA-01–MA-07 | Specialist Agent Registry / Supervisor | `ACCEPTANCE_CRITERIA.md` section C |
| SE-01–SE-08 | Sandboxed Engineering and Evolution | `ACCEPTANCE_CRITERIA.md` section D |
| ML-01–ML-08 | Memory and Knowledge Service | `ACCEPTANCE_CRITERIA.md` section E |
| RG-01–RG-07 | Research and Evidence Service | `ACCEPTANCE_CRITERIA.md` section F |
| SG-01–SG-09 | Independent Guard / Approval / Audit | `ACCEPTANCE_CRITERIA.md` section G |
| IN-01–IN-07 | Interaction Gateway | `ACCEPTANCE_CRITERIA.md` section H |
| OP-01–OP-08 | Model Router / Observability / Evaluation | `ACCEPTANCE_CRITERIA.md` section I |

## Cross-cutting requirements

| Requirement area | Proposed owner | Evidence |
|---|---|---|
| Mission and ethics | Core identity / principles and governance | Charter, source traceability, ethics review tests |
| Founder authority and exact approval | Approval Engine | Approval state-machine and negative tests |
| Family welfare and financial limits | Governance / Cost Intelligence | Budget-ceiling tests and shutdown/reduction policy |
| Islamic source integrity | Research and Evidence Service | Source classification, authenticity and interpretation tests |
| FinTech / Trading Intelligence | Domain specialists plus deterministic risk boundary | Historical/synthetic benchmark; no live execution |
| Business Intelligence | BI specialist and data-quality layer | Reproducible metrics and source lineage |
| Succession and equal joint authority | Core governance (non-executing policy) | Conflict scenarios; unresolved legal deadlock not implemented |
| Standalone isolation | Infrastructure and tool boundary | Network, credential, storage and integration-negative tests |
| Self-evolution | Sandboxed Engineering | Benchmark, regression, promotion and rollback evidence |

## Coverage control

The requirements register contains 70 capability IDs. Each must eventually have:
- one or more implementation components;
- a test case or explicit reason why not testable;
- owner and status;
- evidence artifact;
- known limitations;
- security and cost impact.

No item may be marked implemented or verified based only on this matrix.
