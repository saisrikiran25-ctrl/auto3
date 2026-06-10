# Voice Note → Action Stack — Complete MVP Blueprint

> **Build Status:** 80–90% complete. See Section 12 for what you finish manually.

***

## 1. PRODUCT BRIEF

**Product Name:** Voice Note → Action Stack

**One-Line Positioning:**
AI-powered workflow that turns messy spoken thoughts or rough transcripts into structured action items, ideas, reminders, follow-up drafts, and open questions — while keeping humans in control of what actually gets used.[^4][^5]

**Target Users:**

- Solo founders capturing ideas on the go
- Operators and managers who think out loud in voice notes
- Freelancers and consultants who leave themselves messy follow-up memos
- Anyone whose best ideas arrive faster by speaking than typing[^6][^7]

**Problem Statement:**
Voice notes are fast to capture but painful to operationalize. People record a useful thought, recap, or plan in 60 seconds, then leave it buried in a memo app, partial transcript, or random document. The friction isn’t capture — it’s turning unstructured spoken content into clear next actions before it gets forgotten.[^7][^8][^4]

**Core Use Case:**
Paste a rough transcript or note text → get a cleaned summary plus structured buckets: action items, ideas, reminders, follow-up draft, and open questions — reviewed by a human before anything is forwarded or trusted.[^5][^8]

**MVP Scope:**

- Automation-first package, not a full app
- Input: transcript text or note text via webhook
- Output: cleaned transcript, summary, tasks, ideas, reminders, follow-up draft, open questions, human-review flag
- Backend: n8n webhook workflow calling an LLM via HTTP
- No frontend required for v1
- No auth, no database, no automatic sending to email/Slack/Notion
- No audio transcription required in v1; transcript-first keeps scope tight[^9][^10][^11]

**Non-Goals for v1:**

- Direct audio upload and speech-to-text inside the workflow
- Automatic creation of tasks in external tools
- Automatic sending of drafted follow-up messages
- Team collaboration or approvals dashboard
- Long-term search or archive UI
- Multi-language optimization
- Advanced deadline extraction with calendar sync

**Future Enhancements (v2+):**

- Audio upload + transcription step before cleanup
- One-click send to Notion / Google Sheets / Slack / email draft
- Calendar event extraction
- Confidence scoring per extracted item
- Personal vs work mode
- Topic clustering across multiple voice notes
- Weekly reflection digest from several notes[^8][^12]

***

## 2. UX FLOW

### State Machine

Even though this is an automation package, it still helps to define the logical state flow as if a thin input/output UI were calling it.

```text
LANDING STATE
  └─ User or system sends transcript text to webhook
  └─ Empty payload is rejected with clear validation error

INPUT STATE
  └─ Required field: transcript_text
  └─ Optional fields: note_context, user_name, preferred_tone, source_type
  └─ Validation runs before AI steps

LOADING STATE
  └─ Input normalized
  └─ Transcript cleaned
  └─ Action stack extracted
  └─ Human review rules applied
  └─ 30-second timeout safety net

SUCCESS STATE
  └─ Returns structured JSON:
       cleaned_transcript
       summary
       action_items[]
       ideas[]
       reminders[]
       follow_up_draft
       open_questions[]
       needs_human_review
       review_reason

ERROR STATE
  └─ Clear, human-readable error response
  └─ Safe fallback object returned where possible
  └─ No partial undefined fields leaked downstream

HUMAN REVIEW STATE (subset of SUCCESS)
  └─ Triggered for sensitive or uncertain notes
  └─ Output still returned in full
  └─ Marked as draft / review-required, not final truth

RETRY BEHAVIOR
  └─ Caller can re-send same payload
  └─ Workflow remains deterministic where possible
  └─ Safe fallback used on malformed AI output
```


### Logical User Journey

1. User speaks a messy voice note elsewhere and gets a transcript, or pastes rough note text.
2. Webhook receives the text.
3. Workflow cleans filler, repetition, and transcription mess without changing intent.
4. Workflow extracts usable outputs into separate buckets.
5. Deterministic review rules flag anything risky, ambiguous, or externally sensitive.
6. Caller receives one clean JSON object ready to display, log, or route onward.[^13][^5][^8]

***

## 3. AUTOMATION SPEC

### Input Fields

| Field | Type | Required | Notes |
| :-- | :-- | :-- | :-- |
| `transcript_text` | string | Yes | Min 20 chars, max 8000 chars |
| `note_context` | string | No | e.g. “post-meeting recap”, “founder brain dump”, “client follow-up” |
| `user_name` | string | No | Used only for contextual drafting if needed |
| `preferred_tone` | string | No | `neutral`, `professional`, `friendly`; defaults to `neutral` |
| `source_type` | string | No | `transcript`, `voice_note`, `meeting_recap`, `brain_dump`, `other` |

### Output Structure

| Field | Type | Notes |
| :-- | :-- | :-- |
| `cleaned_transcript` | string | Clear cleaned version of the original note |
| `summary` | string | Short plain-English recap |
| `action_items` | array of strings | Concrete tasks |
| `ideas` | array of strings | Non-urgent thoughts worth saving |
| `reminders` | array of strings | Things to revisit / remember |
| `follow_up_draft` | string | Optional draft message or email |
| `open_questions` | array of strings | Unresolved decisions or missing info |
| `needs_human_review` | boolean | Review flag |
| `review_reason` | string | Why review is required or not |

### Output Philosophy

This system is not trying to be omniscient. Its job is to transform a rough spoken note into a **useful first pass**. Humans still decide:

- whether extracted tasks are real tasks
- whether ideas are worth keeping
- whether a follow-up draft should ever be sent
- whether ambiguous dates or commitments are accurate

***

## 4. API / WEBHOOK CONTRACT

### Request Body

```json
{
  "transcript_text": "string (required, min 20 chars, max 8000 chars)",
  "note_context": "string (optional, max 200 chars)",
  "user_name": "string (optional, max 100 chars)",
  "preferred_tone": "neutral | professional | friendly",
  "source_type": "transcript | voice_note | meeting_recap | brain_dump | other"
}
```


### Response Body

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


### Validation Rules (Backend)

| Field | Rule | Behavior on Fail |
| :-- | :-- | :-- |
| `transcript_text` | Required, non-empty, min 20 chars | Return 400 with clear error |
| `preferred_tone` | Must match allowed enum | Default to `neutral` |
| `source_type` | Must match allowed enum | Default to `other` |
| `action_items` | Must be an array | Default to empty array |
| `ideas` | Must be an array | Default to empty array |
| `reminders` | Must be an array | Default to empty array |
| `open_questions` | Must be an array | Default to empty array |
| `needs_human_review` | Must be boolean | Default to `true` |

### Fallback Defaults

If AI parsing fails or output is malformed:

```json
{
  "cleaned_transcript": "Original note preserved. Cleanup unavailable.",
  "summary": "Could not structure this note automatically. Please review manually.",
  "action_items": [],
  "ideas": [],
  "reminders": [],
  "follow_up_draft": "",
  "open_questions": [],
  "needs_human_review": true,
  "review_reason": "AI output was unavailable or invalid."
}
```


***

## 5. N8N WORKFLOW BLUEPRINT

> **File:** `n8n-workflow.json` — importable directly into n8n.
> Build this only after prompts and review logic are finalized.[^10][^9]

### Node-by-Node Specification

#### Node 1: Webhook

| Property | Value |
| :-- | :-- |
| **Name** | Webhook |
| **Type** | `n8n-nodes-base.webhook` |
| **Purpose** | Receives transcript payload |
| **HTTP Method** | POST |
| **Path** | `voice-note-action-stack` |
| **Response Mode** | `responseNode` |
| **CORS** | Allow all during setup; restrict later |

**Input fields available downstream**

```text
$json.transcript_text
$json.note_context
$json.user_name
$json.preferred_tone
$json.source_type
```


#### Node 2: Normalize Input

| Property | Value |
| :-- | :-- |
| **Name** | Normalize Input |
| **Type** | `n8n-nodes-base.set` or `code` |
| **Purpose** | Trim text, enforce defaults, validate enums |

**Normalization logic**

```javascript
transcript_text = trim required field
note_context = trim optional field or ""
user_name = trim optional field or ""
preferred_tone = allowed enum or "neutral"
source_type = allowed enum or "other"
invalid_input = transcript_text.length < 20
```


#### Node 3: AI Cleanup Transcript

| Property | Value |
| :-- | :-- |
| **Name** | AI: Cleanup Transcript |
| **Type** | `n8n-nodes-base.httpRequest` |
| **Purpose** | Convert rough speech/transcript into clean readable text |
| **Method** | POST |
| **URL** | User-supplied LLM endpoint, e.g. OpenRouter |
| **Auth** | User-provided credential |

**Goal:** remove filler, transcription noise, repetition, and broken phrasing while preserving intent.[^12][^8]

#### Node 4: Parse Cleanup Output

| Property | Value |
| :-- | :-- |
| **Name** | Parse Cleanup Output |
| **Type** | `n8n-nodes-base.code` |
| **Purpose** | Safely parse cleaned transcript response |

**Fallback behavior**

- If malformed, preserve original transcript
- Mark `_parse_error`
- Continue workflow instead of hard failing


#### Node 5: AI Extract Action Stack

| Property | Value |
| :-- | :-- |
| **Name** | AI: Extract Action Stack |
| **Type** | `n8n-nodes-base.httpRequest` |
| **Purpose** | Extract summary, tasks, ideas, reminders, draft, questions |
| **Method** | POST |
| **URL** | Same or separate LLM endpoint |
| **Auth** | User-provided credential |

**Expected JSON fields**

- `summary`
- `action_items`
- `ideas`
- `reminders`
- `follow_up_draft`
- `open_questions`
- `needs_human_review`


#### Node 6: Parse Action Stack

| Property | Value |
| :-- | :-- |
| **Name** | Parse Action Stack |
| **Type** | `n8n-nodes-base.code` |
| **Purpose** | Validate arrays, strings, booleans, apply safe defaults |

**Key validation**

- arrays must really be arrays
- strings trimmed
- missing values defaulted
- no undefined values propagated


#### Node 7: Human Review Override

| Property | Value |
| :-- | :-- |
| **Name** | Human Review Override |
| **Type** | `n8n-nodes-base.code` |
| **Purpose** | Apply deterministic review rules on top of AI output |

**Examples of override triggers**

- transcript contains legal/financial commitments
- transcript includes “send this”, “promise”, “invoice”, “refund”, “contract”
- note contains unclear dates/deadlines
- note mixes personal and professional sensitive content
- transcript appears highly ambiguous or fragmented[^14]


#### Node 8: Final Response

| Property | Value |
| :-- | :-- |
| **Name** | Final Response |
| **Type** | `n8n-nodes-base.code` |
| **Purpose** | Assemble clean final JSON object |

#### Node 9: Respond to Webhook

| Property | Value |
| :-- | :-- |
| **Name** | Respond to Webhook |
| **Type** | `n8n-nodes-base.respondToWebhook` |
| **Purpose** | Return structured JSON to caller |
| **Response Code** | 200 |
| **Response Mode** | `lastNode` |

### Connection Map

```text
Webhook
  └─→ Normalize Input
        └─→ AI: Cleanup Transcript
              └─→ Parse Cleanup Output
                    └─→ AI: Extract Action Stack
                          └─→ Parse Action Stack
                                └─→ Human Review Override
                                      └─→ Final Response
                                            └─→ Respond to Webhook
```

This is the canonical webhook → processing → response pattern recommended by n8n’s Webhook and Respond to Webhook flow.[^15][^9][^10]

***

## 6. AI PROMPTS (HIGH LEVEL)

> Full copy-paste prompts will live in `prompts.md`.

### Prompt A: Cleanup Transcript

Purpose:

- clean spoken text without changing meaning
- remove filler words, repetition, obvious ASR noise
- preserve decisions, commitments, and names if present


### Prompt B: Extract Action Stack

Purpose:

- classify cleaned text into:
    - summary
    - action items
    - ideas
    - reminders
    - follow-up draft
    - open questions
- return strict JSON only
- be conservative when uncertain
- recommend human review for external-facing or risky content

***

## 7. HUMAN-IN-THE-LOOP RULES

### Core Principle

> **AI organizes. Human decides. Nothing is sent automatically.**

This system is a structuring and drafting tool, not an autonomous assistant. Human review is especially important when a note contains commitments, deadlines, external communication, money, or legal language.[^14]

### Deterministic Review Triggers

These always force `needs_human_review = true`:


| Trigger Condition | Reason |
| :-- | :-- |
| Transcript contains “send this”, “reply to”, “email them”, “follow up with” | External communication risk |
| Contains “invoice”, “payment”, “refund”, “budget”, “pricing” | Financial sensitivity |
| Contains “contract”, “legal”, “lawyer”, “terms”, “agreement” | Legal sensitivity |
| Contains explicit deadlines or dates that sound uncertain | Risk of false commitments |
| Transcript is highly fragmented or very short | Low extraction confidence |
| Mixed personal + work sensitive content | Needs judgment before routing |
| AI already recommends review | AI uncertainty respected |

### Review UX Intent

Even without a frontend, the returned JSON should make clear:

- this is draft output
- this may need a human pass
- review reason should be readable, not cryptic

***

## 8. ERROR HANDLING + FALLBACK LOGIC

### Backend Failure Cases

| Error Type | Handling |
| :-- | :-- |
| Missing transcript | 400 error |
| AI cleanup failure | Preserve original transcript; continue |
| AI extraction failure | Return empty structured buckets + review required |
| JSON parse error | Catch in Code node; never leak malformed response |
| Empty/null AI response | Safe fallback object |
| Partial success | Return what exists; force review |

### Error Response Envelope

```json
{
  "error": true,
  "message": "Human-readable error description",
  "fallback": {
    "cleaned_transcript": "Original note preserved. Cleanup unavailable.",
    "summary": "Could not structure this note automatically. Please review manually.",
    "action_items": [],
    "ideas": [],
    "reminders": [],
    "follow_up_draft": "",
    "open_questions": [],
    "needs_human_review": true,
    "review_reason": "AI output was unavailable or invalid."
  }
}
```


### Principle

The workflow should fail **softly** whenever possible. If cleanup fails, extraction can still attempt to use original text. If extraction fails, the user should still receive a usable fallback instead of a broken response.[^2]

***

## 9. TEST DATA

> Full test suite will live in `test-voice-notes.md`.

Suggested test categories:

- Founder brain dump with multiple tasks
- Post-meeting follow-up note
- Client note with possible external email draft
- Personal reminder note
- Mixed work/personal transcript
- Very messy filler-heavy transcript
- Very short vague note
- Financially sensitive note
- Deadline-heavy note
- Legal-ish language edge case

The test set should check:

- correct extraction buckets
- no hallucinated tasks
- review flag behavior
- safe fallbacks on ambiguity

***

## 10. QA CHECKLIST

### Input Validation

- [ ] Empty transcript rejected
- [ ] Very short transcript rejected or flagged
- [ ] Invalid tone defaults to `neutral`
- [ ] Invalid source type defaults to `other`


### Cleanup Step

- [ ] Filler is reduced but meaning is preserved
- [ ] Names, dates, and commitments are not erased
- [ ] Original note can still be reconstructed conceptually


### Extraction Quality

- [ ] Clear tasks become `action_items`
- [ ] Loose thoughts become `ideas`
- [ ] Time-based things become `reminders`
- [ ] Questions remain in `open_questions`
- [ ] Follow-up draft appears only when appropriate


### Human Review

- [ ] Financial note triggers review
- [ ] Legal-ish note triggers review
- [ ] External message drafting triggers review
- [ ] Ambiguous note triggers review
- [ ] Safe internal-only note may pass without review


### JSON Schema

- [ ] Arrays are arrays
- [ ] Strings are strings
- [ ] `needs_human_review` is boolean
- [ ] No `undefined` values anywhere
- [ ] Fallback object is always valid JSON


### Workflow Reliability

- [ ] Webhook responds through Respond to Webhook
- [ ] Timeout does not hang caller forever
- [ ] Parse failures do not crash whole workflow
- [ ] Wrong/missing credentials produce understandable errors

***

## 11. WHAT YOU STILL NEED TO DO MANUALLY

> ⚠️ Everything above defines the package. The steps below are what the end user still needs to configure in their own n8n instance.

### STEP 1: Set Up n8n

- Create an n8n Cloud account or self-host n8n.[^9]


### STEP 2: Import the Workflow

- Import `n8n-workflow.json` into n8n.[^15][^9]


### STEP 3: Add Your AI Credentials

- Create credentials for the LLM provider the user wants to use.
- Attach those credentials to the HTTP Request nodes.
- No provider key is bundled in this package by design.


### STEP 4: Paste the Prompts

- Copy the Cleanup Transcript prompt into the first AI node.
- Copy the Extract Action Stack prompt into the second AI node.


### STEP 5: Get the Webhook URL

- Use the Production URL from the Webhook node once activated.[^15]


### STEP 6: Run Test Payloads

- Use examples from `test-voice-notes.md`
- Confirm cleanup quality, bucket extraction, and review flags


### STEP 7: Customize for Your Use Case

- Edit review keywords
- Change action bucket names if needed
- Adjust follow-up draft tone
- Add optional downstream integrations later


### FINAL CHECKLIST

```text
□ n8n instance ready
□ Workflow imported
□ AI credentials connected
□ Cleanup prompt pasted
□ Extraction prompt pasted
□ Webhook URL tested
□ 5+ sample transcripts tested
□ Human review logic verified
□ Fallback behavior verified
□ Optional customizations applied
```


***

## 12. PACKAGE FILE MAP

This blueprint assumes the final package contains:

- `voice-note-action-stack-spec.md`
- `n8n-workflow.json`
- `prompts.md`
- `human-review-rules.md`
- `customization-checklist.md`
- `test-voice-notes.md`
- `README.md`

***

*Voice Note → Action Stack v1.0 MVP — AI organizes · Human decides · Never auto-send.*

<div align="center">⁂</div>

[^1]: support-reply-copilot-spec.md

[^2]: https://dev.to/novaelvaris/the-prompt-readme-pattern-make-ai-workflows-maintainable-f6l

[^3]: https://github.blog/ai-and-ml/generative-ai/spec-driven-development-using-markdown-as-a-programming-language-when-building-with-ai/

[^4]: https://www.kimklassen.com/blog/voice-note-idea-workflow

[^5]: https://www.sky-scribe.com/en/blog/audio-notes-to-action-items-fast-transcription-workflows

[^6]: https://www.linkedin.com/posts/melaniemarieboyer_aitips-melaniedoesai-voicefirst-activity-7391532654078369792-70wz

[^7]: https://www.androidpolice.com/this-is-the-one-unconventional-note-taking-workflow-i-rely-on-to-organize-my-scattered-brain/

[^8]: https://www.sluqe.com/blogs/ai-voice-note-taking-complete-guide

[^9]: https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.webhook/

[^10]: https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.respondtowebhook/

[^11]: https://docs.n8n.io/integrations/builtin/cluster-nodes/sub-nodes/n8n-nodes-langchain.outputparserstructured/

[^12]: https://thomasjfrank.com/how-to-transcribe-audio-to-text-with-chatgpt-and-notion/

[^13]: https://www.taskade.com/blog/how-to-write-meeting-minutes

[^14]: https://www.reddit.com/r/n8n/comments/1tmxgry/how_are_you_handling_humanintheloop_steps_in/

[^15]: https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.webhook/workflow-development/

