# Failure patterns for automations, AI agents, and productized services

Use these patterns to sharpen a pre-mortem when the initial risks are too vague.
Do not dump all of them into the answer. Pull only the ones that fit.

## 1. No painful enough problem

Typical signs:
- the workflow is clever but optional
- the buyer can live without it
- savings are hard to quantify
- urgency depends on persuasion rather than pain

Useful wording:
- "This solves a mild annoyance, not a budget-worthy problem."
- "The offer depends on education-heavy selling because the pain is not already obvious."

## 2. Too much custom work

Typical signs:
- every client needs special rules, fields, integrations, or exceptions
- setup time grows linearly with each new account
- reusable core is small compared to implementation effort

Useful wording:
- "This is positioned like a product, but behaves like bespoke service delivery."

## 3. Founder-in-the-loop hidden labor

Typical signs:
- manual QA, prompt tweaking, fallback triage, or relationship management is required
- delivery quality depends on one smart operator noticing problems
- the workflow only looks automated from the outside

Useful wording:
- "The system works only while the founder is silently compensating for its gaps."

## 4. Weak onboarding / low adoption

Typical signs:
- users must change habits
- setup asks for too many credentials, files, or steps
- nobody on the client side owns the process
- tool outputs are correct but inconvenient to consume

Useful wording:
- "The workflow may technically work, but it will die during onboarding or week-2 usage."

## 5. Margin collapse

Typical signs:
- support load is underestimated
- model / OCR / API costs scale badly
- pricing was chosen for easy sale, not healthy delivery
- rework and exception handling erase profit

Useful wording:
- "The offer can probably be sold, but not delivered profitably in its current form."

## 6. Fragile dependency chain

Typical signs:
- third-party APIs change often
- auth is brittle
- OCR quality is inconsistent
- browser automation breaks on layout changes
- one external vendor outage stops the service

Useful wording:
- "This system has too many external points of failure for the confidence level being promised."

## 7. Trust gap

Typical signs:
- users cannot verify outputs easily
- the workflow produces high-consequence recommendations
- AI errors are rare but costly
- the promised autonomy is stronger than real autonomy

Useful wording:
- "The system may be useful internally, but the trust model is not yet strong enough for client-facing promises."

## 8. Sales cycle mismatch

Typical signs:
- complex explanation needed for a low-ticket offer
- proof of ROI requires a long pilot
- buyers are conservative and need social proof you do not have yet
- sales effort is too high for expected deal size

Useful wording:
- "The go-to-market motion is too heavy for the current offer size and proof level."

## 9. Compliance / data handling surprise

Typical signs:
- customer data enters AI tools without clear policy
- access scopes are too broad
- logs/transcripts contain sensitive data
- auditability is weak

Useful wording:
- "The operational shortcut is real, but it may become a sales or legal blocker in serious accounts."

## 10. Wrong wedge

Typical signs:
- trying to sell the full platform before the sharpest use case
- broad positioning, weak initial value proposition
- no single outcome is undeniable enough

Useful wording:
- "The idea may work, but not as this wide first offer. It likely needs a narrower wedge."

## Escalation questions

Use these when the pre-mortem still feels soft:
- What fails first in the first 7 days?
- What breaks once 3 clients use it at the same time?
- What part still secretly depends on manual rescue?
- What would make a client ask for a refund?
- What would make you personally avoid selling this next week?
- What are you hoping the client will not notice?
- Which risk is small technically but deadly commercially?
