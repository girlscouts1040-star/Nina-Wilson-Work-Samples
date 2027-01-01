# Expense Intelligence Agent

**Agent 03 of 07 | AI Finance Department**  
*Manufacturing expense analysis • P&L reconciliation • Financial governance*

## Executive Overview

The **Expense Intelligence Agent** is a structurally developed n8n workflow designed to organize manufacturing cost and operating expense inputs, calculate expense summaries, reconcile modeled results with profit-and-loss references, and identify exceptions requiring review. It is the third component of the seven-agent **AI Finance Department** architecture.

The agent is intended to connect capacity and labor-planning context with expense intelligence while preserving explicit controls over data provenance, financial-only handoffs, and downstream authorization.

**Development status:** Structurally developed with isolated calculation and reconciliation testing reported. The full cross-agent integration and production authorization remain unverified.

## Business Challenge

Manufacturing expense planning combines several cost drivers, including materials, packaging, labor, overhead, operating costs, and depreciation. Fragmented calculations and inconsistent classification can create reconciliation differences, double counting, and delays in identifying significant cost changes.

## Solution Approach

The workflow is designed around five controlled activities:

1. **Prepare expense inputs:** Assemble model-derived cost categories, period and scenario assumptions, and supporting P&L reference values.
2. **Validate financial context:** Check source identity, scenario, units, completeness, and whether upstream capacity information is qualified for use.
3. **Calculate expense intelligence:** Aggregate manufacturing costs and operating expenses while maintaining category-level traceability.
4. **Reconcile and review:** Compare calculated totals to reference financial statements, flag exceptions, and guard against duplicate labor or depreciation recognition.
5. **Govern the outcome:** Produce a controlled financial summary without treating synthetic or unapproved results as authorized downstream releases.

## Workflow Overview

```text
Expense model inputs / qualified capacity context
                       |
                       v
             Prepare expense inputs
                       |
                       v
          Validate source and scenario
                       |
                       v
          Calculate expense categories
                       |
                       v
             Reconcile to P&L
                       |
                       v
            Review exceptions
                       |
                       v
         Controlled financial outcome
         (unauthorized handoff blocked)
```

*Conceptual architecture, not a verified end-to-end execution trace.*

## Financial Model and Expense Categories

The development workflow references an **illustrative Hostess Brands LLC cash-flow model**, not authenticated company financial records. The model supports manufacturing-oriented expense planning and P&L comparison.

The reviewed development scope includes:

- Ingredients and raw materials
- Packaging
- Direct labor and manufacturing overhead
- Payroll and bonus
- Lease and utilities
- Marketing
- Depreciation

The calculation design distinguishes **cost of goods sold (COGS)** from operating expenses and treats combined labor summaries as reconciliation controls rather than additional expense lines. Depreciation must not be counted twice.

## Isolated Development Evidence

An earlier isolated January 2027 BASE development review reported the following illustrative calculated values:

| Measure | Reported isolated result |
| --- | ---: |
| Cost of goods sold | $988,174.56 |
| Operating expenses | $141,753.78 |
| Combined modeled expenses | $1,129,928.34 |

These values reflect **isolated development calculations against an illustrative model**. They are not authenticated Hostess financial results, measured business savings, or proof that the entire integrated workflow has passed. Subsequent workbook recalculation and source-fingerprint changes require matching source verification before relying on any prior cache or reconciliation evidence.

## Validation and Readiness

| Control area | Status |
| --- | --- |
| Expense workflow structure | Developed |
| Isolated expense calculation and P&L reconciliation | Reported PASS in development review |
| Synthetic exception and blocked-handoff controls | Reported PASS in isolated review |
| Updated workbook source/fingerprint verification | Must be confirmed for the exact run |
| Authorized Capacity-to-Expense positive handoff | Not verified |
| Authenticated financial approval and durable audit | Outstanding |
| R2 migration | NO-GO |
| Real downstream financial release | BLOCKED |

A synthetic or isolated pass must not be presented as full integration or production certification.

## Intended Business Value

- Improve visibility into manufacturing and operating cost drivers.
- Make expense classifications and P&L reconciliation more consistent.
- Reduce repetitive manual aggregation and review work.
- Highlight discrepancies and unusual cost patterns earlier.
- Support more traceable cross-functional planning between capacity, expense, and finance teams.

These are intended benefits, not quantified realized outcomes.

## Portfolio Screenshots and Captions

The following captions are ready for **sanitized screenshots** once exact filenames and public paths are confirmed.

### Screenshot 1: Expense Intelligence Workflow Overview

**Caption:** *High-level view of the Expense Intelligence Agent, connecting financial-model inputs, expense calculations, reconciliation, exception review, and controlled handoff boundaries.*

### Screenshot 2: Prepare Expense Inputs

**Caption:** *The preparation layer organizes manufacturing cost categories, operating expenses, financial assumptions, and P&L reference data for a consistent analytical baseline.*

### Screenshot 3: Calculate and Reconcile Expenses

**Caption:** *The calculation layer groups modeled manufacturing and operating costs, applies category controls, and compares results with the financial model to identify reconciliation differences.*

### Screenshot 4: Review Exceptions and Financial Handoff

**Caption:** *The review layer identifies expense exceptions and prevents unqualified or synthetic financial outputs from being treated as approved downstream handoffs.*

**Evidence note:** Workflow screenshots show design structure. Displayed synthetic results must be labeled as illustrative, and any unexecuted expected results as *Expected, Not Executed*.

## Technology and Methods

- **Orchestration:** n8n workflow design and conditional review paths
- **Calculation:** Python-based financial modeling and validation
- **Model reference:** Illustrative Excel manufacturing cost and P&L schedules
- **Controls:** Source fingerprinting, scenario alignment, expense classification, reconciliation, and blocked handoffs
- **Portfolio delivery:** Sanitized screenshots, architecture diagrams, and development-status disclosures

## Security and Disclosure

This public README excludes production credentials, API keys, private workbooks, internal network configuration, database access details, and unrestricted workflow exports. The solution is not approved for production financial release.

## About the Project

Developed by **Nina Wilson** as part of the seven-agent **AI Finance Department**, demonstrating finance transformation, manufacturing expense intelligence, and governance-focused automation.

*Agent 03 of 07. Agents 04–07 remain future-state concepts.*
