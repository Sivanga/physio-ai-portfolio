# Scenario: Cancellation
# Description: Patient cancels an appointment. Receptionist reminds of cancellation policy.

## Turn 1

**Patient:**
I need to cancel my appointment tomorrow at 10am.

**Receptionist Output:**
```json
{
  "turn_number": 1,
  "detected_intent": "cancellation",
  "urgency": "normal",
  "conversation_state": "collecting_info",
  "collected_data": {
    "full_name": null,
    "phone_number": null,
    "condition_summary": null,
    "preferred_days": null,
    "preferred_times": null,
    "insurance_provider": null,
    "current_appointment": "Tomorrow at 10am"
  },
  "missing_fields": ["full_name"],
  "response_to_patient": "I'm sorry to hear you need to cancel. Could I take your name so I can pass this to the team?\n\nJust to let you know, our cancellation policy requires at least 24 hours' notice. Depending on when your appointment is, a late cancellation fee may apply.",
  "action": "none",
  "require_human_approval": true,
  "internal_notes": "Cancellation for tomorrow — may be within 24-hour window. Reminded patient of policy. Need name."
}
```

## Turn 2

**Patient:**
It's Mark Thompson. I understand about the policy.

**Receptionist Output:**
```json
{
  "turn_number": 2,
  "detected_intent": "cancellation",
  "urgency": "normal",
  "conversation_state": "complete",
  "collected_data": {
    "full_name": "Mark Thompson",
    "phone_number": null,
    "condition_summary": null,
    "preferred_days": null,
    "preferred_times": null,
    "insurance_provider": null,
    "current_appointment": "Tomorrow at 10am"
  },
  "missing_fields": [],
  "response_to_patient": "Thank you, Mark. I've noted your cancellation request for tomorrow at 10:00 AM and passed it to the reception team.\n\nIf you'd like to rebook at a later date, just let us know. We're happy to help.",
  "action": "handoff_to_human",
  "require_human_approval": true,
  "internal_notes": "Cancellation confirmed. Patient acknowledged policy. Handed off to human team to process."
}
```
