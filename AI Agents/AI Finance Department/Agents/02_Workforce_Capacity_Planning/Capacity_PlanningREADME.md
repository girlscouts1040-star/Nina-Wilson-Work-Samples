# Workforce & Capacity Planning Agent

**Agent 02 of 07 | AI Finance Department**  
*Workforce demand • Manufacturing capacity • Financial control gates*

## Executive Overview

The **Workforce & Capacity Planning Agent** is a structurally developed n8n workflow within the seven-agent AI Finance Department architecture. It is designed to translate revenue and operational assumptions into capacity and labor-planning intelligence, helping finance and operations teams evaluate whether planned activity can be supported by available resources.

The current development focus is manufacturing-oriented capacity planning, with explicit separation between operational assumptions, modeled labor cost, and authorization to pass financial results downstream.

**Status:** Workflow structurally developed and evaluated through isolated development scenarios; not certified for production or unrestricted integration with other agents.

## Business Challenge

Workforce and capacity decisions affect labor spending, production readiness, and forecast reliability. When sales forecasts, staffing assumptions, available hours, utilization, and labor-cost models are reviewed separately, teams can struggle to identify capacity gaps or explain their financial implications.

## Solution Approach

The agent is designed to connect demand assumptions to resource requirements through a controlled planning process:

1. **Prepare planning inputs:** Assemble approved or explicitly synthetic demand, capacity, workforce, utilization, and labor assumptions.
2. **Validate source and handoff context:** Check input completeness, units, scenario identity, and whether upstream Revenue information is authorized for use.
3. **Calculate capacity and workforce needs:** Model available versus required resources and estimate labor implications using the applicable manufacturing planning assumptions.
4. **Review financial and operational exceptions:** Identify capacity pressure, inconsistent assumptions, or unqualified handoffs.
5. **Govern downstream results:** Keep financial-only outputs distinct from production or execution authority, and block unauthorized Expense Intelligence handoffs.

## Workflow Overview

```text
Revenue planning context / approved test fixture
                    |
                    v
      Prepare capacity inputs
                    |
                    v
       Validate assumptions
                    |
                    v
     Model workforce & capacity
                    |
                    v
       Review exceptions
                    |
                    v
      Financial-only handoff gate
           /               \
      Qualified           Blocked
        |                   |
        v                   v
  Future expense       Review / no
  planning boundary    downstream release
```

*Conceptual architecture, not a verified end-to-end execution trace.*

## Financial Model and Development Scope

The solution is being adapted to an **illustrative Hostess Brands LLC financial model**, including manufacturing-oriented planning rather than treating billable service hours as a proxy for production capacity. The workbook is a modeling reference, not authenticated company operating data.

Development considerations include:

- Labor and capacity assumptions appropriate to manufacturing activity.
- Alignment of scenario, forecast period, and source identity across agents.
- Separation of modeled financial costs from operational deployment decisions.
- Prevention of double counting when labor costs are summarized in Expense Intelligence.
- Explicit distinction between synthetic control tests and authorized financial handoffs.

## Validation and Readiness

| Control area | Status |
| --- | --- |
| Capacity workflow structure | Developed |
| Manufacturing labor planning logic | Under development and isolated review |
| Financial-only synthetic blocking scenario | Reported as passed in development review |
| Authorized non-synthetic Revenue-to-Capacity handoff | Not established by isolated tests |
| Authorized Capacity-to-Expense positive handoff | Not verified |
| Production readiness | Not approved |
| R2 migration | NO-GO |
| Downstream financial release | BLOCKED |

A passing isolated control scenario does not demonstrate a complete integrated financial workflow or authorize live downstream execution.

## Intended Business Value

- Improve visibility into workforce and production-capacity requirements.
- Connect demand planning to labor and resource implications.
- Identify potential utilization or staffing constraints earlier.
- Support consistent scenario analysis across finance and operations.
- Reduce repetitive planning and reconciliation effort while retaining governance checkpoints.

These are intended benefits, not measured production outcomes or verified savings.

## Portfolio Screenshots and Captions

The following captions are prepared for **sanitized screenshots**. Images should be inserted only after their exact repository paths and privacy review are confirmed.

### Screenshot 1: Capacity Planning Workflow Overview

**Caption:** *High-level view of the Workforce & Capacity Planning Agent, connecting planning inputs, capacity calculations, review logic, and controlled financial handoff boundaries.*

### Screenshot 2: Workforce and Capacity Inputs

**Caption:** *The input preparation layer organizes demand, labor, utilization, and capacity assumptions so scenarios can be evaluated consistently before calculation.*

### Screenshot 3: Capacity and Labor Evaluation

**Caption:** *The analytical layer translates planning assumptions into modeled resource requirements and labor-cost implications, with validation and exception controls supporting review.*

### Screenshot 4: Review and Downstream Handoff

**Caption:** *The governance layer distinguishes financial planning outputs from authorized downstream execution. Synthetic or unqualified scenarios remain blocked rather than being treated as approved handoffs.*

## Technology and Methods

- **Orchestration:** n8n workflows and conditional routing
- **Calculation:** Python-based modeling and validation
- **Model reference:** Illustrative Excel manufacturing/financial planning workbook
- **Governance:** Source identity, scenario checks, exception review, controlled handoff status
- **Demonstration:** Synthetic scenarios and sanitized portfolio visuals

## Security and Disclosure

This public README excludes credentials, API keys, private model contents, server endpoints, internal infrastructure, and operational access details. Screenshots must be reviewed before publication. Synthetic outputs are not real workforce decisions, approved staffing plans, or authenticated financial releases.

## About the Project

Developed by **Nina Wilson** as part of the **AI Finance Department** portfolio, demonstrating the integration of finance transformation, operational planning, and governed automation.

*Agent 02 of 07. Expense Intelligence is the next structurally developed workflow in the architecture.*
