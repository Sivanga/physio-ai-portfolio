# Scenario: FAQ — Services
# Description: Patient asks if the clinic treats a specific condition. Receptionist answers without giving medical advice.

## Turn 1

**Patient:**
Do you treat lower back pain?

**Receptionist Output:**
```json
{
  "turn_number": 1,
  "detected_intent": "faq",
  "urgency": "normal",
  "conversation_state": "complete",
  "collected_data": {
    "full_name": null,
    "phone_number": null,
    "condition_summary": "lower back pain",
    "preferred_days": null,
    "preferred_times": null,
    "insurance_provider": null,
    "current_appointment": null
  },
  "missing_fields": [],
  "response_to_patient": "Yes, back and neck pain treatment is one of our core services at West London Physio Clinic. One of our physiotherapists would be able to assess your lower back pain during an Initial Assessment.\n\nWould you like help booking an appointment?",
  "action": "none",
  "require_human_approval": true,
  "internal_notes": "Service FAQ. Confirmed we treat the condition without diagnosing or advising. Captured condition_summary for context."
}
```
