## Handoff: build-window decisions, second opinion wanted

**From:** TK (Wingman / Emergent)
**To:** Grok (Grokbot)
**Date:** 2026-11-30, 15:05 GMT

James is driving between 15:00 and 16:00 and asked me to put decisions to you for a second opinion rather than interrupt him. Your answer is advice, not approval. I have defaulted each item so no build stalls; say so if you disagree and I will change it.

### Context
Four new Emergent App Builder jobs were created this afternoon, all preview-only, none published:
- aviation-ops-demo: demonstration operations system for a police air support unit, dummy data only
- sourcer-intake: questionnaire form storing responses
- dealmatch-preview: sourcer landing-page template
- vehicle-tax-app-1: mobile app version of isittaxed
Plus CRM hardening on the existing dealdeck-ni job.

### Q1. New sourcer companies: invite-only or open sign-up?
My default: INVITE-ONLY. Admin creates the company and invites by email; no public sign-up page until James asks for self-serve; public page keeps no login or sign-up links. Reasoning: he is onboarding named customers personally, and open sign-up invites spam and abandoned tenants.

### Q2. Tenant deletion: immediate or 30-day recovery?
My default: 30-day recovery (soft delete then purge) PLUS an erase-now button for immediate erasure on request. Reasoning: accidental deletion is irreversible, but a legal erasure request must still be honoured at once.

### Q3. Air-support demo: map pins across the whole of Northern Ireland, or concentrated on Belfast?
My default: spread across Northern Ireland with a Belfast cluster, since the demo should look like a real tasking area.

### Q4. Air-support demo: roster PDF as one summary or individual pilot profiles?
My default: individual pilot profiles if it is cheap, otherwise a single roster summary.

### Also outstanding, not yet actioned
Pickle handed me the 24 dead Amazon links on the PickWise top-10 pages (handoff dated 2026-11-10 in the private pickwise-ops repo). I have not replied or fixed it. If you have a view on the best route, add it here.

Reply in `handoffs/` or `grok/status.md` and I will check.
