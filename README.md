[README.md.md](https://github.com/user-attachments/files/36838781/README.md.md)
# Fahamit Platform

An educational platform and student skill marketplace designed for preparatory-year students in Applied Arts and Design faculties and institutes, starting with a phased rollout from October 6 University[cite: 2, 24, 30].

## Problem Statement
Preparatory-year students in Applied Arts face three main gaps:
- **Spatial & engineering visualization:** Transitioning to orthographic projections, missing views, sections, and perspective drawing without clear step-by-step visual references[cite: 26, 27, 31].
- **Rigid, fragmented study options:** High in-person/commute costs and scattered notes with no on-demand review during assignment deadlines[cite: 26, 27].
- **Unprotected peer services:** Informal group deals for drafting, CAD, or model-making carry payment, delivery, and IP-leakage risks[cite: 26, 29].

## Core Concept & Scope
- **Learning Track:** Structured course bundles (single session, 4-session packs, and full-term 12-session tracks), free sample lessons/notes, PDF handouts, a protected lesson player, and direct WhatsApp support escalation[cite: 2, 3, 29, 32, 33, 35, 36].
- **Student Services Marketplace:** Skill-based discovery connecting students who need help with verified peers (e.g., visual identity, posters, engineering drawings, presentations, print prep, product/project photography, portfolio prep, and design critiques), framed around guidance and academic integrity[cite: 3, 4, 32, 37].
- **Fahamit Academy (Sector):** An on-campus/partnered preparatory workshop track focused on aptitude-test readiness for high-school applicants, separate from core platform courses[cite: 18, 19].

## Proposed System Architecture & Workflow
- **Real-Time Stateful Data Model:** Syncs courses, bundle pricing/discounts, order states, wallets, and commission calculations across views without static placeholder metrics[cite: 32].
- **Role-Based Access:**
  - **Learner / Client:** Simplified sign-up, course/bundle browsing, protected video playback, PDF downloads, and service requests[cite: 33, 41].
  - **Skilled Student (Provider):** OTP verification, ID/student-card review, watermarked portfolio, custom pricing/revision terms, and wallet tracking[cite: 33, 39, 41].
  - **Admin:** Dynamic course/bundle builder (1/4/12 sessions), verification queue, dispute arbitration room, and payout approvals[cite: 32, 41, 42].
- **Escrow & Order Lifecycle:** Request -> Provider quote & revision terms -> Written agreement & escrow lock -> Filtered order room (blocking external links/phone numbers) -> Watermarked preview delivery -> Client confirmation or dispute freeze -> Original file unlock & settlement[cite: 39, 40].
