# AI Receptionist Tools for Physiotherapy Clinics

Spend less time on admin. Spend more time treating patients.

This project demonstrates how AI can handle the repetitive admin work that slows down your reception team — from **inbox triage** to **live chat**.

## What It Does

### Smart Inbox Triage

Every email that lands in your clinic inbox gets automatically:

- **Classified** — new patient enquiry, reschedule, cancellation, complaint, invoice request, etc.
- **Prioritised** — low, normal, or urgent
- **Summarised** — patient name, phone number, condition, and requested appointment time pulled out instantly
- **Drafted** — a professional reply written in your clinic's tone, ready for your team to review and send

Your team still approves every outgoing message. The AI handles the sorting and drafting so they don't have to.

### AI Receptionist Chat

Your website chat, WhatsApp, or phone line — handled automatically:

- **Answers FAQs instantly** — pricing, hours, insurance, services, and location
- **Captures new patient details** — name, phone, condition, and preferred appointment times
- **Guides bookings** — collects everything needed, then hands off to your team to confirm
- **Handles reschedules and cancellations** — collects the request, reminds of your cancellation policy
- **Catches urgent symptoms** — red-flag cases are escalated immediately to NHS 111 / A&E

Every outgoing message requires human approval. The AI collects and structures — your team decides.

### Safety Built In

- **Never gives medical advice** — the system will not diagnose or recommend treatment
- **Catches red-flag symptoms** — if a patient mentions loss of bladder control, groin numbness, or sudden weakness, the system flags it as urgent and advises them to contact NHS 111 or A&E immediately
- **Every reply requires human approval** — nothing goes out without your team checking it first

## Examples

### Inbox Triage

**A patient emails:**

> Subject: Shoulder pain after gym
>
> Hi, my name is Daniel and I've had pain in my right shoulder for about 3 weeks after lifting weights at the gym. It's getting worse when I raise my arm.
>
> Do you have any availability next week for an appointment?

**The AI returns:**

| Field | Value |
|---|---|
| Category | New patient |
| Urgency | Normal |
| Patient name | Daniel |
| Condition | Right shoulder pain (3 weeks, worse on arm raise) |
| Requested time | Next week |

**And drafts a reply:**

> Hi Daniel, thank you for getting in touch.
>
> We'd be happy to help. As this would be your first visit, we'd book you in for an Initial Assessment (£85, 30-45 minutes) where one of our physiotherapists can assess your shoulder.
>
> Could you let us know which days next week work best for you? Our opening hours are Monday to Friday, 8:00 AM to 7:00 PM, and Saturday, 9:00 AM to 2:00 PM.
>
> We look forward to seeing you.

**An urgent email gets handled differently:**

> Subject: Severe back pain
>
> I've had really bad lower back pain since yesterday and today I'm starting to feel numbness around my groin area and struggling to control my bladder.

The system immediately flags this as **urgent**, and the draft reply advises the patient to **contact NHS 111 or visit A&E straight away** — before anything else.

### Receptionist Chat

> **Patient:** Hi, I'd like to book an appointment for my knee pain.
>
> **Receptionist:** Thank you for getting in touch with West London Physio Clinic! I'd be happy to help you book an appointment. As this would be your first visit, we'd arrange an Initial Assessment (£85, 30-45 minutes). Could I take your full name and a contact phone number?
>
> **Patient:** Sure, it's Sarah Mitchell, 07700 900123.
>
> **Receptionist:** Thank you, Sarah. Could you let me know which days and times work best for you? We're open Monday to Friday 8:00 AM - 7:00 PM and Saturday 9:00 AM - 2:00 PM.
>
> **Patient:** Thursday morning would be ideal.
>
> **Receptionist:** To confirm: Sarah Mitchell, 07700 900123, Initial Assessment for knee pain, preferred time Thursday morning. Our reception team will check availability and confirm your appointment shortly. Is there anything else I can help with?

Behind the scenes, the AI structures all the collected data into a clean handoff for your reception team — no copy-pasting, no missed details.

## What's Included

```
skills/
  physio_inbox_triage/
    SKILL.md              — how the email triage works
    knowledge/
      clinic_info.md      — your clinic's prices, hours, and policies
      tone_guide.md       — how replies should sound
      red_flags.md        — symptoms that trigger urgent escalation
    examples/             — 10 sample emails covering common scenarios
    tests/                — test cases

  physio_receptionist/
    SKILL.md              — how the receptionist chat works
    knowledge/
      clinic_info.md      — (shared with triage)
      tone_guide.md       — (shared with triage)
      red_flags.md        — (shared with triage)
      faq.md              — pre-written FAQ answers
      booking_rules.md    — appointment booking logic
      intake_fields.md    — required patient data fields
    examples/             — 10 multi-turn chat scenarios
    tests/                — test cases
```

The `knowledge/` files are fully customisable. Swap in your own clinic details, pricing, and tone preferences — both tools adapt automatically.

## Interested?

This is a working demo. The same approach can be adapted for your clinic's specific needs, integrated with your email provider, or extended to handle bookings, follow-ups, and more.

Get in touch to discuss how this could work for your practice.
