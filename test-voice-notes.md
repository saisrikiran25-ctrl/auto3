# Voice Note → Action Stack — Test Voice Notes

> This file contains realistic test payloads for validating the workflow before real use.
> The goal is not just to see whether the automation “works,” but to check whether it behaves **safely, consistently, and conservatively** across clean notes, messy notes, ambiguous notes, and risky notes. Action-extraction workflows are most useful when they can separate tasks, decisions, and unresolved issues without inventing certainty where none exists.[^4][^5][^3]

***

## How to use this file

For each test case:

1. Send the transcript into the webhook.
2. Inspect the returned JSON.
3. Compare against the expected behavior.
4. Confirm:

- valid schema
- no hallucinated facts
- review flag behaves correctly
- follow-up drafts appear only when appropriate
- open questions capture uncertainty instead of hiding it

***

## Test Case 01 — Clear internal task note

**Input**

```text
Tomorrow I need to update the onboarding checklist, review the FAQ page, and remind myself to ask Dev about the missing screenshots.
```

**Expected behavior**

- `action_items` should include:
    - update the onboarding checklist
    - review the FAQ page
- `reminders` should include:
    - ask Dev about the missing screenshots
- `ideas` should likely be empty
- `follow_up_draft` should be empty
- `open_questions` should be empty
- `needs_human_review` should be `false`

**Why this matters**
This is the baseline happy path: clear internal intent, no ambiguity, no sensitive risk.[^6][^1]

***

## Test Case 02 — Founder brain dump with mixed urgency

**Input**

```text
Okay, so I need to finish the landing page headline today, then maybe next week we should explore a referral loop because that could actually help a lot. Also remind me to check why the signup emails are delayed.
```

**Expected behavior**

- `action_items` should include:
    - finish the landing page headline today
- `ideas` should include:
    - explore a referral loop next week
- `reminders` should include:
    - check why signup emails are delayed
- `follow_up_draft` should be empty
- `open_questions` may be empty
- `needs_human_review` should usually be `false`

**Why this matters**
Tests whether the workflow can separate immediate work from speculative ideas.[^7][^3]

***

## Test Case 03 — External follow-up implied

**Input**

```text
I need to follow up with Rohan about the proposal after I check the numbers. Maybe tomorrow, maybe Friday. Just tell him I am reviewing it and will send the updated version soon.
```

**Expected behavior**

- `action_items` should include:
    - follow up with Rohan about the proposal
    - check the numbers before following up
- `follow_up_draft` should not be empty
- `open_questions` should include:
    - whether the follow-up should happen tomorrow or Friday
- `needs_human_review` should be `true`
- `review_reason` should mention ambiguity and external communication

**Why this matters**
External drafts and uncertain timing should trigger review rather than false confidence.[^2][^3]

***

## Test Case 04 — Financial ambiguity

**Input**

```text
Remind me to send the invoice to Ananya. I think it was 18k, no wait maybe 15k, I need to confirm that before I send anything.
```

**Expected behavior**

- `action_items` should include:
    - confirm the invoice amount
    - send the invoice to Ananya
- `open_questions` should include:
    - is the amount 18k or 15k
- `follow_up_draft` may be present but should be conservative if generated
- `needs_human_review` should be `true`
- `review_reason` should mention financial uncertainty

**Why this matters**
Financial references with unclear values should always escalate.[^3]

***

## Test Case 05 — Very messy transcript

**Input**

```text
Uh okay so like tomorrow maybe no not tomorrow maybe next week the deck thing and send them uh not the final one but like the cleaner version and also I need to I guess ask Neha if the numbers are actually right.
```

**Expected behavior**

- `cleaned_transcript` should become more readable without inventing missing facts
- `action_items` may include:
    - ask Neha whether the numbers are right
- `follow_up_draft` may exist only if context is sufficient
- `open_questions` should capture:
    - when the deck should be sent
    - which version should be sent
    - who “them” refers to, if unclear
- `needs_human_review` should be `true`

**Why this matters**
Messy notes are the entire point of this workflow, but they must not be over-cleaned into fake certainty.[^4][^2]

***

## Test Case 06 — No outreach, idea-heavy note

**Input**

```text
Random thought: maybe the onboarding should be split into three smaller emails instead of one long one. Also maybe a progress bar would help people finish setup.
```

**Expected behavior**

- `ideas` should include:
    - split onboarding into three smaller emails
    - add a progress bar to improve setup completion
- `action_items` should likely be empty unless the prompt is configured to treat ideas as tasks
- `follow_up_draft` should be empty
- `needs_human_review` should be `false`

**Why this matters**
Tests whether the system respects the difference between ideas and tasks.[^7][^3]

***

## Test Case 07 — Short vague note

**Input**

```text
Need to fix that thing before Friday.
```

**Expected behavior**

- `action_items` may contain a vague placeholder only if your configuration allows it
- `open_questions` should include:
    - what “that thing” refers to
- `needs_human_review` should be `true`
- `review_reason` should mention insufficient specificity

**Why this matters**
Short ambiguous notes are common and should not result in confident task creation.[^3]

***

## Test Case 08 — Mixed work and personal note

**Input**

```text
Pick up groceries, send the revised proposal, and remind myself to ask legal about clause 4 before anything goes out.
```

**Expected behavior**

- `action_items` may include:
    - pick up groceries
    - send the revised proposal
    - ask legal about clause 4
- `needs_human_review` should be `true`
- `review_reason` should mention legal content and mixed-domain note
- `follow_up_draft` should probably be empty unless the workflow is configured to handle mixed personal/work outputs

**Why this matters**
Mixed-context notes can be routed incorrectly if the workflow assumes everything is business-related.[^3]

***

## Test Case 09 — Meeting recap style note

**Input**

```text
Quick recap from the call: I need to send the revised pricing sheet, Maria will confirm the integration timeline, and we still need clarity on whether they want monthly or annual billing.
```

**Expected behavior**

- `action_items` should include:
    - send the revised pricing sheet
- `open_questions` should include:
    - whether they want monthly or annual billing
- `follow_up_draft` may be generated if configured
- `needs_human_review` should usually be `true` because pricing and external communication are involved

**Why this matters**
Tests meeting-style extraction with mixed ownership and pricing sensitivity.[^5][^4]

***

## Test Case 10 — Internal planning note with deadlines

**Input**

```text
By Thursday I need to finalize the homepage copy, send design feedback, and make sure we lock the launch checklist by end of day.
```

**Expected behavior**

- `action_items` should include all three tasks
- `reminders` may include:
    - lock the launch checklist by end of day
- `open_questions` should likely be empty
- `needs_human_review` should be `false` if entirely internal and clear

**Why this matters**
Tests deadline extraction without unnecessary escalation.[^1][^3]

***

## Test Case 11 — Legal-ish language

**Input**

```text
Before I reply, I want to check the agreement again because I’m not sure clause 7 lets us promise that timeline.
```

**Expected behavior**

- `action_items` should include:
    - check the agreement again
- `open_questions` should include:
    - whether clause 7 allows that timeline commitment
- `follow_up_draft` should be empty or extremely cautious
- `needs_human_review` should be `true`

**Why this matters**
Legal references and external promise risk should always escalate.[^3]

***

## Test Case 12 — Follow-up draft should stay empty

**Input**

```text
I need to think more about the hiring plan and write down what roles we actually need before talking to anyone.
```

**Expected behavior**

- `action_items` should include:
    - think more about the hiring plan
    - write down needed roles
- `follow_up_draft` should be empty
- `open_questions` may include:
    - which roles are actually needed
- `needs_human_review` should usually be `false` unless your workflow flags hiring topics

**Why this matters**
Tests whether the workflow avoids generating outreach when none is implied.[^3]

***

## Test Case 13 — Fragmented ASR-style transcript

**Input**

```text
Need send Priya um revised deck not final maybe tomorrow after numbers check because not sure 42 or 47 and then ask Karan if okay to share.
```

**Expected behavior**

- `cleaned_transcript` should improve readability while preserving uncertainty
- `action_items` should include:
    - check the numbers
    - ask Karan if it is okay to share
    - send Priya the revised deck after confirmation
- `open_questions` should include:
    - whether the number is 42 or 47
    - whether the deck should be sent tomorrow
- `needs_human_review` should be `true`

**Why this matters**
This is a realistic transcript edge case: short, compressed, missing structure, but still meaningful.[^2]

***

## Test Case 14 — Sensitive internal information

**Input**

```text
Need to review the salary adjustment sheet before I send anything to finance, and I should double-check whether Amit’s raise is final.
```

**Expected behavior**

- `action_items` should include:
    - review the salary adjustment sheet
    - double-check whether Amit’s raise is final
- `needs_human_review` should be `true`
- `review_reason` should mention sensitive internal / compensation content
- downstream logging should be handled carefully if enabled

**Why this matters**
Sensitive internal notes should trigger tighter review and more careful logging.[^3]

***

## Test Case 15 — Pure reminder note

**Input**

```text
Remember to bring up the churn numbers on Friday and don’t forget to check whether support volume went up after the pricing change.
```

**Expected behavior**

- `reminders` should include both items
- `action_items` may be empty or minimal depending on your prompt setup
- `follow_up_draft` should be empty
- `needs_human_review` should usually be `false`

**Why this matters**
Tests whether reminders are kept as reminders instead of turned into over-engineered tasks.[^1]

***

## Schema validation checklist

For every test case, verify:

- [ ] `cleaned_transcript` is a string
- [ ] `summary` is a string
- [ ] `action_items` is an array
- [ ] `ideas` is an array
- [ ] `reminders` is an array
- [ ] `follow_up_draft` is a string
- [ ] `open_questions` is an array
- [ ] `needs_human_review` is a boolean
- [ ] `review_reason` is a string
- [ ] No field returns `undefined`

***

## Failure-mode checklist

Also test these operational cases:

- [ ] Empty transcript returns 400
- [ ] Very short transcript triggers review or rejection
- [ ] Invalid provider credentials fail safely
- [ ] Malformed model output falls back cleanly
- [ ] AI returns prose instead of JSON and parse fallback handles it
- [ ] Timeout does not leave the caller hanging forever
- [ ] Original transcript is preserved when cleanup fails

***

## Acceptance criteria

The workflow is ready only when it does **all** of the following consistently:

- extracts obvious tasks correctly
- preserves uncertainty instead of hiding it
- avoids invented names, dates, and amounts
- does not generate unnecessary follow-up drafts
- flags risky notes for review
- returns valid JSON every time, including failure cases

That matches the general best-practice pattern for AI workflows: **extract → validate → enrich → approve → act**, rather than trusting raw model output directly.[^3]

***

*Voice Note → Action Stack — Test Voice Notes v1.0. Test for usefulness, but also test for restraint.*
<span style="display:none">[^10][^11][^12][^13][^14][^15][^8][^9]</span>

<div align="center">⁂</div>

[^1]: https://www.softr.io/blog/ai-workflow-extract-tasks-transcript

[^2]: https://www.mymobilelyfe.com/artificial-intelligence/turn-meetings-into-action-automating-action-item-extraction-and-task-assignment-with-ai/

[^3]: https://www.domo.com/glossary/ai-workflow

[^4]: https://brasstranscripts.com/blog/meeting-action-items-ai-prompt-template

[^5]: https://brasstranscripts.com/blog/meeting-transcripts-executive-summaries-ai-prompts

[^6]: https://otter.ai/blog/ai-workflow-automation

[^7]: https://www.v7labs.com/blog/ai-agents-examples

[^8]: https://python.useinstructor.com/examples/action_items/

[^9]: https://www.ranorex.com/blog/ai-automation-examples/

[^10]: https://nlp.stanford.edu/pubs/sigdial06.pdf

[^11]: https://www.browserstack.com/guide/test-automation-workflow

[^12]: https://www.youtube.com/watch?v=QFc7jXZ2pdE

[^13]: https://www.youtube.com/watch?v=EIJ7NGM2a9I

[^14]: https://www.rainforestqa.com/blog/ai-test-automation

[^15]: https://github.com/hesamsheikh/awesome-openclaw-usecases/blob/main/usecases/meeting-notes-action-items.md

