# Scenario: Mixed Intent — FAQ + Booking
# Description: Patient asks about pricing and wants to book in the same conversation.

## Turn 1

**Patient:**
How much is a first appointment? And can I book one for next week?

**Receptionist Output:**
```json
{
  "turn_number": 1,
  "detected_intent": "new_patient_intake",
  "urgency": "normal",
  "conversation_state": "collecting_info",
  "collected_data": {
    "full_name": null,
    "phone_number": null,
    "condition_summary": null,
    "preferred_days": "Next week",
    "preferred_times": null,
    "insurance_provider": null,
    "current_appointment": null
  },
  "missing_fields": ["full_name", "phone_number", "condition_summary"],
  "response_to_patient": "An Initial Assessment is £85 and lasts 30–45 minutes.\n\nI'd be happy to help you book one for next week! Could I take your full name, a contact phone number, and a brief description of what you'd like to be seen for?",
  "action": "none",
  "require_human_approval": true,
  "internal_notes": "Mixed intent: pricing FAQ + booking. Answered FAQ inline, now collecting intake details. Preferred days captured from message."
}
```

## Turn 2

**Patient:**
I'm David Okafor, 07777 123456. It's for a running injury — pain in my left Achilles.

**Receptionist Output:**
```json
{
  "turn_number": 2,
  "detected_intent": "new_patient_intake",
  "urgency": "normal",
  "conversation_state": "confirming",
  "collected_data": {
    "full_name": "David Okafor",
    "phone_number": "07777 123456",
    "condition_summary": "Running injury — left Achilles pain",
    "preferred_days": "Next week",
    "preferred_times": null,
    "insurance_provider": null,
    "current_appointment": null
  },
  "missing_fields": [],
  "response_to_patient": "Thank you, David. Here's what I have:\n\n- Name: David Okafor\n- Phone: 07777 123456\n- Appointment type: Initial Assessment (£85)\n- Reason: Running injury — left Achilles pain\n- Preferred time: Next week\n\nDo you have a preference for any particular day or time of day? Otherwise I'll pass this to the team and they'll find the best available slot.",
  "action": "none",
  "require_human_approval": true,
  "internal_notes": "All required fields collected. Asking for optional time preference before handoff."
}
```

## Turn 3

**Patient:**
Any evening slot would be great, thanks.

**Receptionist Output:**
```json
{
  "turn_number": 3,
  "detected_intent": "new_patient_intake",
  "urgency": "normal",
  "conversation_state": "complete",
  "collected_data": {
    "full_name": "David Okafor",
    "phone_number": "07777 123456",
    "condition_summary": "Running injury — left Achilles pain",
    "preferred_days": "Next week",
    "preferred_times": "Evening",
    "insurance_provider": null,
    "current_appointment": null
  },
  "missing_fields": [],
  "response_to_patient": "Noted — I'll pass your details to the reception team and they'll look for an evening slot next week for you.\n\nYou'll receive a confirmation once it's booked. If you have any questions in the meantime, just let us know. Thanks, David!",
  "action": "handoff_to_human",
  "require_human_approval": true,
  "internal_notes": "Evening preference added. All details complete. Handing off to human team."
}
```
