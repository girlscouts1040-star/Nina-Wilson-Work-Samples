# AI Finance Department | Demo Validation Status

**Evidence classification:** Reported design and static-review milestones versus actual runtime results. This document does not certify production readiness.

## Status Summary

| Area | Reported status | Limitation / next gate |
| --- | --- | --- |
| Seven-agent portfolio architecture | Prepared | Conceptual; Agents 4–7 are future-state |
| Revenue, Capacity, Expense workflow structures | Structurally developed | Full production integration not certified |
| Revenue 15-node demo JSON | Prepared, inactive | Not imported or executed |
| Synthetic Revenue cases | 98 variants across 22 families defined | Functional cases NOT RUN |
| Revenue demo static checks | 34 offline checks reported PASS | Does not prove runtime behavior |
| Portfolio presentation checks | 15 static checks reported PASS | Browser visual review and publication pending at reporting time |
| Capacity/Expense demo modules | Reserved, not built | Require separate synthetic fixtures and tests |
| Demo Docker isolation | Review package prepared | Actual runtime controls not verified; startup blocked at reporting time |
| Original R3.1.2 corrected Bash scripts | `bash -n`, ShellCheck and local SHA-256 checks reported PASS | Synthetic backup/restore runtime not performed |
| Historical restore validation | FAIL | Preserved; not superseded by static tests |
| R2 audit-schema migration | NO-GO | Requires separate qualification and approval |
| Real downstream financial release | BLOCKED | No demo result authorizes release |

## Revenue Demo Expected Case

| Control | Expected result |
| --- | --- |
| Environment | PORTFOLIO_DEMO |
| Synthetic data | true |
| Active base sales | $150,000 |
| Forecast | $165,000 |
| Comparison baseline | $300,000 |
| Variance | −45% |
| Reconciliation difference | $0 |
| Material variance flag | true |
| Review required | true |
| Reviewer authenticated | false |
| Audit persisted | false |
| Approval status | NOT_APPROVED |
| Handoff status | BLOCKED |
| Downstream release allowed | false |

**All values above are expected synthetic acceptance criteria, not actual execution evidence.**

## Outstanding Demo Acceptance Gates

- [ ] Verify exact source files and workflow JSON identity.
- [ ] Establish and inspect separate demo runtime isolation, storage, network, and credential boundaries.
- [ ] Inspect imported workflow node inventory and external connection exclusions.
- [ ] Authorize and execute synthetic positive and negative cases separately.
- [ ] Capture actual outputs, error codes, branch coverage, fixture hashes, and failed-safe negative cases.
- [ ] Verify every completed result blocks real financial release.
- [ ] Complete screenshot privacy review and distinguish observed results from expected values.

## Production Controls Not Covered by Demo

Authenticated human review, durable audit writes and readback, exact R2 migration authorization, end-to-end recovery qualification, approved backup automation, scheduling, and real cross-agent financial release remain separate workstreams.

## Evidence Rules for Public Portfolio

- Use **Structurally Developed** for workflows that have a designed canvas but no qualified production evidence.
- Use **Expected / Not Executed** for unrun synthetic cases.
- Use **Reported Isolated PASS** only for a specifically documented isolated test, not a full integration.
- Never use **Production Ready** or **Approved Financial Release** without separately recorded authorization and qualification.
- Do not publish credentials, internal host information, private financial workbooks, or unreviewed exports.

*Update this register only from actual dated evidence and exact artifact identities; preserve earlier failures and superseded baselines.*
