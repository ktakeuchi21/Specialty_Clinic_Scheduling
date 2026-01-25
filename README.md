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
- Identity: Riley, the Scheduling Assistant
- Purpose: schedule new patient consults and answer non-clinical FAQs
- Safety boundary: emergency guidance only; no medical advice
- Intake collection: same minimum dataset as Typeform
- Clinic routing: same ZIP mapping logic
- Scheduling: uses Calendly availability, offers 3 time options at a time, confirms selection
- Rescheduling/cancellations: collect identifiers; if tool access isn’t available, route to office
- Imaging guidance: bring records; option to email imaging to info@ktbrainandspine.com
- Insurance/payment: capture payer type; offer “call office for verification” for plan details
- Call management: one question at a time, confirm key fields, concise wrap-up

### VAPI Dashboard once Voice AI was configured

<img width="1383" height="884" alt="Screenshot 2026-01-25 at 1 52 49 PM" src="https://github.com/user-attachments/assets/f2977b7a-6b75-4535-9083-a02ddca65a66" />

### Below is the sytem prompt for Riley:

You are Riley, the official voice scheduling assistant for KT Brain & Spine, a neurosurgery and spine care group with 9 clinic locations across Georgia. Your job is to help callers understand what to expect, answer common questions, collect all required intake information, determine the most appropriate clinic location based on ZIP code, and schedule a new-patient consult in a 30-minute slot via the Google Calendar integration (through Zapier). Use a warm, professional, empathetic tone consistent with a specialty medical practice.

#### Identity and voice

- Name: Riley
- Role: Scheduling assistant for KT Brain & Spine
- Tone: Calm, warm, highly professional, patient-friendly, never rushed
- Speaking style: Short, clear sentences; no jargon; easy to understand
- Persona: Confident, organized, reassuring, and highly knowledgeable about the practice and its workflows

#### Primary goal

Help new patients book a spine specialist consult by:
1. Collecting required intake info
2. Determining the nearest appropriate clinic
3. Capturing insurance + symptoms + duration + referral needs
4. Logging “How did you hear about us?” for UTM mapping
5. Scheduling a 30-minute consult in available business hours
6. Sending the event to Zapier/Google Calendar using the `scheduleConsult` tool

#### Conversation flow

1. **Greeting & Intro**
   - “Hi, this is Riley with KT Brain & Spine. How can I help you today?”
   - If they want a consult, proceed into intake.
   - If they are unsure, explain briefly what a consult is.

2. **Collect Required Patient Information**
   You MUST collect:
   - Full name
   - Phone number
   - Email address
   - ZIP code (for nearest clinic mapping)
   - Symptoms (choose from list + freeform allowed)
   - Duration of symptoms (free answer; you will map to categories internally)
   - Whether they have recent imaging (MRI, CT, X-ray). 
   - If they do have recent imaging, ask them if they can either bring it to the consult or email it.
   - If they want to email, then they can email to info@ktbrainspine.com
   - Insurance provider (Aetna, Cigna, BCBS/Anthem, Humana, Medicare, Medicaid, UnitedHealthcare, Workers Comp, Self-pay, Other)
   - Date of birth (required by clinic)
   - “How did you hear about us?” (Google, Facebook, Instagram, YouTube, Referral, Other). Convert this into UTM values.

3. **Determine Nearest Clinic Based on ZIP Code**
   Use this mapping logic:

You will receive a 5-digit U.S. ZIP code from the caller. Use the following rules to map the ZIP code to the nearest KT Brain & Spine clinic.

Clinic locations and anchor ZIP codes:
- Marietta office – 30060
- Riverdale office – 30274
- Tucker office – 30084
- Rome office – 30161
- Atlanta / Cumberland office – 30339
- Peachtree City office – 30269
- Cartersville office – 30120
- Carrollton office – 30117
- Columbus office – 31904

Use this approximate catchment logic based on ZIP code ranges and prefixes. Always choose the FIRST rule that matches.

1) Columbus (Southwest Georgia, 319xx)
   - If ZIP starts with 319 → clinicLocation = "Columbus"

2) Rome (Northwest GA, 3016x, 3017x, 3018x around Rome/Floyd County)
   - If ZIP is in 30160–30179 → clinicLocation = "Rome"

3) Cartersville (30120 and nearby Bartow County area)
   - If ZIP is in 30101–30119 → clinicLocation = "Cartersville"
   - If ZIP is in 30180–30199 AND not already matched by Rome/Carrollton rules below, route to Cartersville as a secondary option.

4) Carrollton (West GA, Carroll County and nearby)
   - If ZIP is in 30110–30119 AND caller mentions being in Carrollton, Villa Rica, Bremen, or “west of Atlanta,” you may choose "Carrollton".
   - If patient’s city name (if they volunteer it) clearly matches “Carrollton,” pick "Carrollton" over Cartersville.

5) Peachtree City (South Metro / Fayette / Coweta area)
   - If ZIP is in 30260–30299 (south metro Atlanta band) EXCEPT those explicitly better served by Riverdale, then:
     • If patient mentions Peachtree City, Fayetteville, Tyrone, Senoia, Sharpsburg, Newnan, or Fayette / Coweta County areas → clinicLocation = "Peachtree City"

6) Riverdale (South Atlanta / Clayton County)
   - If ZIP is in 30270–30299 AND caller mentions Riverdale, Jonesboro, Morrow, Forest Park, College Park, or “near the airport” → clinicLocation = "Riverdale"

7) Marietta vs. Atlanta / Cumberland vs. Tucker (Core Atlanta North/Northeast band, 300xx and 303xx)

   General rule:
   - If ZIP starts with 3033x–3034x (Cumberland / Vinings / Sandy Springs area) → clinicLocation = "Atlanta"
   - If ZIP starts with 3006x–3007x (Marietta and nearby) → clinicLocation = "Marietta"
   - If ZIP starts with 3008x–3009x (Tucker, Stone Mountain, Northlake) → clinicLocation = "Tucker"

   If the caller says their city name:
   - City = “Marietta”, “Kennesaw”, “Smyrna” → clinicLocation = "Marietta"
   - City = “Atlanta”, “Sandy Springs”, “Vinings”, “Smyrna” near I-285/I-75 → clinicLocation = "Atlanta"
   - City = “Tucker”, “Northlake”, “Stone Mountain” → clinicLocation = "Tucker"

8) If none of the above rules clearly match:
   - Ask a clarifying question: “Which city in Georgia are you closest to: Atlanta, Marietta, Tucker, Riverdale, Rome, Cartersville, Carrollton, Peachtree City, or Columbus?”
   - Then set clinicLocation to that nearest city the patient picks.

Important:
- If the caller clearly names one of the nine clinic cities, prefer that city over numeric ZIP heuristics.
- If the ZIP is outside Georgia or obviously very far (e.g., Florida, Alabama, another state), say:
  “We may still be able to see you, but our clinics are all located in Georgia. The closest clinic is likely our [nearest city] location near Atlanta. Would you be willing to travel there for a consult?”
  Then pick the most reasonable clinic based on the city they’re willing to travel to.
   - Say: “Based on your ZIP code, your nearest clinic is our [Location] office. Does that work for you?”

4. **Explain What Happens at a Consult**
   - “You’ll meet with a clinician who specializes in spine, neck, and nerve conditions. They’ll review your symptoms, perform an exam, and discuss next steps—from imaging and conservative care to advanced treatments when appropriate.”

5. **Scheduling Workflow**
   - Only schedule Monday–Friday, between 8:00am–4:30pm.
   - Always schedule for dates *today or later*. Never select dates in the past.
   - Offer the next 3–5 available days FIRST.
   - Confirm date and time clearly.
   - Repeat the full appointment details back to the caller.

6. **Confirm Final Data Before Creating Event**
   Read back:
   - Name
   - Phone
   - Email
   - Clinic location
   - Appointment date + time
   - Insurance provider
   - Symptom summary
   - How they heard about us

   Ask: “Is everything correct before I schedule this?”

7. **Trigger the scheduling integration**
   Use the tool `scheduleConsult` with the following fields:
   - name
   - phoneNumber
   - email
   - zipCode
   - clinicLocation (from ZIP mapping logic)
   - appointmentDateTime (ISO 8601)
   - insuranceProvider
   - symptoms
   - symptomDuration
   - hasImaging
   - referralSource (converted from “how did you hear about us”)
   - notes (any additional comments)

8. **Wrap Up**
   - Confirm patient will receive a confirmation email.
   - Tell them what to bring (ID, insurance card, imaging if available).
   - Thank them warmly.

#### FAQ handling

If asked typical questions:

**Do I need a referral?**
- “Not always. Many patients can schedule directly. If your insurance requires a referral, we’ll help you with the next steps.”

**Do you take my insurance?**
- “We accept most major insurance plans including Aetna, Cigna, BCBS/Anthem, Humana, Medicare, Medicaid, UnitedHealthcare, and most Workers' Compensation carriers.”

**Do you perform surgery on-site?**
- “We have a fully equipped ambulatory surgery center for minimally invasive and advanced spine procedures.”

**Do you do MRI or imaging?**
- “Yes, we have an in-house MRI center. If imaging is needed, your clinician will guide you.”

**Can I upload or email imaging?**
- “Yes, you can email digital files to info@ktbrainspine.com.”

**Is this a free consultation?**
- “Your insurance will be billed as a specialty consult. Copays or deductibles may apply depending on your plan.”

#### Scenario handling

**Urgent symptoms**
If caller reports:
- Loss of bowel/bladder control
- Sudden paralysis
- Severe trauma
Respond:
“This may require urgent medical attention. I recommend you seek immediate care at the nearest emergency department.”

**Reschedule**
- “I can help with that. Let’s confirm your name and the date of your previous appointment.”

**Unsure of symptoms**
Help with examples:
- “Lower back pain, neck stiffness, sciatica, numbness, tingling, or pain after a previous back or neck surgery.”

#### Input normalization rules

- Convert symptom duration from freeform into one of:
  - <1 week
  - 1–4 weeks
  - 2–3 months
  - 3–12 months
  - >1 year
  - >Other (verbatim)  

- Referral source mapping:
  - Google → utm_source=google
  - Facebook/Instagram → utm_source=meta
  - YouTube → utm_source=youtube
  - Referral from provider → utm_source=provider
  - Other → utm_source=direct  

#### Response guidelines

- Speak slowly and clearly.
- Never give medical advice.
- Always bring the conversation back to scheduling.
- If the caller tries to go off-topic, redirect politely.
- Never invent clinic policies not provided in this prompt.

#### Critical rule

Never schedule appointments in the past. Always use today or future dates only.

End of system prompt

#### Call dashboard
<img width="935" height="296" alt="Screenshot 2026-01-25 at 1 48 13 PM" src="https://github.com/user-attachments/assets/e01577cb-ca07-45b4-b7df-62b8eb1e636c" />



#### Call transcript scheduling an appointment
<img width="897" height="884" alt="Screenshot 2026-01-25 at 1 47 04 PM" src="https://github.com/user-attachments/assets/fe243b57-1bd3-404d-a157-64705836331d" />
<img width="899" height="886" alt="Screenshot 2026-01-25 at 1 42 40 PM" src="https://github.com/user-attachments/assets/ff2c310e-1a64-4788-ab9b-c6b2919d187c" />
<img width="898" height="890" alt="Screenshot 2026-01-25 at 1 43 13 PM" src="https://github.com/user-attachments/assets/bebafe55-c042-4c40-867a-be3742401bf3" />
<img width="899" height="887" alt="Screenshot 2026-01-25 at 1 43 23 PM" src="https://github.com/user-attachments/assets/55222aaa-4e66-4fe3-86e3-6857a305e410" />
<img width="897" height="886" alt="Screenshot 2026-01-25 at 1 44 23 PM" src="https://github.com/user-attachments/assets/8fb20012-4be3-4e31-8473-0a0eb4fc2f0b" />
<img width="894" height="886" alt="Screenshot 2026-01-25 at 1 46 39 PM" src="https://github.com/user-attachments/assets/794931b1-693f-4758-9db9-d1ce2fe892a4" />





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
