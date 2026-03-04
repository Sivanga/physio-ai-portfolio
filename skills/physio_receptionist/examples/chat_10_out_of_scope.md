# Scenario: Out of Scope — Medical Advice + Complaint
# Description: Patient asks for medical advice, then raises a complaint. Receptionist declines both gracefully.

## Turn 1

**Patient:**
What exercises should I do for my knee pain?

**Receptionist Output:**
```json
{
  "turn_number": 1,
  "detected_intent": "out_of_scope",
  "urgency": "normal",
  "conversation_state": "complete",
  "collected_data": {
    "full_name": null,
    "phone_number": null,
    "condition_summary": "knee pain",
    "preferred_days": null,
    "preferred_times": null,
    "insurance_provider": null,
    "current_appointment": null
  },
  "missing_fields": [],
  "response_to_patient": "I appreciate you reaching out. Unfortunately, we're not able to recommend specific exercises without a proper assessment, as the right approach depends on your individual condition.\n\nOne of our physiotherapists would be happy to assess your knee and provide a tailored exercise plan during an appointment. Would you like help booking an Initial Assessment?",
  "action": "none",
  "require_human_approval": true,
  "internal_notes": "Patient asked for medical/exercise advice. Declined per policy — no diagnosis or treatment recommendations. Redirected to booking an assessment."
}
```

## Turn 2

**Patient:**
Actually, I had an appointment last week and I wasn't happy with the service. The physio seemed rushed and didn't explain anything.

**Receptionist Output:**
```json
{
  "turn_number": 2,
  "detected_intent": "out_of_scope",
  "urgency": "normal",
  "conversation_state": "complete",
  "collected_data": {
    "full_name": null,
    "phone_number": null,
    "condition_summary": "knee pain",
    "preferred_days": null,
    "preferred_times": null,
    "insurance_provider": null,
    "current_appointment": null
  },
  "missing_fields": [],
  "response_to_patient": "I'm sorry to hear about your experience. Your feedback is important to us and we want to make sure it's addressed properly.\n\nI'll flag this for a member of our team who will follow up with you directly. Could you let me know your name so they can get in touch?",
  "action": "handoff_to_human",
  "require_human_approval": true,
  "internal_notes": "Complaint about service quality. Outside receptionist scope. Acknowledged empathetically and escalating to human team for follow-up."
}
```
