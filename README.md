## TL;DR

A prototype that demonstrates a modern, low-friction consult booking workflow for a specialty brain + spine clinic.

Landing page (Lovable) → intake (Typeform) → scheduling (Calendly) → calendar sync (Google Calendar) → workflow automation (Zapier) → optional phone-based scheduling (Vapi voice AI). The stack is intentionally no/low-code and optimized for fast iteration, realistic clinic operations, and clear, non-clinical language.

---

## Overview

This repository contains a working prototype that orchestrates a complete top-of-funnel patient experience for requesting and scheduling a new patient spine consult.

The goal was not to build production healthcare software, but to design and implement a realistic end-to-end workflow that mirrors how specialty clinics operate:
- patients arrive from ads
- patients want clarity and trust quickly
- intake must capture the right minimum fields
- scheduling should be self-serve when possible
- staff need structured info and a reliable source of truth
- some patients still prefer calling

This prototype focuses on intake + scheduling only (not diagnosis or treatment).

---

## What this demonstrates

- Funnel design for healthcare consult conversion without clinical claims
- Practical UTM / click-id attribution from ad → landing page → form → scheduling
- Structured intake design that’s minimal but operationally useful
- Location routing logic based on ZIP code to match nearest clinic
- Calendly scheduling and Google Calendar as the appointment “source of truth”
- Zapier as orchestration layer between tools (lightweight automation glue)
- Vapi voice agent configuration for phone-based scheduling and FAQs
- Image generation workflow for a portfolio-safe, custom brand using Gemini and Nano Banana

---

## End-to-end user flow

1. User clicks a Google or Meta ad
2. User lands on a polished consult landing page
3. UTMs and click IDs persist through the journey
4. User clicks a CTA (“Schedule now”)
5. User completes an intake flow (Typeform) capturing required fields
6. User schedules a 30-minute consult via Calendly (Mon–Fri, 8:00am–4:30pm)
7. Appointment is created in Google Calendar
8. Zapier ties together form submission + booking + calendar + optional notifications
9. Optional: caller can schedule by phone via Vapi voice AI agent

---

## Architecture

High-level system components:

- Lovable: landing page UI + routing (/ and /book)
- Typeform: intake form + hidden fields + branching logic
- Calendly: appointment scheduling and availability management
- Google Calendar: canonical schedule + staff visibility
- Zapier: automation and data passing between systems
- Vapi: voice AI scheduling assistant for inbound calls
- Gemini / Nano Banana: generate portfolio-safe logo/brand visuals and site imagery

This is intentionally a loosely coupled system rather than a monolith.

---

## Landing page (Lovable)

The landing page is built as a strip-based, modern medical aesthetic designed for trust and clarity on mobile and desktop.

Key sections:
- Hero: headline, subheadline, primary CTA, call option
- Insurance strip: “Many insurances accepted” + payer logo row
- Trust strip: credibility bullets (board-certified, scale, locations)
- Condition strip: common symptom/problem list in two columns
- How it works: 3-step flow with icons and a CTA
- Differentiation: why LBS, in cards or accordion
- Testimonials: three review-style cards + CTA
- Footer: privacy/terms placeholders and token

Brand palette:
- Blue: #134987
- Green: #b5d337
- White: #ffffff

Tracking requirements implemented at the landing-page layer:
- Read UTMs: utm_source, utm_medium, utm_campaign, utm_content, utm_term
- Persist UTMs in session storage (so they survive navigation)
- Append UTMs to every CTA link to /book
- On /book, pass UTMs into embedded Typeform hidden fields

Event instrumentation (lightweight):
- CTA click events logged in a centralized function, including UTMs:
  - cta_click_schedule_now
  - cta_click_call
  - cta_click_start_request
  - cta_click_schedule_specialist
  - cta_click_book_today

---

## Intake (Typeform)

Typeform is used to collect operationally relevant intake data while keeping the experience short (2–4 minutes) and safe (no medical advice; minimal sensitive detail).

Required fields:
- Full name (required)
- Phone number (required)
- Email address (required)
- ZIP code (required, 5 digits) with subtext: matches nearest clinic
- Symptoms (required, long text or structured choice)
- Duration (required, multiple choice)
- Imaging (yes/no → branching)
- Insurance selection (required, with “Other” free text)
- Date of birth (required for scheduling context)

Symptoms (structured options used in this prototype):
- Lower back pain
- Neck pain or stiffness
- Pain after a previous back or neck surgery
- Work-related back or neck injury
- Other / not sure (free text)

Duration options:
- Less than one week
- One to four weeks
- Two to three months
- Three to twelve months
- More than a year
- Something else (free text)

Imaging logic:
- Ask if they have imaging (MRI/X-ray/CT)
- If yes: ask if they can bring it or upload/email it
- Patients can email imaging results to: info@ktbrainandspine.com

Insurance options:
- Aetna
- Cigna
- Anthem Blue Cross Blue Shield
- Humana
- Medicare
- Medicaid
- UnitedHealthcare
- Workers’ Compensation
- Self-pay / Direct Pay
- Other (free text)

Hidden fields (prefilled from URL parameters):
- utm_source, utm_medium, utm_campaign, utm_content, utm_term
- gclid (Google Click ID)
- fbclid (Facebook Click ID)
- referrer_path
- clinic_location (derived from ZIP routing)

---

## Location routing (ZIP → clinic)

To route the patient to the nearest clinic and the correct Calendly scheduling link, we apply ZIP-based routing logic:

- ZIP = 30060 → Marietta Clinic
- ZIP begins with 3008 → Tucker Clinic
- ZIP begins with 30117 → Carrollton Clinic
- ZIP begins with 3016 (except 30160) OR ZIP = 30161 → Rome Clinic
- ZIP begins with 3012 → Cartersville Clinic
- ZIP = 30274 → Riverdale Clinic
- ZIP begins with 3026 → Peachtree City Clinic
- ZIP begins with 303 → Atlanta Clinic (30339)
- ZIP begins with 319 → Columbus Clinic
- Otherwise → Atlanta Clinic (default catch-all)

This logic is implemented in the Typeform flow (branching) and mirrored in the voice agent behavior.

---

## Scheduling (Calendly) + Google Calendar

Scheduling requirements:
- Appointment type: New patient consult
- Duration: 30 minutes
- Business hours: Monday–Friday, 8:00am–4:30pm
- Calendly booking should receive at minimum: full name and email address
- Confirmation read-back and email confirmation are core to the user experience

Google Calendar is treated as the “source of truth” once events are created.
Calendly sync or Zapier automation ensures events appear correctly for staff visibility.

---

## Automation (Zapier)

Zapier acts as the orchestration layer between tools.

Typical automations in this prototype:
- Trigger: Typeform submission
  - Action(s): enrich lead record, format fields, store in a sheet/CRM (optional)
- Trigger: Calendly event created
  - Action(s): create/update Google Calendar event, push structured notes, notify staff
- Optional: send confirmation SMS/email via a messaging tool
- Preserve attribution fields (utm_*, gclid, fbclid) in downstream payloads

The main principle: keep each step lightweight and observable, with structured data passed forward.

---

## Voice AI scheduling (Vapi)

Vapi is used as an optional inbound phone scheduling channel for users who prefer calling.

The voice agent is configured with:
- Identity: LBS Scheduling Assistant
- Purpose: schedule new patient consults and answer non-clinical FAQs
- Safety boundary: emergency guidance only; no medical advice
- Intake collection: same minimum dataset as Typeform
- Clinic routing: same ZIP mapping logic
- Scheduling: uses Calendly availability, offers 3 time options at a time, confirms selection
- Rescheduling/cancellations: collect identifiers; if tool access isn’t available, route to office
- Imaging guidance: bring records; option to email imaging to info@ktbrainandspine.com
- Insurance/payment: capture payer type; offer “call office for verification” for plan details
- Call management: one question at a time, confirm key fields, concise wrap-up

This repo includes the Vapi prompt configuration used for the case study (first message + system prompt).

---

## Image generation workflow (Gemini + Nano Banana)

This prototype uses AI-generated brand assets to avoid reliance on real clinic logos and to keep the work portfolio-safe.

Assets generated:
- A custom brain + spine care logo concept using the palette:
  - Blue: #134987
  - Green: #b5d337
  - White: #ffffff
- A clean location map-style image (non-Google Maps screenshot)
- Optional hero/support imagery aligned to a clinical, modern aesthetic

Tools used:
- Gemini: for logo generation prompt workflow
- Nano Banana: for high-quality image generation/editing and consistent style

---

## Repo structure (suggested)

If you want to keep the repo organized, this structure works well:

/landing-page
  lovable_prompt.md
  copy.md
  tracking_notes.md

/typeform
  typeform_prompt.md
  fields_and_logic.md

/scheduling
  calendly_links.md
  google_calendar_notes.md

/zapier
  zapier_workflows.md

/voice
  vapi_first_message.md
  vapi_system_prompt.md

/brand
  logo_prompt_gemini.md
  palette.md
  image_prompts_nanobanana.md

/docs
  architecture.md
  user_flow.md

---

## Setup (quick-start)

1) Landing page
- Implement Lovable page with routes:
  - / (landing)
  - /book (embed Typeform)
- Ensure UTMs persist and are appended to /book navigation

2) Typeform
- Create intake form using the prompt in /typeform/typeform_prompt.md
- Add hidden fields and branching logic (ZIP → clinic_location)
- Add Calendly embed step for each clinic

3) Calendly + Google Calendar
- Create a Calendly event type for “New Patient Consult (30 min)”
- Ensure availability matches Mon–Fri 8:00am–4:30pm
- Connect Calendly to Google Calendar directly or via Zapier

4) Zapier
- Create Zaps:
  - Typeform submission → store lead / notify (optional)
  - Calendly booking → create/update Google Calendar event + attach intake notes

5) Vapi
- Configure agent:
  - First message
  - System prompt
  - Calendly tool/integration settings
- Test: new consult scheduling, insurance questions, imaging questions, reschedule request

---

## Design and compliance considerations

- This is a prototype for learning and portfolio purposes.
- It is not intended for production use.
- No medical advice is provided.
- Intake is intentionally limited to scheduling-relevant data.
- For a real deployment, you would add compliance, consent, logging controls, and PHI-safe storage.

---

## Future improvements

- Unified admin dashboard for intake + scheduling status
- Better voice-to-human handoff and escalation workflows
- Robust attribution reporting (ad → landing → booked consult)
- Smarter clinic routing (distance-based, not prefix-based)
- Eligibility checks and insurance verification workflow
- Integration with downstream systems (EHR/CRM) and document intake
