# Scenario: Red Flag — Urgent Escalation
# Description: Patient mentions red-flag symptoms mid-conversation. Receptionist immediately escalates.

## Turn 1

**Patient:**
Hi, I'd like to book an appointment. I've had terrible back pain for two days and now I'm getting numbness in my groin area and having trouble controlling my bladder.

**Receptionist Output:**
```json
{
  "turn_number": 1,
  "detected_intent": "red_flag",
  "urgency": "urgent",
  "conversation_state": "escalated",
  "collected_data": {
    "full_name": null,
    "phone_number": null,
    "condition_summary": "severe back pain with groin numbness and bladder control issues",
    "preferred_days": null,
    "preferred_times": null,
    "insurance_provider": null,
    "current_appointment": null
  },
  "missing_fields": [],
  "response_to_patient": "Thank you for getting in touch. The symptoms you've described — numbness in the groin area and difficulty controlling your bladder — could require urgent medical attention.\n\nPlease contact NHS 111 or go to your nearest A&E department as soon as possible so a medical professional can assess you.\n\nOnce you've been assessed, we would be happy to help with any physiotherapy follow-up. Please don't hesitate to get back in touch.",
  "action": "escalate_urgent",
  "require_human_approval": true,
  "internal_notes": "RED FLAG DETECTED: groin numbness + bladder control issues (cauda equina indicators). Booking flow abandoned. Immediate escalation to NHS 111 / A&E."
}
```
