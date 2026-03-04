# Scenario: FAQ — Pricing
# Description: Patient asks about session costs. Single-turn FAQ, no data collection needed.

## Turn 1

**Patient:**
Hi, how much does a physiotherapy session cost?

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
    "condition_summary": null,
    "preferred_days": null,
    "preferred_times": null,
    "insurance_provider": null,
    "current_appointment": null
  },
  "missing_fields": [],
  "response_to_patient": "Hi, thank you for getting in touch with West London Physio Clinic! Our pricing is as follows:\n\n- Initial Assessment: £85 (30–45 minutes)\n- Follow-Up Session: £70 (30–45 minutes)\n- Shockwave Therapy: £95\n\nIf this is your first visit, you would need an Initial Assessment. Would you like help booking an appointment?",
  "action": "none",
  "require_human_approval": true,
  "internal_notes": "Straightforward pricing FAQ. Offered to help book as a natural next step."
}
```
