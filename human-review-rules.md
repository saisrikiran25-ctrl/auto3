# Voice Note → Action Stack — Human Review Rules

> **Core principle:** **AI organizes. Human decides. Nothing is sent automatically.**
> This automation is designed to reduce the friction of turning rough spoken notes into usable structure. It is **not** designed to autonomously make commitments, send messages, approve decisions, or interpret ambiguous details as fact. Human oversight is a feature, not a fallback.[^4][^5][^1]

***

## 1. Why review exists

Voice notes are messy by nature. People speak in fragments, change direction mid-sentence, correct themselves, hedge, forget names, and mix ideas with decisions. That means even a good AI output can still be wrong in subtle ways that matter in real life. Human-in-the-loop systems are especially valuable in ambiguous, high-impact, or externally facing workflows because they create deliberate checkpoints for verification rather than assuming the model is always safe to trust.[^6][^7][^1]

In this workflow, review is not there because the AI is “bad.” It is there because the **cost of false certainty** can be high:

- a draft email may say too much
- a reminder may become a false promise
- an unclear amount may become an incorrect invoice
- a vague thought may be turned into a task that was never actually intended

***

## 2. Review model

This automation uses **two layers** of review logic:

1. **AI-triggered review**
The model itself can recommend review when it detects uncertainty, sensitive content, or external communication risk.[^2][^3]
2. **Deterministic review override**
Hard-coded rules in the workflow force review for known risky conditions, even if the AI says review is unnecessary. This is a standard pattern in responsible AI workflows because it creates reliable escalation paths for high-stakes cases.[^8][^3][^2]

**Important:** deterministic rules always win.

***

## 3. Deterministic review triggers

These rules should always set:

```json
"needs_human_review": true
```


### Trigger table

| Trigger condition | Why it forces review | Example |
| :-- | :-- | :-- |
| Transcript includes external communication intent | Drafting a message can create real-world consequences | “Reply to Priya and tell her we can do next Tuesday” |
| Transcript mentions money, pricing, invoice, refund, payment, budget | Financial details are easy to misstate and costly to get wrong | “Send the invoice, I think it was 18k or maybe 15k” |
| Transcript mentions contract, legal, terms, agreement, lawyer | Legal or contractual language needs human verification | “We may need to revise the contract terms before sending” |
| Transcript includes dates or deadlines that sound uncertain | AI may convert uncertainty into false precision | “Maybe Friday… or next Monday if the numbers are ready” |
| Transcript is highly fragmented or confusing | Extraction confidence is low | Broken ASR-style transcript with sentence fragments |
| Transcript mixes multiple domains or contexts | The workflow may misclassify personal vs work content | “Pick up groceries, send proposal, ask lawyer about clause 4” |
| Follow-up draft is generated at all for a client/vendor/partner | External drafts should be checked before use | “Email them and say we’re aligned” |
| Transcript includes commitments, promises, or approvals | AI should not finalize commitments from messy notes | “Tell them we can deliver by the 18th” |
| Transcript includes sensitive people data or confidential references | Human judgment needed before routing or saving | “Send the updated salary sheet to…” |
| AI already recommended review | AI uncertainty should be respected | Output says review is needed |

These escalation patterns match broader HITL guidance: high-value, high-risk, and low-confidence outputs should route to humans with clear context instead of being trusted blindly.[^3][^2]

***

## 4. Keyword-based review triggers

The workflow should also use a deterministic keyword screen. This is simple but effective.

### Financial keywords

- `invoice`
- `payment`
- `refund`
- `budget`
- `pricing`
- `quote`
- `cost`
- `amount`
- `18k`
- `15k`


### Legal / contractual keywords

- `contract`
- `agreement`
- `terms`
- `legal`
- `lawyer`
- `clause`
- `nda`
- `liability`


### External communication keywords

- `email them`
- `reply to`
- `follow up with`
- `send this`
- `message them`
- `tell them`
- `share this`


### Time / commitment keywords

- `deadline`
- `tomorrow`
- `friday`
- `next week`
- `deliver by`
- `promise`
- `commit`
- `confirm`


### Ambiguity markers

- `maybe`
- `probably`
- `I think`
- `not sure`
- `need to confirm`
- `might be`
- `possibly`

A good rule of thumb: if a note contains both a **risky keyword** and an **ambiguity marker**, review should almost always trigger.[^2][^3]

***

## 5. AI-triggered review

The prompts should instruct the AI to set `needs_human_review = true` when:

- the note is difficult to interpret
- extracted tasks rely on uncertain assumptions
- a follow-up draft could create external consequences
- any amount, date, or owner is unclear
- the model uses hedging language internally
- the transcript could plausibly be read in more than one way

This follows the common human-in-the-loop pattern of escalating uncertainty rather than hiding it. Low confidence should not be masked by polished output.[^1][^8][^2]

### AI review reason examples

- `Contains uncertain pricing and external follow-up.`
- `Transcript fragmented; commitments may be unclear.`
- `Low-risk internal note; no sensitive commitments.`
- `Contains ambiguous deadline and client-facing message.`

***

## 6. What review means in practice

When a note is flagged for review, the human should:

1. Read the **cleaned transcript** first
2. Compare it against the original raw transcript if needed
3. Check whether:
    - tasks are real tasks
    - reminders are actually reminders
    - ideas were not over-promoted into action items
    - follow-up draft contains any false certainty
4. Fix dates, numbers, names, and owners
5. Only then use the output downstream

This is aligned with best-practice escalation design: the human should receive context-rich handoff material, not just a binary alert.[^3][^1]

***

## 7. Review UX guidance

Even if this workflow is initially backend-only, the output should still support human review clearly.

### Recommended JSON fields

```json
{
  "needs_human_review": true,
  "review_reason": "Contains uncertain pricing and external follow-up."
}
```


### Optional internal metadata

You may also include internal-only fields later, such as:

- `_review_trigger_keywords`
- `_parse_error`
- `_confidence_notes`

These should help debugging and ops review, but should not be shown to end users unless intentionally surfaced.

***

## 8. Safe-to-pass cases

Not every note needs review. The workflow can safely return `needs_human_review = false` when all of the following are true:

- the transcript is clear and internally coherent
- there is no legal, financial, or external communication risk
- no ambiguous deadlines or commitments exist
- the output is internal-only
- no follow-up draft is produced
- the AI is not hedging


### Example safe case

**Input:**
“Tomorrow I need to review the onboarding doc, update the checklist, and remember to ask Dev about the missing screenshots.”

**Likely output:**

- action items: review onboarding doc, update checklist
- reminder: ask Dev about missing screenshots
- no follow-up draft
- no risky content
- `needs_human_review = false`

***

## 9. Examples

### Example 1 — Clear internal note

**Input:**
“I need to update the landing page copy tomorrow and remember to check the CTA text.”

**Expected:**

- Action items extracted cleanly
- No external draft
- `needs_human_review = false`

**Why:**
Low-risk, internal, clear.

***

### Example 2 — External follow-up + uncertain timing

**Input:**
“Follow up with Rohan about the proposal, maybe tomorrow, maybe Friday after I check the numbers.”

**Expected:**

- Action item extracted
- Follow-up draft may be generated
- `needs_human_review = true`

**Why:**
External outreach + uncertain timing.[^2][^3]

***

### Example 3 — Invoice ambiguity

**Input:**
“Send the invoice to Ananya. I think it was 18k, maybe 15k, I need to confirm.”

**Expected:**

- Reminder and action item extracted
- Open question about amount
- `needs_human_review = true`

**Why:**
Financial content + uncertainty.

***

### Example 4 — Messy fragmented brain dump

**Input:**
“Uh okay so tomorrow or maybe next week… the thing with the deck, and tell them maybe yes but not fully yes…”

**Expected:**

- Partial extraction
- Several open questions
- `needs_human_review = true`

**Why:**
Too ambiguous for safe automation.

***

### Example 5 — Mixed personal and work note

**Input:**
“Pick up medicine, send the proposal, remind myself to ask legal about clause 4.”

**Expected:**

- Some tasks extracted
- Review triggered
- `needs_human_review = true`

**Why:**
Mixed-domain content + legal reference.

***

## 10. Implementation notes for n8n

The human review logic should live in a dedicated **Code node** after AI extraction and before the final response. This matches common workflow architecture where AI suggestions are passed through deterministic guardrails before release.[^9][^4]

### Recommended pseudocode

```javascript
const extracted = $('Parse Action Stack').first().json;
const transcript = ($('Normalize Input').first().json.transcript_text || '').toLowerCase();

let needsReview = Boolean(extracted.needs_human_review);
let reasons = [];

const KEYWORDS = [
  'invoice','payment','refund','budget','pricing','contract','agreement',
  'legal','lawyer','email them','reply to','follow up with','send this',
  'deadline','tomorrow','friday','promise','commit','need to confirm','maybe'
];

const keywordHit = KEYWORDS.some(k => transcript.includes(k));

if (keywordHit) {
  needsReview = true;
  reasons.push('Sensitive or ambiguous keyword detected');
}

if ((extracted.follow_up_draft || '').trim()) {
  needsReview = true;
  reasons.push('External follow-up draft generated');
}

if ((extracted.open_questions || []).length > 0) {
  needsReview = true;
  reasons.push('Open questions remain unresolved');
}

return [{
  json: {
    ...extracted,
    needs_human_review: needsReview,
    review_reason: reasons.length ? reasons.join('; ') : (extracted.review_reason || 'Low-risk internal note')
  }
}];
```


***

## 11. Operating principle

The safest mindset for this automation is:

> **If the output could cause embarrassment, confusion, money loss, or a false commitment when wrong, review it.**

That principle is fully consistent with modern HITL guidance: high-stakes or uncertain outputs should escalate early, with context, instead of pretending the model knows more than it does.[^8][^1][^3]

***

*Voice Note → Action Stack — Human review rules v1.0. Conservative by default. Escalate uncertainty. Never auto-send.*
<span style="display:none">[^10]</span>

<div align="center">⁂</div>

[^1]: https://witness.ai/blog/human-in-the-loop-ai/

[^2]: https://www.unitary.ai/articles/how-to-blend-ai-and-human-workers-for-scalable-customer-operations-intelligent-escalation-paths

[^3]: https://www.partnerhero.com/blog/ai-escalation-management

[^4]: https://zapier.com/blog/human-in-the-loop/

[^5]: https://resources.activepieces.com/glossary/human-in-the-loop-ai

[^6]: https://hgs.com/blog/augmenting-smart-workflows-with-human-in-the-loop-ai/

[^7]: https://www.straive.com/blogs/how-businesses-are-using-generative-ai-to-automate-workflows/

[^8]: https://productschool.com/blog/artificial-intelligence/human-in-the-loop-ai

[^9]: https://www.xcubelabs.com/blog/understanding-generative-ai-workflow-for-business-automation/

[^10]: https://www.linkedin.com/pulse/what-role-does-human-in-the-loop-play-generative-ai-rajni-singh-ynnrc

