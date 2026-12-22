# Phase 2 — Initial Technical Feasibility Review

**Date:** 23 December 2026  
**Status:** Desk research started; no installation, provisioning, deployment or external connection performed.  
**Decision status:** Preliminary findings only. No production technology selection is final.

## 1. LangGraph orchestration candidate

Official LangGraph documentation describes it as a low-level orchestration runtime for stateful agents. Its documented primitives include graph state, deterministic and model-driven nodes, persistence/checkpointing, resuming after interruption, human-in-the-loop pauses, streaming and memory.

**Preliminary assessment:** LangGraph remains a credible candidate for ADE's supervisor/orchestrator because the proposed system requires explicit state transitions, approval pauses, recovery and deterministic control flow. LangGraph does not itself provide ADE's independent Guard, founder approval authority, security policy or permission enforcement. Those must be designed and implemented separately.

**Evidence:** https://docs.langchain.com/oss/python/langgraph/overview  
https://docs.langchain.com/oss/python/langgraph/persistence

## 2. Vercel Hobby hosting candidate

Current official Vercel documentation lists Fluid Compute limits for Hobby Functions as a maximum duration of 300 seconds and memory/CPU of 2 GB / 1 vCPU. Pro/Enterprise limits differ. Vercel also documents Workflows and Daemons for longer-running background work, but availability, plan eligibility, pricing and operational suitability must be checked before selection.

**Preliminary assessment:** Do not assume Vercel Hobby alone can host ADE's entire long-running autonomous agent runtime. It may remain a candidate for a lightweight web interface/API layer. Long-running orchestration, persistent workers, local-model inference and durable background processing require a separate architecture decision and measured validation.

**Evidence:** https://vercel.com/docs/functions/limitations  
https://vercel.com/docs/functions/configuring-functions/duration  
https://vercel.com/docs/functions/runtimes  
https://vercel.com/docs

## 3. Qwen / Ollama model route

The Qwen3 project documents multiple model sizes and an Ollama integration. It notes that Ollama must remain running to serve its API and that a model checkpoint must be prepared before use. The Ollama documentation lists supported GPU families and driver requirements.

**Preliminary assessment:** Qwen through Ollama remains a candidate, not a confirmed model route. The model size, quantisation, context length, RAM/VRAM, concurrency, latency, tool-use quality, multilingual performance, licence and operating cost must be tested against the actual target hardware. Model file size alone is not a sufficient RAM/VRAM estimate. No model download or service start was performed.

**Evidence:** https://github.com/QwenLM/Qwen3  
https://docs.ollama.com/gpu  
https://docs.ollama.com/faq

## 4. Initial architecture implication

The evidence supports retaining a modular separation as the working hypothesis:

- Web UI/API layer: Vercel remains a possible candidate, subject to Hobby limits and workload fit.
- Orchestration: LangGraph remains a candidate for stateful workflows and human approval pauses.
- Model serving: Qwen/Ollama remains a candidate requiring hardware-specific tests.
- Governance: ADE's deterministic Guard and exact-action approval enforcement must remain independent of the selected model and hosting provider.
- Persistent state, audit storage and long-running workers: backend remains undecided.

This is an architecture hypothesis, not a deployment decision.

## 5. Phase 2 work still required

1. Compare LangGraph with at least two suitable alternatives against ADE's explicit control-flow, persistence, recovery, testing and portability requirements.
2. Validate Python and dependency compatibility from the repository's declared version constraints.
3. Define a synthetic-data-only model benchmark covering Malay/English instruction following, reasoning, tool-call correctness, refusal boundaries, latency, memory and cost.
4. Establish target hardware inventory before recommending a Qwen model size.
5. Compare Vercel Hobby with a split UI/worker design and at least one alternative hosting route; include total cost and data-egress analysis.
6. Specify memory, audit-log and data-classification options with retention, deletion, encryption and backup requirements.
7. Record evidence and a decision record before closing OD-04 through OD-09.

## 6. Controls and exclusions

No package installation, model download, VPS access, account connection, paid service, deployment, production change, existing ADE integration, trading action or external tool execution was performed or authorised by this desk review. Phase 2 remains research/design only until each consequential action receives separate exact approval.
