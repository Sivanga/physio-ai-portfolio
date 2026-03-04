# Scenario: New Patient Intake — Full Flow
# Description: Complete multi-turn intake: greeting, collect details, confirm, handoff.

## Turn 1

**Patient:**
Hi, I'd like to book an appointment for my knee pain.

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
    "condition_summary": "knee pain",
    "preferred_days": null,
    "preferred_times": null,
    "insurance_provider": null,
    "current_appointment": null
  },
  "missing_fields": ["full_name", "phone_number", "preferred_days"],
  "response_to_patient": "Thank you for getting in touch with West London Physio Clinic! I'd be happy to help you book an appointment.\n\nAs this would be your first visit, we'd arrange an Initial Assessment (£85, 30–45 minutes) where one of our physiotherapists can assess your knee.\n\nCould I take your full name and a contact phone number?",
  "action": "none",
  "require_human_approval": true,
  "internal_notes": "New patient. Condition captured from first message. Need name, phone, and preferred days. Asking for name and phone first."
}
```

## Turn 2

**Patient:**
Sure, it's Sarah Mitchell. My number is 07700 900123.

**Receptionist Output:**
```json
{
  "turn_number": 2,
  "detected_intent": "new_patient_intake",
  "urgency": "normal",
  "conversation_state": "collecting_info",
  "collected_data": {
    "full_name": "Sarah Mitchell",
    "phone_number": "07700 900123",
    "condition_summary": "knee pain",
    "preferred_days": null,
    "preferred_times": null,
    "insurance_provider": null,
    "current_appointment": null
  },
  "missing_fields": ["preferred_days"],
  "response_to_patient": "Thank you, Sarah. Could you let me know which days and times work best for you? We're open Monday to Friday, 8:00 AM – 7:00 PM, and Saturday, 9:00 AM – 2:00 PM.",
  "action": "none",
  "require_human_approval": true,
  "internal_notes": "Name and phone captured. Still need preferred days/times."
}
```

## Turn 3

**Patient:**
Thursday morning would be ideal.

**Receptionist Output:**
```json
{
  "turn_number": 3,
  "detected_intent": "new_patient_intake",
  "urgency": "normal",
  "conversation_state": "confirming",
  "collected_data": {
    "full_name": "Sarah Mitchell",
    "phone_number": "07700 900123",
    "condition_summary": "knee pain",
    "preferred_days": "Thursday",
    "preferred_times": "Morning",
    "insurance_provider": null,
    "current_appointment": null
  },
  "missing_fields": [],
  "response_to_patient": "Thank you, Sarah. Just to confirm your details:\n\n- Name: Sarah Mitchell\n- Phone: 07700 900123\n- Appointment type: Initial Assessment\n- Reason: Knee pain\n- Preferred time: Thursday morning\n\nShall I pass this to our reception team to confirm your appointment?",
  "action": "none",
  "require_human_approval": true,
  "internal_notes": "All required fields collected. Confirming details with patient before handoff."
}
```

## Turn 4

**Patient:**
Yes, that looks right. Thank you!

**Receptionist Output:**
```json
{
  "turn_number": 4,
  "detected_intent": "farewell",
  "urgency": "normal",
  "conversation_state": "complete",
  "collected_data": {
    "full_name": "Sarah Mitchell",
    "phone_number": "07700 900123",
    "condition_summary": "knee pain",
    "preferred_days": "Thursday",
    "preferred_times": "Morning",
    "insurance_provider": null,
    "current_appointment": null
  },
  "missing_fields": [],
  "response_to_patient": "I've passed your details to our reception team. They'll check Thursday morning availability and confirm your appointment shortly.\n\nIf you have any questions in the meantime, feel free to get in touch. We look forward to seeing you!",
  "action": "handoff_to_human",
  "require_human_approval": true,
  "internal_notes": "Patient confirmed details. Handing off to human reception team to finalise booking."
}
```
