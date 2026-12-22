# Governance and Approval Policy — Initial Baseline

**Status:** Design baseline only. Not yet enforced by running code.

## Default-deny posture

All external tools and consequential actions are disabled unless explicitly enabled through a reviewed and approved implementation.

## Approval record

Before requesting approval, the agent must provide:
- action name and exact target;
- purpose and expected result;
- exact scope and affected resources;
- permissions and credentials required;
- cost, including recurring cost;
- security, privacy, legal, financial and operational risks;
- dependencies and preconditions;
- backup and rollback plan;
- verification and evidence plan.

Approval must be explicit and specific to the presented action. Any material change in target, scope, cost, permissions or risk invalidates the prior approval and requires a new one.

## Restricted action classes

The following require separate explicit approval and appropriate controls:
- live trading or financial transactions;
- purchases, subscriptions and paid infrastructure;
- production deployment;
- changes to accounts, credentials, permissions or security settings;
- starting, stopping or modifying services and infrastructure;
- connecting this project to existing ADE systems or third-party services;
- destructive operations, data migrations or irreversible changes.

## Trading safeguards

Trading research, analysis, simulation and backtesting may be developed in isolated test environments. Live order placement, modification or cancellation must remain disabled unless a separate trading-specific authorization and safety design are approved.

## Auditability

Every consequential action should record the request, approval, policy checks, tool/action identity, inputs (with secrets redacted), result, timestamp and verification evidence.

## Guard function

The guard must explain real legal, safety, security or technical constraints. It must not fabricate constraints, silently suppress requests or substitute its own authority for founder governance. It should propose safe and permissible alternatives.

## Current implementation status

This document is not yet enforced in software. No approval engine, guard agent, audit pipeline or trading lock has been implemented by this commit.
