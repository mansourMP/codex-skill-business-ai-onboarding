# Role-Based Use Cases

## Table of Contents

- Accounting
- Operations
- Admin
- Wholesale-Market Teams
- Prompt Patterns

## Accounting

Use Codex for first-pass support, not ledger authority.

Good use cases:

- Summarize invoice discrepancies for reviewer approval
- Draft collection follow-ups from aging reports
- Explain month-end variance notes in plain language
- Reformat supplier statements into a review checklist
- Compare remittance advice against open items

Example:

```text
Input: Supplier invoice, PO, goods receipt, and AP note.
Task: Draft a discrepancy summary with likely cause, missing evidence, and recommended next reviewer action.
Must not: approve posting, change vendor master, or invent coding.
```

## Operations

Use Codex where the work is messy, repetitive, and coordination-heavy.

Good use cases:

- Triage order or shipment exceptions
- Convert call notes into action lists
- Draft SOP updates after recurring incidents
- Normalize issue handoff notes across shifts
- Prepare internal summaries for delayed deliveries

Example:

```text
Input: Delivery exception note, account priority, stock status, and route constraint.
Task: Draft an internal exception summary and propose next actions for supervisor review.
Must not: promise delivery dates, substitutions, or credits.
```

## Admin

Use Codex to reduce coordination overhead and document friction.

Good use cases:

- Draft calendar coordination emails
- Summarize meetings into action lists
- Prepare onboarding document packets
- Standardize vendor setup checklists
- Rewrite rough notes into formal internal memos

Example:

```text
Input: Raw meeting notes and attendee list.
Task: Produce decisions, open questions, owners, and due dates in a clean internal format.
Must not: assign approvals that were not actually given.
```

## Wholesale-Market Teams

Apply this pattern to produce distributors, wholesale stalls, importers, and similar market-style businesses where pricing, stock, and customer promises change quickly.

Good use cases:

- Compare supplier offer sheets and highlight unusual changes
- Draft buyer outreach using approved price and stock inputs
- Summarize daily sell-through and shortage notes
- Prepare promo planning options for manager review
- Normalize handwritten or chat-based order notes into a clean order summary

Example:

```text
Input: Supplier offer list, yesterday's movement, current stock, and priority customers.
Task: Build a manager-ready buying brief with risks, opportunities, and open decisions.
Must not: commit buy quantities, quote final prices, or confirm allocations.
```

## Prompt Patterns

Use these structures repeatedly:

### Draft With Guardrails

```text
Draft a first-pass output for [task].
Use only the facts in [inputs].
Format the output as [template].
Flag anything that needs manager approval.
Do not [forbidden actions].
```

### Recommendation Brief

```text
Review [inputs] and prepare a recommendation brief.
Include: situation, options, risks, recommended next action, and what still needs human approval.
Do not make the decision.
```

### Triage and Escalate

```text
Classify each item as standard, needs review, or escalate now.
Give one-sentence reasoning.
If data is missing or contradictory, escalate instead of guessing.
```
