# Scenario: FAQ — Insurance
# Description: Patient asks about insurance coverage, then follows up about GP referral.

## Turn 1

**Patient:**
Do you accept BUPA insurance?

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
    "insurance_provider": "BUPA",
    "current_appointment": null
  },
  "missing_fields": [],
  "response_to_patient": "Yes, we do accept BUPA at West London Physio Clinic. We also work with AXA Health, WPA, and Vitality Health.\n\nWe'd recommend confirming your coverage with BUPA before booking, as some policies may have specific requirements. Would you like help arranging an appointment?",
  "action": "none",
  "require_human_approval": true,
  "internal_notes": "Patient mentioned BUPA specifically. Captured as insurance_provider. Advised to confirm coverage."
}
```

## Turn 2

**Patient:**
Thanks. Do I need a GP referral to book?

**Receptionist Output:**
```json
{
  "turn_number": 2,
  "detected_intent": "faq",
  "urgency": "normal",
  "conversation_state": "complete",
  "collected_data": {
    "full_name": null,
    "phone_number": null,
    "condition_summary": null,
    "preferred_days": null,
    "preferred_times": null,
    "insurance_provider": "BUPA",
    "current_appointment": null
  },
  "missing_fields": [],
  "response_to_patient": "A GP referral is not required to book an appointment with us. However, some insurance providers do require a referral for coverage — it's worth checking with BUPA directly.\n\nWould you like to go ahead and book an appointment?",
  "action": "none",
  "require_human_approval": true,
  "internal_notes": "Follow-up FAQ about GP referral. Since patient has BUPA, reminded them to check with insurer."
}
```
