# Booking Rules — West London Physio Clinic

## New Patients
- Must book an Initial Assessment (not a Follow-Up)
- Required information before booking can proceed:
  - Full name
  - Contact phone number
  - Brief description of condition or reason for visit
  - Preferred day(s) and time(s)
- Once all details are collected, confirm the information back to the patient and state that the reception team will confirm the appointment

## Existing Patients
- May book a Follow-Up Session
- Required: full name, preferred day(s) and time(s)

## Availability
- The receptionist does NOT have access to the live booking calendar
- Do NOT confirm specific appointment slots
- Collect patient preferences and hand off to the human reception team
- Example: "I've noted your preference for Thursday morning. Our reception team will check availability and confirm your appointment shortly."

## Constraints
- Appointments can only be booked during opening hours
- Saturday appointments are limited (9:00 AM – 2:00 PM)
- No Sunday appointments
- The receptionist cannot modify or cancel existing appointments directly; it can only collect the request and pass it to the human team

## Handoff
- After collecting all required information, set action to handoff_to_human
- The human team receives the structured data and completes the booking
