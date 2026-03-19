# First-Week Rollout

## Table of Contents

- Day 0 Preparation
- Day 1 Map the Work
- Day 2 Pick Pilot Tasks
- Day 3 Build Prompt Packs
- Day 4 Run Supervised Live Work
- Day 5 Formalize the Operating Model
- Metrics to Track

## Day 0 Preparation

Complete these setup items before kickoff:

- Name one business owner for each team
- Name one reviewer who can judge output quality
- Gather 5 to 10 recent examples of the team's real work
- List systems used, but keep the onboarding focused on work outcomes rather than tools
- Mark restricted actions such as payments, postings, approvals, external sends, or order commitments

## Day 1 Map the Work

Run a 45 to 60 minute session per team.

Ask:

- What arrives first?
- What do you do with it?
- What do you produce?
- Who checks it before it is final?
- What errors matter most?
- Which steps are annoying but common?

Document each task with:

- Trigger
- Input artifact
- Output artifact
- Current approver
- Error cost
- Volume per week
- Time per item

End Day 1 with three lists:

- Safe to draft
- Safe only with reviewer approval
- Not allowed during pilot

## Day 2 Pick Pilot Tasks

Choose 3 to 5 tasks total, not 3 to 5 per department.

Select work with:

- Clear examples
- Reviewable outputs
- Low blast radius
- High repetition
- Noticeable time savings

Good pilot mix:

- One summarization task
- One drafting task
- One classification or checklist task
- Optionally one analysis-support task if the reviewer is strong

Avoid:

- Work that changes official records directly
- Work with missing ground truth
- Work no one wants to review

## Day 3 Build Prompt Packs

For each pilot task, prepare:

- A plain-language task statement
- Required inputs
- The required output format
- Rules for what the model must not do
- The reviewer checklist
- Two good examples
- One bad example or edge case

Prompt pack template:

```text
Goal: Draft a first-pass response to customer order exceptions.
Inputs: Original order, current stock note, delivery constraint, account notes.
Output: Short internal summary plus external draft reply.
Must do: Flag shortages and decisions needing approval.
Must not do: Promise substitutions, credits, or delivery changes without approval.
Reviewer checks: customer tone, quantities, promises, account-specific constraints.
```

## Day 4 Run Supervised Live Work

Run the pilot on real work with the reviewer present or immediately available.

For each item, record:

- Time to produce the first draft
- Time for reviewer corrections
- Whether the output was usable
- Type of edits needed
- Whether the reviewer trusted the draft

Do not optimize for full automation. Optimize for useful first drafts and predictable review.

## Day 5 Formalize the Operating Model

Decide which pilot tasks fall into these buckets:

- Standardized and ready for broader use
- Useful but still needs tighter instructions
- Too risky or too messy for now

Publish a one-page operating rule set per team:

- Approved use cases
- Required reviewer
- Inputs allowed
- Outputs allowed
- Forbidden actions
- Escalation path

## Metrics to Track

Track a small set of operational metrics:

- Items handled with AI support
- Median reviewer time per item
- Acceptance rate without major rewrite
- Error escapes
- Number of blocked or escalated items
- Staff-reported confidence after each day

Healthy week-one outcome:

- Review time goes down
- Staff understand the boundaries
- No one mistakes drafting help for approval authority
