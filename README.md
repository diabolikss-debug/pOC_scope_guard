# POC Scope Guard

A Claude Code slash command that defines success criteria before a POC starts, draws scope boundaries, tracks scope drift throughout the evaluation, generates weekly progress reports, and flags POC trap symptoms before they cost you a deal.

---

## The problem this solves

The most common pre-sales loss scenario looks like this: a four-week POC ends with the technical team celebrating, then a "budget closed" message arrives. The competitor wins the account six months later.

The POC did not fail. It was never properly defined.

Without written success criteria agreed before day one, the evaluation never ends. The buyer can always ask for one more test. The engineer keeps delivering free consulting. And the "POC" becomes a proof of patience, not a proof of concept.

The fix is not a better technical demonstration. It is a document that defines what success looks like, what is in scope, what is explicitly out of scope, and when the decision happens — signed before the first configuration.

POC Scope Guard builds that document with you, monitors drift as the evaluation runs, and tells you when you are in a trap before the window to reset closes.

---

## What it produces

The tool operates in four modes:

**Mode 1 — POC Plan Document**
A complete pre-POC agreement covering problem statement, success criteria (measurable, specific), scope in and out, timeline, resources, exit conditions, and signature lines. Produced before the first day of the evaluation.

**Mode 2 — Weekly Progress Report**
A structured update against criteria, with scope drift status flagged automatically. GREEN / YELLOW / RED classification based on drift indicators.

**Mode 3 — POC Trap Diagnosis**
Five-symptom check: scope creep, timeline extension, shifting criteria, absence of decision maker, no commercial conversation. Risk score and recommended action (continue / reset / exit).

**Mode 4 — Technical Close Document**
A go/no-go summary mapping each criterion to its measured result, supporting the final commercial conversation.

---

## The Five POC Trap Symptoms

| Symptom | Risk Level |
|---------|-----------|
| Out-of-scope requests ≥ 2 | YELLOW |
| Success criteria changed mid-POC | RED |
| Timeline extension requested | RED |
| New people added to buyer's evaluation team | YELLOW |
| "Show me one more thing" ≥ 3 times | YELLOW |
| Budget / timeline discussion started before POC ends | GREEN (good signal) |

Two or more symptoms active at the same time triggers a reset recommendation. Four or more triggers an exit recommendation.

---

## Installation

### Option A — Skill (user-level, works across all projects)

```bash
git clone https://github.com/diabolikss-debug/poc-scope-guard.git
mkdir -p ~/.claude/skills/poc-scope-guard
cp poc-scope-guard/SKILL.md ~/.claude/skills/poc-scope-guard/SKILL.md
```

The `/poc-scope-guard` command is now available in every Claude Code session.

### Option B — Slash command (project-level)

```bash
mkdir -p .claude/commands
cp poc-scope-guard/.claude/commands/poc-scope-guard.md .claude/commands/poc-scope-guard.md
```

Requires [Claude Code](https://claude.ai/code).

---

## Usage

In Claude Code, type `/poc-scope-guard` and select a mode:

```
/poc-scope-guard
```

The tool will ask which mode you need, then guide you through the relevant questions.

Or start directly with context:

```
/poc-scope-guard new POC — enterprise storage migration, 3-week evaluation, customer wants to test performance and data integrity, not sure how to write the success criteria
```

```
/poc-scope-guard week 2 report — storage POC, performance criteria passed, but customer asked to also test backup integration, which was out of scope
```

```
/poc-scope-guard trap check — 4 weeks in, 3 scope additions, evaluation extended once, technical lead hasn't joined the last two calls
```

---

## How it works

**For a new POC:** The tool asks eight questions, one at a time. Problem statement, success criteria (minimum two, maximum five), scope in, scope out, timeline, resources, exit conditions, decision meeting. It produces a ready-to-share document. Get the buyer's name on it before day one.

**For weekly reports:** You describe what was tested and what happened, including any new requests. The tool produces the structured report, applies the drift rules, and gives you a status classification you can share with your manager and your deal team.

**For trap diagnosis:** You answer five questions about the current state of the POC. The tool gives you a risk score and, if the risk is high, the exact conversation to have with the buyer to reset or exit.

The success criteria section is the most important part. The tool will push back on vague criteria. "The integration should work" is not a criterion. "The API sync completes in under 3 seconds for payloads up to 10,000 records, confirmed by load test" is a criterion.

---

## Example output

See [`examples/poc-plan-example.md`](examples/poc-plan-example.md) for a complete POC Plan document generated with:

```
/poc-scope-guard new POC, enterprise data migration for a financial services firm, testing ETL performance and audit trail completeness, 3 weeks, customer CTO and one architect involved
```

---

## Design principles

**The document is the product.** A POC without a signed scope document is a demo that hasn't ended yet. The plan is not bureaucracy — it is the artifact that makes the GO / NO-GO conversation possible.

**Out-of-scope is as important as in-scope.** Writing what you are not testing prevents scope creep before it starts. If the buyer can point to a written agreement that excludes a request, the conversation about adding it becomes a scope discussion, not a customer service obligation.

**Hard timelines create decisions.** Two to three weeks for most POCs. Longer evaluations do not produce better decisions — they produce evaluation fatigue and competitor counter-moves. The deadline is a feature.

**Criteria drift kills deals.** If success criteria change after the POC starts, the evaluation has no end state. The tool flags this immediately and provides a reset script.

**Exit is a valid outcome.** Sometimes the right move is to stop the POC and return when conditions are right. An engineer who walks away from a trap POC preserves their time for winnable evaluations. The tool helps make that call earlier.

---

## Related

This tool was developed alongside **Chapter 10** of the "What Makes a Great Pre-Sales?" series — *POC, Pilot, and Demo Management*.

The series covers the practical skills of enterprise pre-sales engineering: technical depth, discovery methodology, customer psychology, reading specifications, solution design, vendor relationships, proposal writing, and POC management. Available on [Medium](https://medium.com/@diabolikss) and [Spotify](https://open.spotify.com/show/).

Other tools from the series:
- [Pre-Sales Discovery Assistant](https://github.com/diabolikss-debug/pre-sales-discovery-assistant) (Chapter 4)
- [Architecture Decision Recorder](https://github.com/diabolikss-debug/architecture-decision-recorder) (Chapter 7)
- [Vendor Battlecard Generator](https://github.com/diabolikss-debug/vendor-battlecard-generator) (Chapter 8)
- [RFP Proposal Alchemist](https://github.com/diabolikss-debug/rfp-proposal-alchemist) (Chapter 9)
- [Pre-Sales Visibility Scorecard](https://github.com/diabolikss-debug/presales-visibility-scorecard) (Chapter 11)
- [Pre-Sales Career Navigator](https://github.com/diabolikss-debug/presales-career-navigator) (Chapter 12)

---

## License

MIT
