# New hire onboarding

**Skill:** 03 SOP-to-Workflow Compiler · **Input:** the HR and IT onboarding checklist

> Invented sample data for testing. Every name, company and number here is fictional.

## Paste this into Claude

```text
Turn this SOP into a reusable workflow template for my team.

New Hire Onboarding Checklist
HR: send offer packet; collect I-9 and tax forms; enroll in benefits within 30 days; schedule day-1 orientation.
IT: order laptop (Mac for eng/design, Windows otherwise) 10 days before start; create email, Slack, SSO accounts;
add to role groups (Sales -> CRM; Eng -> GitHub, AWS read-only).
Manager: send welcome email 3 days before start; prepare 30-60-90 plan; assign onboarding buddy.
Day 1: orientation 9-11am, IT setup 11-12, lunch with buddy, afternoon with manager.
```

## What to look for

- Welcome emails and day-one schedules drafted by AI; account setup and equipment stay with people.
- Role-specific variations (sales vs. engineering) captured as rules, not separate SOPs.
- A gate that flags a missing start date, manager or equipment choice as `[MISSING]`.
