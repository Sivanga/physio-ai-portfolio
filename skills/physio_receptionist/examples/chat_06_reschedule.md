# Scenario: Reschedule Appointment
# Description: Patient wants to move an existing appointment to a different day.

## Turn 1

**Patient:**
Hi, I need to reschedule my appointment on Friday at 2pm.

**Receptionist Output:**
```json
{
  "turn_number": 1,
  "detected_intent": "reschedule",
  "urgency": "normal",
  "conversation_state": "collecting_info",
  "collected_data": {
    "full_name": null,
    "phone_number": null,
    "condition_summary": null,
    "preferred_days": null,
    "preferred_times": null,
    "insurance_provider": null,
    "current_appointment": "Friday at 2pm"
  },
  "missing_fields": ["full_name", "preferred_days"],
  "response_to_patient": "No problem at all. Could I take your name and let me know which day or time you'd prefer instead?",
  "action": "none",
  "require_human_approval": true,
  "internal_notes": "Reschedule request. Current appointment captured. Need name and new preferred time."
}
```

## Turn 2

**Patient:**
It's Lucy Chen. Could I move it to next Monday morning?

**Receptionist Output:**
```json
{
  "turn_number": 2,
  "detected_intent": "reschedule",
  "urgency": "normal",
  "conversation_state": "confirming",
  "collected_data": {
    "full_name": "Lucy Chen",
    "phone_number": null,
    "condition_summary": null,
    "preferred_days": "Next Monday",
    "preferred_times": "Morning",
    "insurance_provider": null,
    "current_appointment": "Friday at 2pm"
  },
  "missing_fields": [],
  "response_to_patient": "Thank you, Lucy. To confirm:\n\n- Current appointment: Friday at 2:00 PM\n- Requested change: Next Monday morning\n\nI'll pass this to the reception team and they'll confirm the new time with you. Is there anything else I can help with?",
  "action": "handoff_to_human",
  "require_human_approval": true,
  "internal_notes": "All reschedule fields collected. Handing off to human team."
}
```
