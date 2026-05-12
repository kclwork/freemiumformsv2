# LegalShield Freemium Forms — Concept 2 Prototype

## Overview

This is a desktop wireframe prototype demonstrating Concept 2 of the LegalShield freemium forms experience — partial form preview mid-experience with email gate at step 3 (curiosity model). Built for stakeholder presentation alongside Concept 1. This prototype is a communication tool for aligning on product direction and is not a production build.

## Key difference from Concept 1

**Concept 1 — generosity model:** The user completes the full form for free and hits the email gate only at the end, at the point of download.

**Concept 2 — curiosity model:** The user completes steps 1 and 2 for free, then hits the email gate at step 3 after seeing their NDA taking shape. The email capture hits at a motivated mid-form moment — the user can see their work filling into the live document preview and doesn't want to lose it. After giving their email, the remaining step 3 questions unlock inline and they continue to completion.

## Flow Summary

1. **Homepage** — Marketing homepage with "Get a free legal form" secondary CTA. Route: `/` — Reused from Concept 1.
2. **Forms landing page** — Browse and search attorney-drafted legal forms by category. Route: `/forms` — Reused from Concept 1.
3. **NDA form detail** — Product detail page for the Non-disclosure Agreement with document preview, features, and FAQ. Route: `/forms/nda` — Reused from Concept 1.
4. **Form builder — Step 1: Parties** — Collect disclosing party, receiving party, relationship, and start date. Route: `/forms/nda/create` — Reused from Concept 1.
5. **Form builder — Step 2: Confidential info** — Collect information types, description, and duration. Route: `/forms/nda/create` — Reused from Concept 1.
6. **Form builder — Step 3: Obligations + email gate** — Rules and exceptions fields with mid-form email gate appearing before the user can continue. After email submission remaining questions reveal inline. Route: `/forms/nda/create` — New in Concept 2.
7. **Form builder — Step 4: Review** — Summary of all answers with Edit links and "Download my form" CTA. No email capture. Route: `/forms/nda/create` — Modified from Concept 1.
8. **Confirmation** — Download confirmation with upgrade prompt. Route: `/forms/nda/confirmation` — Reused from Concept 1.

## Shared screens from Concept 1

Screens 01 through 04 (Homepage, Forms landing, NDA form detail, Form builder steps 1 and 2) and the Confirmation screen are copied directly from Concept 1. If shared components (Nav, Footer, DocPreview, field primitives) are updated in either project they should be kept in sync manually.

## References folder

| File | Description |
|------|-------------|
| `00-user-flow-concept-2.png` | Full user flow diagram for Concept 2 — new, read first |
| `01-homepage-entry.png` | Homepage with "Get a free legal form" CTA — reused from Concept 1 |
| `02-forms-landing-page.png` | Forms catalog with search and tab filters — reused from Concept 1 |
| `03-form-detail-nda.png` | NDA product detail page — reused from Concept 1 |
| `04-form-step-1-parties.png` | Form builder step 1 party fields — reused from Concept 1 |
| `05-form-step-3-email-gate.png` | Step 3 with mid-form email gate and locked document section — new in Concept 2 |
| `06-form-step-4-review.png` | Step 4 review with "Download my form" CTA, no email capture — modified from Concept 1 |
| `07-confirmation.png` | Download confirmation and upgrade prompt — reused from Concept 1 |

## How to run locally

```bash
cd freemium-forms-concept-2
npm install
npm run dev
```

Opens at `http://localhost:5174`

## How to deploy

```bash
vercel --prod
```

Run from the project root after authenticating with `vercel login`. Link as a new project on first deploy — do not reuse the Concept 1 Vercel project. Expected URL format: `https://freemium-forms-concept-2-[hash].vercel.app`

## Phase log

- [x] **Phase 1** — Project setup. Confirmed screens 01–04 intact. Stripped Concept 1 email gate from step 4. Added "Download my form" stub. Updated project name and port.
- [x] **Phase 2** — Rebuilt step 3 with progress banner, mid-form email gate (Field 1 visible, Fields 2–3 locked), inline reveal after valid email submission, locked document overlay on right column.
- [x] **Phase 3** — Verified step 4 "Download my form" triggers PDF download and navigates to confirmation. Email from step 3 passes through form state and displays correctly on confirmation page.
- [x] **Phase 4** — Full end-to-end QA. All screens verified against reference files. Git remote updated. Deployed to Vercel.
- [x] **Post-launch** — Removed Back button from step 4 (sole CTA is "Download my form"). Updated page title to "LegalShield — Free Legal Forms". Pushed to GitHub and redeployed to Vercel.

## Notes for developers

- **Screens 01–04 are copied from Concept 1 unchanged.** Do not modify Homepage, Forms landing, NDA form detail, or form builder steps 1 and 2.
- **Email is captured at step 3, not step 4.** The `email` value must be stored in React state and passed to the confirmation page via React Router `state` on navigation.
- **PDF download triggers on "Download my form" click at step 4**, not on email submission. Email submission at step 3 only unlocks the remaining questions inline.
- **Step 4 has no Back button.** "Download my form" is the sole CTA on the step.
- **After email submission at step 3, the remaining questions reveal inline** without page navigation — a smooth fade-in of the locked fields below the email gate.
- **All form values are held in React state and are not persisted.** Refreshing the page resets the form.
