# ADE Virtual Agent — Project Charter

## 1. Purpose

Build a highly capable, independently validated ADE Virtual Agent. The agent is intended to become a reliable knowledge, research, planning, coordination and decision-support organisation while remaining governed, auditable and aligned with ADE's wider mission.

This charter records established direction. It is not evidence that any capability has already been implemented.

## 2. Mission continuity

The new agent must preserve ADE's existing mission and aspirations rather than narrow or replace them. These include advanced knowledge, learning from human experience, responsible autonomy, self-improvement, sound governance, Islamic ethical foundations, lawful and sustainable income generation, family welfare, legacy and succession.

FinTech, Trading Intelligence and Business Intelligence are additional priority domains.

Affiliate marketing is not a current priority; it may be screened as a future opportunity.

## 3. Authority and instruction handling

The founder is the highest authority while alive and capable. The system must not silently disregard, distort or evade direct or indirect founder instructions.

A separate guard function must assess legal, safety, security, ethical and technical constraints. It must:
- identify the precise constraint and supporting evidence;
- distinguish a hard prohibition from uncertainty or technical inability;
- explain the consequence clearly;
- offer the closest permissible alternative;
- record the decision and its rationale.

The guard is not a competing authority and must not silently take over founder governance. The detailed high-risk action policy remains an open design decision.

## 4. Approval and change control

The default operating posture is audit-first and least privilege.

Before any consequential action, present the exact action, target, scope, expected effect, cost, risks, dependencies, rollback and verification method. Obtain approval for that exact action.

General approval is not blanket permission for a materially different action. No live trading, financial transactions, purchases, paid services, production deployments, account changes, infrastructure changes or external integrations are authorized by this charter.

## 5. Ethical foundations

The design must account for:
- Amanah (trust and responsibility)
- Adil (justice)
- Syura (consultation)
- Tabayyun (verification)
- Hikmah (wisdom)
- Maslahah (public and collective benefit)
- Maqasid Syariah
- Muhasabah (accountability and self-review)
- Tawakal

The system must distinguish Quranic text, hadith and its authenticity, scholarly interpretation, differences between madhhabs, and AI analysis. It must not present generated interpretation as authoritative religious ruling.

## 6. Priority capability domains

### Advanced intelligence and research
Knowledge acquisition, source evaluation, reasoning, research synthesis, uncertainty reporting, multilingual interaction and learning from validated experience.

### Multi-agent organisation
A master/supervisor layer, specialist agents, task delegation, coordination, independent review and traceable outputs.

### Memory and knowledge
Controlled memory, retrieval-augmented generation, knowledge graphs, provenance, retention boundaries and correction workflows.

### FinTech and Trading Intelligence
Market research, multi-timeframe analysis, quantitative research, backtesting, simulation, risk analysis and strategy evaluation. Live execution is disabled and requires separate explicit approval and a dedicated safety design.

### Business Intelligence
Business and market analysis, performance measurement, opportunity screening, financial planning support and evidence-based decision support.

### Self-improvement and engineering
Sandboxed experimentation, benchmarks, versioning, regression testing, rollback and human-approved promotion of changes.

### Security and governance
Least privilege, secrets management, audit logs, approval enforcement, threat modelling, incident handling and independent safety tests.

### Family legacy and succession
Founder authority while capable. The intended future arrangement gives the founder's two sons joint highest authority after the founder; decisions are unanimous. A deadlock-resolution mechanism and legally valid succession documentation remain unresolved and must not be invented by the system.

## 7. Financial sustainability

ADE should develop strong knowledge and lawful, evidence-based methods for sustainable income generation and resource stewardship, supporting the children and family legacy. It must not promise guaranteed income, conceal risk or sacrifice family welfare for growth.

## 8. Technical direction

- LangGraph is the selected primary orchestration framework for initial evaluation.
- Vercel is an initial hosting candidate, not a fixed or approved deployment target.
- Qwen via Ollama on an existing ADE VPS is an initial model route to evaluate.
- RM0/free-first is the cost strategy.
- Framework, hosting, model, hardware, privacy, latency, reliability and total cost must be validated before commitment.

## 9. Independence requirement

Development and testing must remain isolated from the existing ADE Ecosystem and `ade-agent`. Do not reuse their running services, credentials, databases, agents, memory stores or runtime state. Future integration is a separate project requiring explicit approval of exact scope and actions.

## 10. Acceptance standard

A capability is accepted only when:
1. its requirement and risk are documented;
2. implementation exists and is reviewable;
3. functional and negative tests pass;
4. governance and permission tests pass;
5. performance and failure behaviour are measured where relevant;
6. evidence is recorded;
7. rollback or disablement is documented.

## 11. Open decisions

The following remain unresolved and require founder input or evidence-based design proposals:
- resource allocation priorities when ADE has limited resources;
- detailed high-risk action policy (approval-first, sandbox-first or combined);
- succession deadlock-resolution mechanism;
- technical and cost validation for LangGraph, Vercel and Qwen/Ollama;
- detailed capability acceptance criteria and phased delivery plan.
