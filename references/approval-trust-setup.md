# Approval and Trust Setup

## Table of Contents

- Core Principle
- Four Authority Levels
- Default Approval Matrix
- Red-Line Actions
- Review Checklist
- Escalation Rules

## Core Principle

Treat Codex as a draft and analysis assistant first. Trust is earned by showing that outputs are reviewable, constrained, and easy to correct.

Do not grant authority based on how fluent the output sounds. Grant authority only when a human owner remains clearly responsible for approval.

## Four Authority Levels

### Level 0: No AI

Use for payroll, banking credentials, tax filing submission, legal commitments, and sensitive employee matters.

### Level 1: Draft Only

Allow Codex to summarize, draft, classify, translate, normalize, and prepare internal checklists.

Human must approve before:

- sending anything external
- recording anything official
- changing master data
- committing inventory, prices, credits, or payment terms

### Level 2: Prepare Internal Recommendation

Allow Codex to compare options, explain variances, suggest next actions, or assemble a recommendation pack.

Human must still decide and approve the outcome.

### Level 3: Controlled Execution

Use only after the company has explicit controls, audit logging, and role-based approval.

This level is usually out of scope for initial onboarding of non-technical teams.

## Default Approval Matrix

| Activity | AI may do | Human must do |
| --- | --- | --- |
| Vendor invoice intake | Extract fields, summarize exceptions, draft coding suggestion | Approve coding and posting |
| Customer email handling | Draft reply and internal summary | Send final reply |
| Reorder planning | Prepare reorder recommendation | Approve PO or replenishment |
| Meeting follow-up | Draft actions and owners | Confirm actions and send |
| Collections support | Draft reminder and payment status summary | Approve tone, facts, and send |
| Product assortment review | Compare vendor sheets and propose shortlist | Choose range and commit buys |

## Red-Line Actions

Keep these human-only during onboarding:

- Release or approve payments
- Post journal entries
- Submit tax forms
- Create or change bank details
- Promise customer-specific pricing or credit
- Confirm inventory adjustments
- Change payroll information
- Create legal or regulatory representations

## Review Checklist

Use a short checklist that matches the business risk:

- Are the facts complete?
- Are numbers copied correctly?
- Does the draft invent any commitment or approval?
- Does the output expose confidential data to the wrong audience?
- Does the action belong to the reviewer’s authority?
- Is the next step explicit?

## Escalation Rules

Escalate when:

- an output changes money, legal position, or stock
- the input is incomplete or contradictory
- the task falls between departments
- the reviewer cannot explain why the draft is correct
- the user asks Codex to bypass a normal approval step

If escalation is needed, stop and convert the output into a decision brief instead of pretending the task is complete.
