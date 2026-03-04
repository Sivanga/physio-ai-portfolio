# Scenario: Existing Patient Booking
# Description: Existing patient wants to book a follow-up session. Shorter flow than new patient.

## Turn 1

**Patient:**
Hi, I need to book a follow-up appointment please.

**Receptionist Output:**
```json
{
  "turn_number": 1,
  "detected_intent": "booking",
  "urgency": "normal",
  "conversation_state": "collecting_info",
  "collected_data": {
    "full_name": null,
    "phone_number": null,
    "condition_summary": null,
    "preferred_days": null,
    "preferred_times": null,
    "insurance_provider": null,
    "current_appointment": null
  },
  "missing_fields": ["full_name", "preferred_days"],
  "response_to_patient": "Of course! I'd be happy to help you book a Follow-Up Session (£70, 30–45 minutes).\n\nCould I take your name and which days or times would work best for you?",
  "action": "none",
  "require_human_approval": true,
  "internal_notes": "Existing patient follow-up. Need name and preferred days."
}
```

## Turn 2

**Patient:**
It's James Ward. Any time Monday or Wednesday afternoon would work.

**Receptionist Output:**
```json
{
  "turn_number": 2,
  "detected_intent": "booking",
  "urgency": "normal",
  "conversation_state": "confirming",
  "collected_data": {
    "full_name": "James Ward",
    "phone_number": null,
    "condition_summary": null,
    "preferred_days": "Monday, Wednesday",
    "preferred_times": "Afternoon",
    "insurance_provider": null,
    "current_appointment": null
  },
  "missing_fields": [],
  "response_to_patient": "Thank you, James. To confirm:\n\n- Name: James Ward\n- Appointment type: Follow-Up Session\n- Preferred time: Monday or Wednesday afternoon\n\nShall I pass this to the team to book?",
  "action": "none",
  "require_human_approval": true,
  "internal_notes": "All required fields for existing patient collected. Confirming before handoff."
}
```

## Turn 3

**Patient:**
Yes please!

**Receptionist Output:**
```json
{
  "turn_number": 3,
  "detected_intent": "farewell",
  "urgency": "normal",
  "conversation_state": "complete",
  "collected_data": {
    "full_name": "James Ward",
    "phone_number": null,
    "condition_summary": null,
    "preferred_days": "Monday, Wednesday",
    "preferred_times": "Afternoon",
    "insurance_provider": null,
    "current_appointment": null
  },
  "missing_fields": [],
  "response_to_patient": "I've passed your details to the reception team. They'll check availability for Monday or Wednesday afternoon and get back to you to confirm.\n\nThanks, James — speak soon!",
  "action": "handoff_to_human",
  "require_human_approval": true,
  "internal_notes": "Confirmed. Handing off to human team for booking."
}
```
