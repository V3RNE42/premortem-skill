---
name: premortem-skill
description: "Use when you want to stress-test a plan, decision, or project before committing to it. Runs a structured pre-mortem analysis: projects the plan 6 months into the future, assumes it failed, and reverse-engineers why."
---

# Pre-Mortem Skill

## When to Use

- You're about to make a **high-stakes decision** (launch, hire, pricing change, partnership)
- You have a **plan** but something feels off — you can't name it yet
- You're committing to something with **real cost** (time, money, reputation) if it fails
- You want to **stress-test an assumption** before investing weeks or months
- You need an **outside view** of your plan that isn't filtered by optimism

**Don't use for:**
- Trivial decisions where being wrong costs < a few hours
- Decisions that have already been made and can't be reversed
- Pure brainstorming — this is an evaluation tool, not a generation tool

## How It Works — The 5-Step Process

### Step 1 — Gather Context

The skill scans the conversation and workspace for:
- What the plan is
- Who it's for
- What success looks like
- The key assumptions being made
- Any constraints, deadlines, or budgets

If context is insufficient, ask focused questions one at a time until you have enough to run a useful pre-mortem.

### Step 2 — Generate Failure Modes

Set the frame: *"It's 6 months from now. This plan has failed completely. Here's why."*

List every genuine reason the plan could have died. The number depends on the plan — could be 4, could be 9. Be specific: vague failure modes ("it didn't work") are useless; specific ones ("our go-to-market assumed a 30-day sales cycle but enterprise deals take 90 days") are where the value lives.

**Prompt pattern:**
```
I need you to run a pre-mortem on this plan.

You are 6 months in the future. The plan has failed completely. Your job is to list every genuine reason it could have died. Be specific — name names, cite mechanisms, describe sequences.

Plan: [describe plan in 3 sentences]

List the failure modes, then for each one:
- Why would this specific failure happen?
- What hidden assumption makes it possible?
- What would the early warning signs look like?
```

### Step 3 — Spawn Parallel Investigations

For each failure mode, investigate it independently. Each investigation produces a short case study:

- How did this specific failure play out (narrative)?
- What was the underlying assumption behind it?
- What early warning signs would you have seen?
- What would have prevented it?

**Parallel structure** — all investigations run simultaneously, sharing no context. This prevents cross-contamination and gives each failure mode full attention.

### Step 4 — Synthesize

Pull everything into a single synthesis with these categories:

- **Most likely failure** — The one to focus on and mitigate first
- **Most dangerous failure** — The one worth insuring against even if less likely (high impact)
- **Biggest hidden assumption** — The single assumption your plan depends on that you haven't validated
- **Revised plan** — Concrete changes mapped to specific failure modes
- **Pre-launch checklist** — 3-5 things to verify before you ship/commit

### Step 5 — Deliver

Output the full report. Use structured markdown with these sections:

```
# Pre-Mortem: [Plan Name]

## Summary
One-paragraph overview of the plan and the pre-mortem's key finding.

## Failure Modes

### 1. [Failure Mode Name]
- **Narrative:** [How it plays out over 6 months]
- **Hidden assumption:** [The belief that makes this failure possible]
- **Early warning signs:** [What to watch for]
- **Prevention:** [What would stop it]

### 2. [Failure Mode Name]
...

## Synthesis

- **Most likely failure:** ...
- **Most dangerous failure:** ...
- **Biggest hidden assumption:** ...

## Revised Plan

Concrete changes mapped to specific failure modes.

## Pre-Launch Checklist

- [ ] Item 1
- [ ] Item 2
- [ ] Item 3
```

## Real Examples

### Example 1: Creator Partnership

Plan: Partner with another creator on a joint product, 50/50 revenue split, launching in 3 months.

**Failure modes surfaced:**
1. **Effort imbalance** — one partner carries 80% of the work while the other gets pulled into another project. Early warning: >3 unanswered messages in a week.
2. **Audience mismatch** — trust in each creator individually doesn't transfer to the joint product.
3. **Vision drift** — 6 weeks in, partners disagree on what the product should be.
4. **Decision deadlock** — 50/50 means no tiebreaker; hard calls don't get made.
5. **No exit clause** — one partner wants out in 9 months with nothing in writing.

**Biggest hidden assumption:** Equal partnership and equal effort are the same thing.

### Example 2: Product Launch

Plan: Launch a new SaaS feature targeting enterprise customers, $10k/mo, 3-month build.

**Failure modes surfaced:**
1. **Sales cycle mismatch** — assumed 30-day close but enterprise deals take 90 days; runway burns out.
2. **Compliance gap** — enterprise security review uncovers a data residency issue in week 4.
3. **Champion dependency** — one internal sponsor at the first customer leaves the company; deal dies.
4. **Pricing anchoring** — beta pricing at $5k locks in customers who never upgrade to $10k.

## Common Pitfalls

1. **Asking "what could go wrong?" instead of using the pre-mortem frame.** The frame matters: "it's 6 months from now and it failed" unlocks different thinking than "list risks." Always use the time-travel frame.

2. **Vague failure modes.** "The market isn't ready" is useless. "Our target customer's budget cycle closes in Q4 and we're launching in Q2" is actionable. Push for specificity.

3. **Missing the hidden assumption.** The most valuable output is often the single assumption you didn't realize you were making. Spend extra time on this step.

4. **Skipping the parallel investigation.** Running each failure mode through its own deep-dive (even a brief one) surfaces 2-3x more actionable insight than listing them flat.

5. **Skipping the revised plan.** A pre-mortem without mitigations is a horror movie with no resolution. Always produce the revised plan and checklist.

6. **Running a pre-mortem on a decision already made.** The technique works best before commitment. After commitment, it triggers defensiveness rather than insight.

## Verification Checklist

- [ ] Plan clearly stated in 2-3 sentences before starting
- [ ] Failure modes are specific, not generic
- [ ] Each failure mode has a narrative, hidden assumption, early warning signs, and prevention
- [ ] Synthesis includes: most likely failure, most dangerous failure, biggest hidden assumption
- [ ] Revised plan has concrete changes mapped to specific failure modes
- [ ] Pre-launch checklist has 3-5 verifiable items
- [ ] Output is structured markdown ready to save or share
