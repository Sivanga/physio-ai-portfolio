# Physio AI Portfolio

Goal: Build demo-ready Claude Code skills for physiotherapy clinics:
1) Smart Inbox Triage (email classification + extraction + safe draft reply)
2) Reception Chat (intake + FAQ + booking guidance)

Hard rules:
- Never provide medical diagnosis.
- Always escalate red-flag symptoms to urgent care guidance (NHS 111 / A&E).
- Default to "requires human approval" for any outbound messages.
- Output must be deterministic and structured for automation.

Repo conventions:
- Skills live in /skills/<skill_name>/SKILL.md
- Clinic-specific facts live in /knowledge/*.md
- Shared knowledge files use symlinks (do not duplicate)
- Examples live in each skill's /examples
- Tests live in each skill's /tests