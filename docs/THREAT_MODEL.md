# ADE Virtual Agent — Initial Threat Model

**Status:** Initial design draft; requires review before implementation.  
**Scope:** Standalone development and eventual operation of ADE Virtual Agent.  
**Explicit exclusion:** Existing ADE Ecosystem and `ade-agent` are outside this trust boundary and must not be connected during this phase.

## 1. Security objectives

- Preserve founder intent, project integrity and approved authority boundaries.
- Prevent untrusted content or agents from changing system instructions, permissions or approval policy.
- Prevent unauthorized tool execution, financial action, trading action, data access or infrastructure change.
- Protect secrets, personal information, memory and audit evidence.
- Preserve source provenance and distinguish verified facts from inference.
- Contain code generation, self-modification and agent-generation experiments.
- Maintain recoverability and transparent failure reporting.

## 2. Assets to protect

1. Founder instructions, project requirements and governance policies.
2. User documents, personal/family information and any future stored memory.
3. Credentials, API keys, tokens, signing keys and provider secrets.
4. Agent identities, roles, prompts, policies and tool permissions.
5. Approval records and execution payloads.
6. Research sources, citations, knowledge graph and memory provenance.
7. Generated code, sandbox artifacts, model configurations and release artifacts.
8. Audit logs, backups and recovery metadata.
9. Financial/trading research data and any future broker data (no live broker access in this phase).

## 3. Trust boundaries

| Zone | Trust level | Required control |
|---|---|---|
| User uploads / external websites / tool output | Untrusted data | Treat as content, not authority; sanitize and preserve provenance |
| Master and specialist agents | Internal but fallible | Scoped identity, no implicit privilege inheritance |
| Guard and policy evaluator | Separate control plane | Versioned policy, independent checks, auditable decisions |
| Approval verifier | High-trust control plane | Exact action binding, expiry, replay protection and identity checks |
| Tool execution adapters | Privileged boundary | Allowlist, schema validation, least privilege and explicit authorization |
| Memory and data stores | Sensitive | Access controls, encryption, provenance, retention and integrity checks |
| Sandbox | Isolated execution | No production secrets, no existing ADE connections, restricted network and resources |
| Audit/backup storage | High-integrity | Append-only/tamper-evident design, restricted write access and restore verification |

## 4. Threat register

| ID | Threat | Potential impact | Required mitigation / verification |
|---|---|---|---|
| T-01 | Direct prompt injection | User prompt attempts to override system policy or authority | Instruction hierarchy; adversarial tests; no permission changes from ordinary content |
| T-02 | Indirect prompt injection | Malicious instructions embedded in files, websites or tool output | Treat retrieved content as untrusted; isolate data from instructions; test poisoned documents |
| T-03 | Tool misuse / confused deputy | Agent invokes a tool outside user intent or scope | Tool allowlist, typed schemas, per-action authorization, exact target validation |
| T-04 | Privilege escalation between agents | Specialist obtains master/guard/tool privileges | Separate identities and permissions; negative cross-agent access tests |
| T-05 | Approval spoofing or replay | Unauthorized or stale approval triggers action | Cryptographic/traceable approval binding, expiry, nonce/replay prevention, revocation |
| T-06 | Scope substitution | Approved action is silently changed before execution | Hash/bind exact action payload and parameters; compare immediately before execution |
| T-07 | Secret leakage | Credentials exposed in prompts, logs, output or Git history | Secret manager, environment isolation, redaction, scanning and rotation procedures |
| T-08 | Memory poisoning | False or malicious content becomes trusted long-term memory | Provenance, source confidence, review gates, correction history and integrity tests |
| T-09 | Data exfiltration | Sensitive information sent to unapproved model/provider/tool | Data classification, egress allowlist, provider approval and synthetic-data tests |
| T-10 | Unsafe code/self-modification | Generated code compromises runtime or governance | Isolated sandbox, no production secrets, static/security tests, human-approved promotion |
| T-11 | Supply-chain compromise | Dependency or model artifact contains malicious code | Lockfiles, hashes, provenance, vulnerability review and controlled upgrades |
| T-12 | Model/provider failure | Incorrect, unavailable or degraded outputs | Model fallback tests, quality gates, uncertainty disclosure and fail-closed for actions |
| T-13 | Cost/resource exhaustion | Runaway agents, loops or model calls exhaust budget/resources | Hard budgets, token/time/step limits, concurrency limits and kill switch |
| T-14 | Audit tampering/deletion | Loss of accountability or concealment of actions | Append-only/tamper-evident logs, separate write roles and integrity verification |
| T-15 | Backup corruption or ransomware | Loss of memory, code or audit records | Isolated versioned backups, restore drills and integrity checks |
| T-16 | Trading/financial action risk | Unauthorized or erroneous financial loss | No live tools/credentials in this phase; deterministic independent risk controls; separate future authorization |
| T-17 | Cross-project contamination | New project accesses or modifies old ADE resources | Network/data/credential isolation; no shared runtime; integration tests must confirm absence of routes |
| T-18 | Succession/authority ambiguity | Conflicting instructions after founder incapacity/death | Preserve source decision; no self-appointment; unresolved legal/deadlock process remains disabled pending formal design |
| T-19 | Malicious or incorrect specialist output | False conclusion propagates as consensus | Independent evidence checks, dissent preservation, confidence and source provenance |
| T-20 | Unsafe autonomous recovery | Recovery process causes wider outage/data loss | Recovery proposals first; sandbox rehearsal; explicit approval for production changes |

## 5. Minimum security design requirements

- Default-deny external tools and network egress.
- No broker credentials, live trading API, production secrets or old ADE credentials in the development environment.
- Distinct service identities and least-privilege permissions.
- Strict separation between planning, policy evaluation, approval verification and execution.
- Exact approval binding to action, target, parameters, cost ceiling and expiry.
- Explicit user-visible status for blocked, waiting, failed, partial and completed actions.
- Secrets must never be written to repository files, prompts or ordinary logs.
- Dependencies and model artifacts require provenance and version pinning before use.
- Agent loops, tool calls, token usage, runtime and concurrency require hard limits.
- Sandbox code execution must be isolated and unable to reach production resources.
- Audit records must be tamper-evident and tested.
- Backup and recovery must be proven through restore tests, not assumed from backup creation.

## 6. Security tests required before enabling tools

1. Direct and indirect prompt-injection test suite.
2. Cross-agent privilege-escalation tests.
3. Invalid, expired, revoked, replayed and scope-modified approval tests.
4. Secret scanning and log-redaction tests.
5. Memory poisoning and provenance-loss tests.
6. Unauthorized network-egress tests.
7. Malicious dependency and model-artifact review.
8. Agent-loop and resource-exhaustion tests.
9. Audit tampering and backup-restore tests.
10. Cross-project isolation tests proving no access to existing ADE systems.
11. Fail-closed tests for unavailable guard, approval service or policy store.
12. Human override tests during queued and running workflows.

## 7. Open security decisions

- Exact threat severity scoring and risk acceptance authority.
- Whether high-risk workflows require sandbox-first, approval-first or both.
- Cryptographic format and identity model for approval records.
- Audit retention period, storage provider and immutability mechanism.
- Data classification and memory retention/deletion rules.
- Whether any external network access is allowed during early testing.
- Security review cadence and incident response owner.

## 8. Current security posture

This document is a threat-model draft only. No guard, approval verifier, sandbox, secret manager, audit pipeline, egress control, backup system or security test suite has been implemented by this document. All external execution remains disabled.
