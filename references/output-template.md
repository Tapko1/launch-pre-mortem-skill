# Output template

Use this structure when the user wants a clean decision memo, not just a conversational answer.

## Short version

```text
Pre-Mortem: <idea / launch>

Verdict: GO | GO WITH GATES | NO-GO YET | KILL / NARROW

Top reasons:
1. ...
2. ...
3. ...

Launch blockers:
- ...
- ...

Best next actions:
1. ...
2. ...
3. ...
```

## Full version

```text
Pre-Mortem: <idea / launch>
Date: YYYY-MM-DD

1. Bet definition
- What is being launched:
- For whom:
- Core promise:
- Success condition:

2. Failure map
- Risk:
  Bucket: Tiger | Paper Tiger | Elephant
  Urgency: launch-blocking | fast-follow | track | --
  Why credible:

- Risk:
  Bucket:
  Urgency:
  Why credible:

3. Launch blockers
- Risk:
  Evidence:
  Fix before launch:
  Cheapest valid mitigation:
  Owner:
  Gate / deadline:

4. Elephants
- Concern:
  Why it is uncomfortable:
  Decision: escalate | accept | reclassify

5. Decision
- Verdict:
- Why:
- Next actions:
```

## Compression rules

If the situation is simple:
- collapse Paper Tigers into one bullet list
- keep only the top 3-5 Tigers
- surface at most 2-3 Elephants

If the situation is messy:
- group risks by market / delivery / operations / economics / trust
- keep launch blockers separate from everything else

## Preferred tone

- direct
- commercially aware
- not theatrical
- not over-cautious
- specific enough that the next move is obvious

## Bad output patterns

Avoid:
- generic PM jargon
- fake balance when the real answer is "don't launch this yet"
- huge undifferentiated lists
- mitigation steps with no owner or no gate
- calling everything a Tiger
