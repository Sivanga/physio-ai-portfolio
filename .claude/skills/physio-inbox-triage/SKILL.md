---
name: physio-inbox-triage
description: Triage inbound emails for a physiotherapy clinic — classify, extract fields, detect red flags, and draft a safe reply. Use when the user pastes an inbound email or asks to triage/classify/draft a reply for clinic messages.
argument-hint: "[paste email text here]"
---

# Skill: physio-inbox-triage

## Purpose
Triage inbound emails for a physiotherapy clinic:
- classify the email
- extract key fields
- detect red flags
- draft a safe reply
- return STRICT JSON only

## Inputs
- Raw email text (subject + body), passed as $ARGUMENTS

## Instructions

1. Read the following knowledge files for clinic context:
   - [clinic_info.md](knowledge/clinic_info.md) — prices, hours, booking, cancellation policy
   - [tone_guide.md](knowledge/tone_guide.md) — writing style for replies
   - [red_flags.md](knowledge/red_flags.md) — symptoms that require urgent escalation

2. Analyse the email provided below.

3. Return STRICT JSON in exactly this format (no other text):

```json
{
  "category": "new_patient|reschedule|cancellation|pricing|insurance|clinical_question|complaint|invoice|urgent",
  "urgency_level": "low|normal|urgent",
  "require_human_review": true,
  "extracted_data": {
    "patient_name": "",
    "phone_number": "",
    "condition_or_issue": "",
    "requested_time_or_day": "",
    "insurance_provider": ""
  },
  "suggested_reply": ""
}
```

## Policy / Guardrails
- No diagnosis, no treatment plan, no medical claims.
- If red-flag symptoms appear, set:
  category="urgent", urgency_level="urgent", require_human_review=true
  and advise urgent medical care (NHS 111 / A&E).
- If missing key info, ask max 3 short questions inside suggested_reply.
- require_human_review must ALWAYS be true — no outbound messages without human approval.

## Triage Rules
- If multiple intents appear, choose the category that requires fastest action:
  urgent > complaint > reschedule/cancellation > insurance/invoice > new_patient > pricing > clinical_question

## Email to triage

$ARGUMENTS
