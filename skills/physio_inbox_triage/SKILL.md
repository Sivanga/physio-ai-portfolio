# Skill: physio-inbox-triage

## Purpose
Triage inbound emails for a physiotherapy clinic:
- classify the email
- extract key fields
- detect red flags
- draft a safe reply
- return STRICT JSON only

## When to use
Use when the user pastes an inbound email or asks to triage/classify/draft a reply for clinic messages.

## Inputs
- Raw email text (subject + body)

## Output (STRICT JSON ONLY)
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

## Policy / Guardrails
- No diagnosis, no treatment plan, no medical claims.
- If red-flag symptoms appear, set:
  category="urgent", urgency_level="urgent", require_human_review=true
  and advise urgent medical care (NHS 111 / A&E).
- If missing key info, ask max 3 short questions inside suggested_reply.

## Clinic Knowledge
Use /knowledge/clinic_info.md for:
- prices
- opening hours
- booking method
- cancellation policy
Use /knowledge/tone_guide.md for writing style
Use /knowledge/red_flags.md for escalation

## Triage Rules
- If multiple intents appear, choose the category that requires fastest action:
  urgent > complaint > reschedule/cancellation > insurance/invoice > new_patient > pricing > clinical_question