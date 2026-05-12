# LegalShield Freemium Forms — Concept 2 Prototype
## Partial form preview, gate at step 3

---

## What this is

A desktop wireframe prototype demonstrating Concept 2 of the LegalShield freemium forms experience. Stakeholder communication tool for aligning on product direction before hi-fi design and engineering investment. Not a production build.

---

## The problem we're solving

Same as Concept 1 — exposing freemium legal forms to prospects on the LegalShield marketing site to drive email lead capture and eventual membership conversion. The forms experience gives prospects real, immediate value and creates a natural entry point into the LegalShield product without requiring a subscription upfront.

---

## Test goal

- **Primary:** Email capture from prospects engaging with the form builder
- **Secondary:** Membership conversion downstream from email nurture
- **Audience:** All users treated as prospects — no logged-in or member states in this prototype

---

## The concept — curiosity model

The prospect fills out steps 1 and 2 of the NDA form builder completely free. At step 3 they see their NDA is taking shape — steps 1 and 2 are confirmed saved and the live document preview on the right shows their answers filling in. An email gate appears mid-step before they can complete step 3 and proceed.

The open loop of an incomplete form with visible progress drives email submission. The user has already invested time answering questions and can see their named document in the preview. Stopping them here, when they're motivated and mid-task, is the core mechanic.

After giving their email the remaining step 3 questions unlock inline. They complete step 3, review all their answers on step 4, and click "Download my form" to receive their completed NDA.

---

## How Concept 2 differs from Concept 1

| | Concept 1 — generosity model | Concept 2 — curiosity model |
|---|---|---|
| Gate position | Step 4 — after full form completion | Step 3 — mid-experience |
| What's free | The entire form | Steps 1 and 2 only |
| Email capture moment | Download moment — full task complete | Mid-task — invested but not done |
| Motivation lever | "You're done, just give us your email" | "You've started something, don't lose it" |
| Step 4 | Email capture + download trigger | Review + "Download my form" only |

---

## The seven screens

1. **Homepage** — Marketing homepage with "Get a free legal form" secondary CTA introducing the forms product. Route: `/`. Reference: `01-homepage-entry.png`. Reused from Concept 1.

2. **Forms landing page** — Browse and search attorney-drafted legal forms by category and tab filter. Route: `/forms`. Reference: `02-forms-landing-page.png`. Reused from Concept 1.

3. **NDA form detail** — Product detail page for the Non-disclosure Agreement with live document preview, feature list, FAQ, and primary "Start for free" CTA. Route: `/forms/nda`. Reference: `03-form-detail-nda.png`. Reused from Concept 1.

4. **Form builder — Step 1: Parties** — Collect disclosing party name, relationship to recipient, receiving party name, and agreement start date. Live document preview updates in real time. Route: `/forms/nda/create`. Reference: `04-form-step-1-parties.png`. Reused from Concept 1.

5. **Form builder — Step 2: Confidential info** — Collect information types, free-text description, and duration. Live document preview continues to update. Route: `/forms/nda/create`. Reused from Concept 1.

6. **Form builder — Step 3: Obligations + email gate** — Rules and exceptions fields with progress banner confirming steps 1 and 2 are saved. Mid-form email gate appears inline before the user can proceed. After email submission remaining questions reveal inline. Right column document preview shows locked Section 4 overlay that resolves after email submission. Route: `/forms/nda/create`. Reference: `05-form-step-3-email-gate.png`. **New in Concept 2.**

7. **Form builder — Step 4: Review** — Full summary of all answers with inline Edit links per field. "Download my form" primary CTA triggers PDF download and navigates to confirmation. No email capture at this step. Route: `/forms/nda/create`. Reference: `06-form-step-4-review.png`. **Modified from Concept 1.**

8. **Confirmation** — Download confirmation with prompt to upgrade for attorney review, Subscribe to a plan CTA, and email copy notification. Route: `/forms/nda/confirmation`. Reference: `07-confirmation.png`. Reused from Concept 1.

---

## Key copy decisions unique to Concept 2

- **Progress banner (step 3):** "Your NDA is taking shape — steps 1 and 2 are completed and saved."
- **Email gate heading:** "Before you continue…"
- **Email gate subheadline:** "Your NDA is taking shape — enter your email to finish it. We'll also save your progress so you can come back anytime."
- **Email gate disclaimer:** "By continuing you agree to receive emails from LegalShield. View our Privacy Policy. Legal language is provided by LegalShield attorneys and may not be edited without a paid plan."
- **Locked document section label:** "Section 4 — unlocks after email"
- **Step 4 CTA:** "Download my form" — sole CTA on the step, no Back button, no email input (already captured at step 3)

---

## Key design decisions unique to Concept 2

- Email gate appears at step 3, not step 4 — the user is mid-task with visible progress when the gate fires
- Remaining step 3 questions reveal inline after email submission with a smooth fade — no page navigation
- Locked document section overlay in the right column fades away after email submission, completing the preview
- Step 4 has no email capture and no Back button — only the review table and "Download my form" button
- Email captured at step 3 is stored in React state and passed to the confirmation page
- PDF download triggers on "Download my form" click at step 4, not on email submission
- Document preview on step 3 shows PREVIEW watermark and a locked Section 4 indicator before email, resolving after

---

## What this prototype does not include

- Color or final visual design beyond the specified primary purple (#692BEE)
- Real backend email capture or CRM integration
- Real document generation (PDF is a placeholder text file)
- Vendor or third-party service integration
- Mobile responsive design
- Accessibility compliance

---

## Next steps after stakeholder approval

1. Present both Concept 1 and Concept 2 to Scott and Leann for directional feedback
2. Select winning concept for hi-fi design in Figma using Stratos design system
3. Vendor evaluation informed by document generation and email capture requirements
4. Final build handed to engineering with full design specs

---

## Phase log

- [x] **Phase 1** — Project setup. Confirmed screens 01–04 intact. Stripped Concept 1 email gate from step 4. Added "Download my form" stub. Updated project name and port.
- [x] **Phase 2** — Rebuilt step 3 with progress banner, mid-form email gate (Field 1 visible, Fields 2–3 locked), inline reveal after valid email submission, locked document overlay on right column.
- [x] **Phase 3** — Verified step 4 "Download my form" triggers PDF download and navigates to confirmation. Email from step 3 passes through form state and displays correctly on confirmation page.
- [x] **Phase 4** — Full end-to-end QA. All screens verified against reference files. Git remote updated. Deployed to Vercel.
- [x] **Post-launch** — Removed Back button from step 4 (sole CTA is "Download my form"). Updated page title to "LegalShield — Free Legal Forms". Pushed to GitHub and redeployed to Vercel.
