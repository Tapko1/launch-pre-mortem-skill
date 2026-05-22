---
name: launch-pre-mortem
description: Stress-test a new automation service, AI agent, internal tool, client proposal, launch, migration, or monetization idea before committing serious time or reputation. Use when the user asks whether an idea will fail, what can kill a launch, where the weak points are, whether to proceed, what to fix before selling, or how to identify hidden risks before building or shipping.
---

# Launch Pre-Mortem

Assume the idea was launched, sold, or deployed — and then failed.
Work backward to identify the most likely reasons, separate real risks from noise, and turn the result into a practical go / fix / kill decision.

This skill is for **practical business stress-testing**, not generic PM ceremony.
Prefer concrete failure paths tied to:
- acquisition
- delivery
- onboarding
- retention
- margins
- dependencies
- operational fragility
- trust / reputation risk

## Default use cases

Use this skill for things like:
- a new automation offer before trying to sell it
- an AI bot / agent before handing it to a client
- a workflow before rollout
- a new niche or productized service
- a migration, refactor, or launch with real downside
- a "this sounds good but something feels off" situation

## Core framing

Ask:

> It is 14 days after launch. This failed. What exactly went wrong?

If needed, adapt the frame:
- "30 days after selling"
- "7 days after client handoff"
- "2 weeks after rollout"

Keep the timeframe short enough that failure is concrete, not philosophical.

## Risk buckets

Classify each risk into one of these buckets.

### Tiger
A real, evidence-backed risk with a plausible failure path.

Typical signs:
- depends on something already unstable
- requires behavior the market has not shown
- there is a known execution gap
- there is a clear operational choke point
- one failure can materially damage delivery, trust, or margin

### Paper Tiger
Looks scary, but is weak, low-probability, or not economically important.

Typical signs:
- vague anxiety without evidence
- theoretical edge case
- low-impact downside
- already mitigated enough for current stage

### Elephant
A real but avoided concern.
Usually political, emotional, ownership-related, or reputation-related.

Typical signs:
- everyone feels it, nobody wants to say it plainly
- the business model is weak but the idea is exciting
- the client will expect more than the system can deliver
- the workflow only works if the founder manually saves it
- the economics break once support load appears

If an Elephant is evidence-backed and can seriously damage the outcome, treat it as a Tiger.

## Tiger urgency

For each Tiger, assign one urgency:

- `launch-blocking` — do not launch / sell / promise this until addressed
- `fast-follow` — acceptable to proceed only if fixed immediately after launch
- `track` — monitor, but not worth blocking the move right now

## Workflow

### 1. Define the bet clearly
State in one sentence:
- what is being launched / sold / deployed
- for whom
- what outcome is expected
- what success means in practical terms

If the bet is fuzzy, say so first. A fuzzy bet is already a risk.

### 2. Force concrete failure modes
Generate failure reasons across these lenses:
- **market** — nobody wants it, too narrow, wrong ICP, weak urgency
- **sales** — hard to explain, long sales cycle, no proof, trust barrier
- **delivery** — too custom, fragile implementation, hidden manual work
- **operations** — alerts, maintenance, edge cases, support burden, uptime
- **economics** — bad margin, underpriced setup, expensive support, model/API cost
- **dependencies** — third-party APIs, OCR quality, platform limits, auth issues
- **handoff / adoption** — client cannot use it, onboarding too complex, no owner
- **reputation / risk** — wrong expectations, hallucinations, compliance, data handling
- **founder reality** — requires discipline, follow-up, or sales behavior that probably will not happen consistently

Prefer 1-line failure statements.

### 3. Cluster and normalize
Merge duplicates.
Rewrite vague complaints into operational statements.

Bad:
- "users may not like it"

Better:
- "owner will not trust AI-generated replies without approval flow, so adoption dies in week 1"

### 4. Classify
Assign:
- `Tiger`
- `Paper Tiger`
- `Elephant`

Then assign Tiger urgency.

### 5. Turn risks into decisions
For each `launch-blocking` Tiger, define:
- evidence
- mitigation
- owner
- decision date or gate
- whether the mitigation is cheap, medium, or expensive

If the mitigation cost is too high relative to upside, say that the idea should be narrowed, delayed, or killed.

### 6. Produce a verdict
End with one of these:
- **GO** — risks are real but manageable
- **GO WITH GATES** — proceed only if launch-blocking items are fixed first
- **NO-GO YET** — promising, but not ready
- **KILL / NARROW** — current version is not worth pursuing as framed

Be direct.

## Output format

Always return these sections:

### 1. Bet definition
- idea / launch
- target user
- promise
- success condition

### 2. Failure map
A compact list or table of normalized risks with:
- risk
- bucket
- urgency
- why it is credible

### 3. Launch blockers
Only Tigers with `launch-blocking`.
For each one include:
- what fails
- what evidence supports it
- what to fix before launch
- cheapest valid mitigation

### 4. Elephants
Name the uncomfortable truths plainly.
If none appear, say that explicitly — but only if you really believe it.

### 5. Decision
Return:
- verdict
- top 3 reasons
- next actions in priority order

## Heuristics for Александр-style work

Bias toward business reality over elegant systems.
Ask questions like:
- Can this be sold without a long explanation?
- Can this be onboarded without founder babysitting?
- Is this reusable across multiple clients?
- Will support or exception handling eat the margin?
- Does this depend on brittle OCR, flaky APIs, or one heroic manual operator?
- Is the promised outcome stronger than what the workflow can actually guarantee?
- Is there a smaller wedge that can be sold first?

If the project is technically impressive but commercially weak, say so.
If the launch should be narrowed to one niche, one use case, or one channel, recommend that explicitly.

## Anti-bullshit rules

Do not produce generic risk fluff.
Do not list 20 equal-priority items.
Do not pretend every concern is a launch blocker.
Do not hide behind "it depends" when the likely answer is obvious.
Do not confuse interesting technical work with a good business bet.

## Read more only when needed

- Read `references/failure-patterns.md` when you need sharper examples of common failure modes for automations, agents, and productized services.
- Read `references/output-template.md` when you want a more structured writeup format for delivery to the user or a team.
