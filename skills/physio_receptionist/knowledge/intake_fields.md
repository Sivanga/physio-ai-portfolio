# Patient Intake Fields

## Required Fields — New Patient

| Field              | Description                       | Required |
|--------------------|-----------------------------------|----------|
| full_name          | Patient's full name               | Yes      |
| phone_number       | Contact phone number              | Yes      |
| condition_summary  | Brief description of their issue  | Yes      |
| preferred_days     | Preferred day(s) for appointment  | Yes      |
| preferred_times    | Morning / Afternoon / Evening     | Optional |
| insurance_provider | Insurance provider name, if any   | Optional |

## Required Fields — Reschedule

| Field               | Description                       | Required |
|---------------------|-----------------------------------|----------|
| full_name           | Patient's full name               | Yes      |
| current_appointment | Date/time of existing appointment | Yes      |
| preferred_days      | New preferred day(s)              | Yes      |

## Required Fields — Cancellation

| Field               | Description                       | Required |
|---------------------|-----------------------------------|----------|
| full_name           | Patient's full name               | Yes      |
| current_appointment | Date/time of existing appointment | Yes      |

## Collection Rules
- Do not ask for more than 2–3 pieces of information per message
- If the patient volunteers information unprompted, capture it without re-asking
- Always confirm collected details back to the patient before handoff
