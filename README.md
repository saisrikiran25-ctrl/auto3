# Voice Note → Action Stack

Turn messy voice-note transcripts into a structured action stack: cleaned transcript, summary, action items, ideas, reminders, follow-up draft, and open questions. This package is designed as an **automation-first n8n workflow**, not a standalone app, and it intentionally keeps humans in control of anything ambiguous, sensitive, or externally consequential.[^2][^3]

## What this does

This workflow accepts rough transcript text and returns a structured JSON object that helps turn scattered spoken thoughts into usable next steps. The core pattern is: **clean the transcript, extract useful structure, validate the output, then force human review when risk is non-trivial**. That kind of contract-first workflow documentation makes AI automations easier to share, trust, and maintain.[^3][^2]

### Default outputs

- `cleaned_transcript`
- `summary`
- `action_items`
- `ideas`
- `reminders`
- `follow_up_draft`
- `open_questions`
- `needs_human_review`
- `review_reason`


## What this does not do

This package does **not**:

- transcribe raw audio in v1
- send messages automatically
- create tasks automatically in external tools
- make commitments on your behalf
- remove the need for review on sensitive notes
- provide bundled API keys or hosted infrastructure

The user who imports this workflow is expected to connect their own model provider and credentials in their own n8n environment. n8n supports workflow import/export directly, which makes this packaging approach easy to hand off and reuse.[^4][^5]

## Package contents

This package is designed to include the following files:

- `voice-note-action-stack-spec.md`
- `n8n-workflow.json`
- `prompts.md`
- `human-review-rules.md`
- `customization-checklist.md`
- `test-voice-notes.md`
- `README.md`

Each file has a distinct purpose: the spec defines behavior, prompts control model outputs, review rules handle escalation, test cases verify behavior, and this README explains setup and usage. That mirrors the broader “Prompt README” pattern for keeping AI workflows maintainable.[^2][^3]

## When to use this workflow

Use this workflow when:

- you already have transcript text
- your notes are messy, spoken, or brainstorm-style
- you want a structured first pass, not final truth
- you want to separate tasks from ideas and unresolved questions
- you want a reusable automation package rather than a full product UI

This workflow is especially useful for founder notes, meeting recaps, personal operating notes, and follow-up planning where raw capture is easy but cleanup and action extraction are annoying. Transcript-to-action workflows are a common and practical AI automation pattern because the transcript becomes the stable input that downstream logic can reason over.[^6][^7][^8]

## How it works

The default workflow shape is:

```text
Webhook
  → Normalize Input
  → AI: Cleanup Transcript
  → Parse Cleanup Output
  → AI: Extract Action Stack
  → Parse Action Stack
  → Human Review Override
  → Final Response
  → Respond to Webhook
```

This is built around n8n’s standard webhook-response pattern, where the workflow receives an inbound payload, processes it, and returns structured JSON to the caller.[^5][^4]

## Input contract

### Required input

```json
{
  "transcript_text": "string"
}
```


### Full supported input

```json
{
  "transcript_text": "string (required, min 20 chars, max 8000 chars)",
  "note_context": "string (optional)",
  "user_name": "string (optional)",
  "preferred_tone": "neutral | professional | friendly",
  "source_type": "transcript | voice_note | meeting_recap | brain_dump | other"
}
```


### Known bad inputs

- Empty transcript
- Extremely short transcript with no real meaning
- Transcripts that contain unsupported or unsafe data for your use case
- Notes where the user expects the automation to send messages automatically
- Transcripts so fragmented that even a human would struggle to interpret them

A good workflow README should be explicit about both accepted inputs and known failure-prone inputs, because that reduces misuse and maintenance friction later.[^3][^2]

## Output contract

Expected response format:

```json
{
  "cleaned_transcript": "string",
  "summary": "string",
  "action_items": ["string"],
  "ideas": ["string"],
  "reminders": ["string"],
  "follow_up_draft": "string",
  "open_questions": ["string"],
  "needs_human_review": true,
  "review_reason": "string"
}
```


### Done criteria

A response is considered acceptable only if:

- all expected fields exist
- arrays are valid arrays
- no undefined values leak through
- uncertainty is preserved instead of hidden
- follow-up drafts appear only when context supports them
- risky outputs are flagged for review


## Human review policy

This workflow follows a simple rule:

> **AI organizes. Human decides. Nothing is sent automatically.**

Human review should trigger whenever there is:

- external communication risk
- legal or financial content
- ambiguous dates, prices, or commitments
- fragmented or low-confidence notes
- mixed personal and professional content
- any AI-indicated uncertainty

Human-in-the-loop review is a core pattern in higher-stakes AI workflows because it creates explicit escalation paths instead of relying on model confidence alone.[^9][^10]

## Setup

### 1. Import the workflow

In n8n, create a workflow and import `n8n-workflow.json`. n8n supports importing workflows from file directly through the editor UI.[^4][^5]

### 2. Add credentials

Connect your preferred LLM provider in your n8n instance. This package does not include credentials. The person running the workflow is responsible for using their own provider keys. n8n’s AI and HTTP-based nodes are designed to work with user-supplied credentials in the editor.[^6][^5]

### 3. Paste prompts

Copy the prompts from `prompts.md` into the corresponding AI nodes:

- Cleanup Transcript prompt
- Extract Action Stack prompt


### 4. Review guardrails

Open `human-review-rules.md` and decide whether to change:

- sensitive keywords
- escalation thresholds
- follow-up draft rules
- review policy for external communication


### 5. Customize behavior

Use `customization-checklist.md` to adapt:

- output buckets
- tone
- downstream integrations
- privacy/logging rules
- input restrictions


### 6. Test before real use

Run the examples in `test-voice-notes.md` and verify:

- tasks are extracted correctly
- ideas stay ideas
- uncertainty stays visible
- risky notes trigger review
- schema remains valid across all cases


## Example request

```json
{
  "transcript_text": "I need to follow up with Rohan about the proposal after I check the numbers. Maybe tomorrow, maybe Friday. Also remind me to send the invoice to Ananya once I confirm whether it was 18k or 15k.",
  "note_context": "founder voice note",
  "preferred_tone": "neutral",
  "source_type": "voice_note"
}
```


## Example response

```json
{
  "cleaned_transcript": "I need to follow up with Rohan about the proposal after I check the numbers. Maybe tomorrow, maybe Friday. Also remind me to send the invoice to Ananya once I confirm whether it was 18k or 15k.",
  "summary": "The note involves following up on a proposal and sending an invoice, but both timing and amount still need confirmation.",
  "action_items": [
    "Check the numbers before following up with Rohan.",
    "Send the invoice to Ananya after confirming the amount."
  ],
  "ideas": [],
  "reminders": [
    "Confirm whether the invoice amount is 18k or 15k."
  ],
  "follow_up_draft": "Hi Rohan — I’m reviewing the proposal numbers and will send you an updated follow-up shortly.",
  "open_questions": [
    "Should the follow-up happen tomorrow or Friday?",
    "Is the invoice amount 18k or 15k?"
  ],
  "needs_human_review": true,
  "review_reason": "Contains uncertain pricing and external follow-up."
}
```


## Recommended customization order

Use this order when adapting the package:

1. Read `voice-note-action-stack-spec.md`
2. Review `prompts.md`
3. Review `human-review-rules.md`
4. Fill out `customization-checklist.md`
5. Run `test-voice-notes.md`
6. Only then edit `n8n-workflow.json`

That sequence follows the broader spec-first and prompt-README style of workflow development: define the contract, then test the edge cases, then wire the implementation.[^11][^2]

## Troubleshooting

### The workflow returns malformed JSON

Check the prompt instructions first, then validate your parse logic in the Code nodes. Strict JSON prompts help, but downstream validation is still necessary for production-style automation flows.[^2][^3]

### The model invents tasks or dates

Tighten the extraction prompt and increase review sensitivity. Be more conservative about implied actions and uncertainty handling.[^3]

### Follow-up drafts appear too often

Change the rule so drafts are created only when outreach is explicitly requested, not merely implied.

### Too many notes are being flagged

Relax deterministic review triggers carefully, but only after testing edge cases. Human review is supposed to catch costly mistakes, so reduce it only when you understand the trade-off.[^10][^9]

### Imported workflow does not run

Verify:

- workflow imported correctly
- nodes are connected
- credentials are attached
- webhook is active
- response node is configured properly

n8n’s import/export flow is straightforward, but execution still depends on proper credentials and node configuration in the target instance.[^5][^4]

## Guardrails

This workflow should never:

- auto-send customer/client/vendor messages
- silently convert uncertainty into certainty
- invent money amounts, dates, or owners
- process highly sensitive notes without intentional review policy
- be treated as a source of record without validation


## Maintenance

When the workflow behaves badly in a new way:

1. add the case to `test-voice-notes.md`
2. update the relevant prompt or review rule
3. re-test before changing production behavior

That is one of the core advantages of packaging AI workflows with prompts, tests, and README documentation together instead of leaving the logic buried inside a node graph.[^12][^2][^3]

***

*Voice Note → Action Stack — README v1.0. Transcript in, structured action stack out, human judgment always retained.*
<span style="display:none">[^13][^14][^15][^16][^17][^18][^19]</span>

<div align="center">⁂</div>

[^1]: https://ben3d.ca/blog/crafting-readmes-for-ai

[^2]: https://dev.to/novaelvaris/the-prompt-readme-pattern-make-ai-workflows-maintainable-f6l

[^3]: https://dev.to/novaelvaris/the-prompt-readme-pattern-make-ai-workflows-maintainable-39lb

[^4]: https://docs.n8n.io/courses/level-one/chapter-6/

[^5]: https://docs.n8n.io/workflows/export-import/

[^6]: https://docs.n8n.io/advanced-ai/intro-tutorial/

[^7]: https://www.softr.io/blog/ai-workflow-extract-tasks-transcript

[^8]: https://otter.ai/blog/ai-workflow-automation

[^9]: https://productschool.com/blog/artificial-intelligence/human-in-the-loop-ai

[^10]: https://zapier.com/blog/human-in-the-loop/

[^11]: https://addyosmani.com/blog/ai-coding-workflow/

[^12]: https://debbie.codes/blog/built-agent-skill-readme-wizard

[^13]: https://www.linkedin.com/posts/mark-jones-87738a34_so-i-have-been-working-extensively-with-ai-activity-7406836091317534720-Vb2F

[^14]: https://github.com/banesullivan/README

[^15]: https://www.youtube.com/watch?v=QYchuz6nBR8

[^16]: https://www.linkedin.com/posts/kisalay-srivastava-46b243196_day-3-part-2-%F0%9D%97%9B%F0%9D%97%BC%F0%9D%98%84-%F0%9D%98%81%F0%9D%97%BC-%F0%9D%97%9C%F0%9D%97%BA-activity-7370398983816458240-IdnG

[^17]: https://arxiv.org/html/2504.09798v2

[^18]: https://github.com/kunalsuri/prompt-engineering-templates-public/blob/main/README.md

[^19]: https://www.reddit.com/r/ChatGPTPromptGenius/comments/1iixh89/i_built_an_ai_agent_that_creates_readme_file_for/

