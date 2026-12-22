# Requirement Traceability Matrix

This matrix connects the 70 named capabilities and the additional accepted cross-cutting requirements to proposed subsystems and inspectable acceptance evidence. All mappings are design-level only, not implementation claims.

## 1. The 70 capability requirements

| Requirement IDs | Proposed subsystem | Acceptance evidence |
|---|---|---|
| AI-01–AI-08 | Reasoning and Decision Engine | ACCEPTANCE_CRITERIA.md section A |
| AU-01–AU-08 | Master Agent / Supervisor | ACCEPTANCE_CRITERIA.md section B |
| MA-01–MA-07 | Specialist Agent Registry / Supervisor | ACCEPTANCE_CRITERIA.md section C |
| SE-01–SE-08 | Sandboxed Engineering and Evolution | ACCEPTANCE_CRITERIA.md section D |
| ML-01–ML-08 | Memory and Knowledge Service | ACCEPTANCE_CRITERIA.md section E |
| RG-01–RG-07 | Research and Evidence Service | ACCEPTANCE_CRITERIA.md section F |
| SG-01–SG-09 | Independent Guard / Approval / Audit | ACCEPTANCE_CRITERIA.md section G |
| IN-01–IN-07 | Interaction Gateway | ACCEPTANCE_CRITERIA.md section H |
| OP-01–OP-08 | Model Router / Observability / Evaluation | ACCEPTANCE_CRITERIA.md section I |

## 2. Additional accepted requirements

| Requirement IDs | Proposed subsystem | Acceptance evidence |
|---|---|---|
| MIS-01–MIS-07 | Core identity, Research, Learning and Evaluation | CROSS_CUTTING_REQUIREMENTS.md rows MIS-01–MIS-07 |
| AUT-09–AUT-10 | Supervisor / Sandboxed Evolution | CROSS_CUTTING_REQUIREMENTS.md rows AUT-09–AUT-10 |
| GOV-01–GOV-03 | Governance / Interaction / Evidence | CROSS_CUTTING_REQUIREMENTS.md rows GOV-01–GOV-03 |
| ETH-01–ETH-02 | Ethics / Research and Evidence | CROSS_CUTTING_REQUIREMENTS.md rows ETH-01–ETH-02 |
| ORG-08 | Agent Registry / Cost Intelligence | CROSS_CUTTING_REQUIREMENTS.md row ORG-08 |
| LEG-01–LEG-04 | Core Governance / Succession support | CROSS_CUTTING_REQUIREMENTS.md rows LEG-01–LEG-04 |
| FIN-01–FIN-02 | Business Intelligence / Cost Intelligence / Approval | CROSS_CUTTING_REQUIREMENTS.md rows FIN-01–FIN-02 |
| DOM-01–DOM-02 | Domain Architecture / Opportunity Screening | CROSS_CUTTING_REQUIREMENTS.md rows DOM-01–DOM-02 |
| TRD-01–TRD-02 | Trading Research / Deterministic Risk Boundary | CROSS_CUTTING_REQUIREMENTS.md rows TRD-01–TRD-02 |
| ARC-01 | Architecture Decision Records | CROSS_CUTTING_REQUIREMENTS.md row ARC-01 |
| ISO-01 | Infrastructure / Security Boundary | CROSS_CUTTING_REQUIREMENTS.md row ISO-01 |
| COST-01 | Cost Intelligence / Approval | CROSS_CUTTING_REQUIREMENTS.md row COST-01 |

## 3. Cross-cutting acceptance gates

Every capability and cross-cutting requirement must also pass applicable checks:
1. **Scope:** traceability to a source requirement and stable ID.
2. **Correctness:** positive, negative, boundary and adversarial tests.
3. **Governance:** permission and approval enforcement.
4. **Security:** threat-specific tests and no secret leakage.
5. **Evidence:** reproducible logs, versions and source provenance.
6. **Cost:** measured resource/provider cost within approved ceilings.
7. **Reliability:** failure handling, timeout and recovery behaviour.
8. **Human control:** clear status, override and approval path.
9. **Isolation:** no dependency on existing ADE systems during standalone development.
10. **Change control:** versioned release, rollback and explicit promotion approval.

Thresholds depending on workload, language, model or operating environment must be agreed and baselined before formal acceptance. Do not invent a pass percentage after seeing test results.

## 4. Coverage control

- 70 capability requirements: 70 stable IDs, each mapped to an acceptance criterion.
- Additional accepted requirements: 28 stable IDs, each mapped to an owner and minimum acceptance evidence.
- Total documented source-derived requirement IDs: 98.
- No item may be marked implemented or verified based only on this matrix.
