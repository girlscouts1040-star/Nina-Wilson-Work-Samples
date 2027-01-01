# AI Finance Department | Demo Workflow Overview

**Scope:** Presentation and synthetic demonstration architecture, not a production deployment.

## Executive Summary

The AI Finance Department is a proposed seven-agent financial intelligence framework. Three n8n workflows are structurally developed: Revenue Intelligence, Workforce & Capacity Planning, and Expense Intelligence. Four additional roles are future-state concepts. The portfolio demo is intended to explain their responsibilities, decision gates, and planned orchestration without implying that the complete system is operational.

## Seven-Agent Map

| Agent | Purpose | Demo representation |
| --- | --- | --- |
| 01 Revenue Intelligence | Sales forecasting, reconciliation, material-variance review | Inactive 15-node synthetic demo artifact prepared; not executed |
| 02 Workforce & Capacity Planning | Resource and manufacturing capacity requirements, labor implications | Module reserved; independent demo not built |
| 03 Expense Intelligence | Manufacturing costs, operating expenses, P&L reconciliation | Module reserved; independent demo not built |
| 04 Cash Flow & Liquidity | Cash forecasting and liquidity insight | Future-state architecture only |
| 05 Budget & Scenario Planning | Budget and what-if comparisons | Future-state architecture only |
| 06 Financial Controls & Risk | Financial governance and exception oversight | Future-state architecture only |
| 07 Executive Finance Briefing | Consolidated leadership insights | Future-state architecture only |

## Featured Revenue Workflow

The reviewed Revenue workflow canvas groups activity into three areas:

1. **Prepare Sales Forecast:** Read and assemble sales assumptions, customer/channel forecast inputs, and P&L reference values.
2. **Validate Approval Scenario:** Validate inputs, calculate the revenue forecast, and assess reconciliation and material-variance conditions.
3. **Report Review Outcome:** Route exceptions or handoff-eligible outcomes through review and comparison checks.

The separate demo specification uses an invented January 2030 BASE case with four active customers and one inactive customer. Expected synthetic results: active base sales **$150,000**, forecast **$165,000**, prior comparison baseline **$300,000**, variance **−45%**, reconciliation difference **$0**, material exception, and **BLOCKED** financial handoff.

**Expected, not executed:** These figures are scenario acceptance targets, not observed workflow results or authenticated company financial information.

## Demo Control Boundaries

- Separate local environment; no access to production Hostinger services, credentials, databases, or financial systems.
- Manual trigger only; no schedules, webhooks, external-service calls, or downstream agent dispatch.
- Simulated review states are not authenticated approvals.
- Every completed demo result must remain `handoff_status=BLOCKED` and `downstream_release_allowed=false`.
- Isolation and runtime testing require separate authorization before execution.

## Suggested Portfolio Walkthrough

1. Introduce the seven-agent architecture and maturity distinctions.
2. Show the Revenue workflow's three visible stages.
3. Explain the synthetic material-variance case and intended exception path.
4. Show the blocked financial-release boundary.
5. Preview Capacity and Expense modules and label Agents 4–7 as future-state.

## Evidence Limitations

A workflow canvas, static JSON inspection, and an illustrative result do not establish functional execution, production audit persistence, recovery qualification, or integrated cross-agent authorization. Use the accompanying `validation_status.md` for the evidence register.
