# Example: POC Plan Document

**Input:**
```
/poc-scope-guard new POC, enterprise data migration for a financial services firm, 
testing ETL performance and audit trail completeness, 3 weeks, 
customer CTO and one architect involved
```

---

# POC Plan: Meridian Capital — Data Migration Evaluation
Date: 2026-05-23
Managed by: [Pre-Sales Engineer Name]

## Problem Statement
This POC will prove that the platform can migrate Meridian Capital's transaction data from the legacy system to the new data warehouse with sub-3-second ETL processing and a complete, tamper-evident audit trail — in their actual environment, with their actual data volume.

---

## Success Criteria

| # | Criterion | Target | Measurement Method |
|---|-----------|--------|--------------------|
| 1 | ETL processing speed | Under 3 seconds per 10,000 transaction records | Automated load test with production-volume sample data |
| 2 | Audit trail completeness | 100% of records traceable end-to-end with timestamp, source, and transformation log | Manual spot-check of 500 records + automated completeness query |
| 3 | Data integrity | Zero data loss or corruption across 3 full migration cycles | SHA-256 hash comparison before and after each cycle |
| 4 | Rollback capability | Full rollback completed within 15 minutes for a 24-hour data window | Live rollback test on day 12 |

**Decision threshold:** All four criteria must pass for a GO recommendation. A CONDITIONAL GO requires criteria 1, 2, and 3 to pass with a documented remediation plan for criterion 4.

---

## Scope

**In scope:**
- ETL pipeline for transaction data (orders, settlements, reconciliation records)
- Audit trail generation and query interface
- Rollback and recovery for single-day data windows
- Performance testing with production-volume data (anonymized)
- Integration with existing PostgreSQL source system

**Explicitly out of scope (agreed before POC start):**
- Real-time streaming ingestion (Phase 2 evaluation, separate scope)
- Integration with the reporting layer or BI tools
- User access management and role-based permissions
- Multi-region replication
- Compliance certification or regulatory reporting (post-implementation phase)

---

## Timeline

| Days | Activity |
|------|---------|
| 1–2 | Environment setup, data sample preparation, access provisioning |
| 3–7 | ETL pipeline build and initial performance testing (criteria 1 and 3) |
| 8 | **Midpoint review with CTO and architect** — progress check, open issues, criteria 4 prep |
| 9–12 | Audit trail validation and rollback test (criteria 2 and 4) |
| 13–14 | Full load test under production-volume conditions, results documentation |
| 15 | **Final readout and GO / NO-GO decision meeting** |

**Total duration:** 3 weeks (15 business days)
**Final decision meeting:** [Date TBD] — Participants: CTO, Architect, Pre-Sales Engineer, Account Executive

---

## Resources

**Customer side:**
- CTO: Executive sponsor, final decision authority, available for midpoint and final readout
- Senior Architect: Day-to-day technical contact, available daily during evaluation

**Our side:**
- Pre-Sales Engineer: POC owner, daily availability
- Solutions Architect: Available for architecture questions, on-call during midpoint and final readout

**Technical access required:**
- Read access to anonymized production data sample (minimum 30-day transaction window)
- Dedicated test environment with network connectivity to source PostgreSQL instance
- Credentials for audit trail query interface

---

## Exit Conditions

The POC is terminated early if:

1. The customer technical team is unavailable for two consecutive scheduled sessions without rescheduling
2. Success criteria are modified without a formal scope revision meeting and written agreement
3. Out-of-scope requests exceed three items without a scope discussion (trigger: schedule a scope revision meeting within 48 hours or pause the POC)
4. The production data sample provided is insufficient for meaningful performance testing

---

## Signature

By signing below, both parties agree that the GO / NO-GO decision at the final readout will be based on the four success criteria above, measured by the methods specified.

Customer Technical Decision Maker: ___________________________ Date: __________

Pre-Sales Engineer: ___________________________ Date: __________

---

# Example: Week 2 Progress Report

**Input:**
```
/poc-scope-guard week 2 report — ETL performance passed (2.1 seconds), data integrity passed all 3 cycles,
audit trail 98% complete (missing 2 edge cases we're fixing), rollback test scheduled for tomorrow.
Customer architect asked if we could also demo the BI connector this week — we said we'd check.
```

---

# POC Weekly Report — Week 2
Account: Meridian Capital | Date: 2026-05-30

## Criteria Progress

| Criterion | Status | Result |
|-----------|--------|--------|
| ETL processing speed | COMPLETED | 2.1 sec / 10k records — PASSES (target: <3 sec) |
| Data integrity | COMPLETED | Zero loss across 3 cycles — PASSES |
| Audit trail completeness | IN PROGRESS | 98% complete; 2 edge cases under investigation, fix expected by Day 13 |
| Rollback capability | SCHEDULED | Live test scheduled for tomorrow (Day 11) |

## Scope Change Request

**Request received:** Customer architect asked to demo the BI connector.
**Scope status:** EXPLICITLY OUT OF SCOPE (see POC Plan, Scope section).
**Recommended response:** "BI connector integration is marked out of scope in our POC plan — we agreed to keep this evaluation focused so you have a clean decision point on the core use case. Happy to scope a Phase 2 evaluation that covers the reporting layer once we have the GO / NO-GO on migration. Does that work?"

Do not demo the BI connector in this POC without a formal scope revision meeting.

## Open Technical Items

| Item | Owner | Expected resolution |
|------|-------|---------------------|
| Audit trail: 2 edge cases missing | Engineering | Day 13 |
| Rollback test setup | Pre-Sales Engineer | Tomorrow (Day 11) |

## Next Week Plan

- Day 11: Rollback live test
- Day 12: Audit trail edge case validation
- Day 13–14: Full load test under production volume
- Day 15: Final readout and GO / NO-GO meeting

## Overall Status: YELLOW

**Reason:** One out-of-scope request received (BI connector). Criteria progress is on track. Status moves to GREEN if rollback test passes tomorrow and no additional scope requests arrive before final readout.

---

# Example: POC Trap Diagnosis

**Input:**
```
/poc-scope-guard trap check — 5 weeks in (was supposed to be 3), timeline extended twice,
3 scope additions (backup integration, SSO, reporting), technical lead missed last 3 calls,
no commercial conversation at all
```

---

## POC Trap Diagnosis: Active

**Assessment date:** 2026-05-23

### Symptom Check

| Symptom | Present | Detail |
|---------|---------|--------|
| Out-of-scope requests ≥ 2 | YES | 3 additions: backup integration, SSO, reporting |
| Success criteria changed | NOT CONFIRMED | Check: have the original criteria shifted or expanded? |
| Timeline extension requested | YES | Extended twice — now 5 weeks vs. 3 planned |
| Decision maker absent | YES | Technical lead missed 3 consecutive calls |
| No commercial conversation | YES | No budget, timeline, or implementation discussion in 5 weeks |

**Active symptoms: 4 of 5**

### Assessment: TRAP ACTIVE

This POC has become a free consulting engagement. Three scope additions, two timeline extensions, and an absent technical lead indicate the evaluation is no longer moving toward a decision. It is moving toward a new request.

### Recommended Action: Reset or Exit

**Option 1 — Reset (attempt first)**

Request a meeting with the CTO (not the technical lead) within 48 hours. Use this framing:

*"We are five weeks into a three-week evaluation and we have covered significant ground — ETL performance, data integrity, and three additional areas that were outside our original scope. Before we go further, I want to make sure we are aligned on what a GO decision looks like and when we are making it. Can we set 30 minutes this week to review the criteria and confirm the decision date?"*

If the CTO agrees and a date is confirmed: resume with a revised, written scope agreement.
If the CTO is unavailable, redirects to the technical lead, or cannot confirm a decision date: proceed to Option 2.

**Option 2 — Exit**

*"We have invested significant time in this evaluation and I want to be direct with you: without a defined decision date and a technical decision maker engaged in the process, we are not in a position to continue adding scope. I would rather pause now and restart when the conditions are right than extend an evaluation that is not moving toward a decision. Let us schedule 30 minutes to discuss what would need to be true for a properly scoped evaluation to start."*

Stopping this POC today costs you five weeks. Continuing costs you another four to eight weeks and ends with the same "budget closed" message. Exit now and preserve your time for a winnable evaluation.
