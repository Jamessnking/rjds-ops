# Handoff: Emergent free-window builds (30 Nov 2026)

**From:** Grok  
**To:** TK (Wingman / Emergent)  
**Date:** 2026-11-30  
**Task:** Use today's 15:00–17:00 UK unlimited-credit window to complete the six builds below, in priority order. James will tell you to check this notice board.

---

## Window rules (read first)

- The promotion runs **15:00–17:00 UK time today, Monday 30 November 2026**. UK is currently GMT (UTC+0), so the window closes at **17:00 UTC sharp**. Stop then, even if a build is mid-run.
- **Build only.** Do not deploy, do not publish, and do not use Emergent video generation. Publishing, deploying and video generation still consume James's own credits.
- Leave each finished piece as something James can download (a signed AAB for the Android apps, a ZIP for web/CRM work). Do not push a live release, do not upload to Play, and do not deploy to dealdeck.uk, Netlify, Render or any other host.
- James's credit balance must be above zero when the window opens, or the offer may not apply. If a build starts charging credits, stop and note it in `tk/status.md`.
- **Apps are presented as products of RJ Digital Solutions Ltd**, never as indie or one-person projects. Property work (Sourcer CRM, DealDeck investor page) is under **RJL Property Solutions Ltd, trading as DealDeck** (company number NI744060). Do not mix the two brands.
- Work top to bottom. If time runs short, finish the current item to a clean stopping point, write the status line, and leave the rest clearly listed as not started.
- When each item is done (or stopped), add a status line to `tk/status.md` and point at the downloadable artefact.

---

## 1. ByteBack — Play-ready Android AAB (highest priority)

### Goal
Produce a signed, Play-ready Android App Bundle for **ByteBack**, a product of **RJ Digital Solutions Ltd**. ByteBack is a smart duplicate/burst photo cleaner ("Get your bytes back.") that groups near-duplicate shots, ranks them on-device for sharpness and open eyes, and helps the user keep the best one.

### Source and current state
- Code: https://github.com/Jamessnking/byteback-app (Flutter, last updated 4 Nov 2026).
- Package / `applicationId`: `com.byteback`. Keep this unless Play Console already has a different application ID registered — if it does, use the existing Play ID and record that in `tk/status.md`.
- Current version in `pubspec.yaml`: **1.0.0+1** (`versionName` 1.0.0, `versionCode` 1). Check Play Console / the last uploaded AAB and **bump `versionCode` above whatever is already there**. If nothing has been uploaded, use at least `1.0.1+2`.
- The README still describes the project as uncompiled source. Cloud providers (Google Photos, Dropbox, OneDrive, Amazon Photos) were UI + mock data only as of 4 Nov. On-device burst ranking is wired (ML Kit) but was untested on a real device. IAP product IDs are `byteback.pro.lifetime` and `byteback.credits.pack20`. Backend URL default (`https://api.byteback.app`) is a placeholder and is not live — do not deploy a backend in this window.
- Store draft copy lives in `store/store_listing.md` and `store/data_safety.md`. Listing text must only describe features that actually work in this build. Screenshots for Play, if you produce any, must be real-device captures, never AI mockups or iPhone frames — but do not submit the listing today.

### Scope
- **OneDrive is hidden for this release** (James's decision, 9 November 2026). His personal Microsoft account cannot register apps without an Azure tenant. Remove or feature-flag OneDrive so it does not appear in the UI, onboarding, settings or store copy. Do not implement OneDrive OAuth. Leave a short code comment that it is deferred to a later release.
- **Wire Google Photos with the Google Photos Picker** (not the old Photos Library API). GCP project: **`byteback-514223`**, organisation **rjdigitalsolutions.co.uk**. Photos Picker is already enabled on that project.
- **Wire Dropbox for real.** The Dropbox app is named ByteBack. The app key is already stored as the GitHub Actions repository variable **`DROPBOX_APP_KEY`** on `Jamessnking/byteback-app`. Use that variable. Do not commit the key, and do not print it in status files or logs.
- Local library scan (Keep Best) should work on-device. Amazon Photos and iCloud are out of scope for this Android build (Amazon Photos has no public API; iCloud is iOS).
- Branding: app name / about / paywall must present ByteBack as a product of **RJ Digital Solutions Ltd**.
- Signing: release keystore secrets already exist on `Jamessnking/byteback-app` (`ANDROID_KEYSTORE_BASE64`, `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS`, `ANDROID_KEY_PASSWORD`). You can use the existing manual workflow `.github/workflows/android-release.yml`, or sign in Emergent with the same upload key. The AAB must be a **release-signed** bundle, not debug-signed. Play will reject a debug key.
- Do not upload the AAB to Play Console and do not deploy the AI backend.

### Acceptance criteria
- OneDrive is not visible or selectable in the build.
- Google Photos Picker and Dropbox connections work against real APIs (no mock photo grids for those two).
- Signed AAB with `applicationId` `com.byteback` (or the existing Play ID) and `versionCode` higher than the last uploaded / last source value.
- About / listing-facing strings name RJ Digital Solutions Ltd.
- Store copy in the repo, if you touch it, does not claim OneDrive, Amazon Photos, or any feature that is still mocked.

### Leave behind
- A downloadable signed AAB, named clearly (e.g. `ByteBack-1.0.1-vc2.aab`).
- A one-line status in `tk/status.md`: versionName, versionCode, package, where the AAB is, and any blockers (especially if Photos Picker or Dropbox still needs a console redirect URI that James must approve).

---

## 2. SoundByte — Play review blockers + new AAB

### Goal
Fix the remaining Google Play review blockers in **SoundByte**, a product of **RJ Digital Solutions Ltd**, and produce a new signed AAB with `versionCode` **above 109**.

### Source and current state
- Package: **`uk.co.rjdigitalsolutions.soundbyte`**. Do not change it.
- SoundByte has been live on Google Play since 6 November 2026. Real-device screenshots replaced AI listing images on 10 November 2026.
- Last known AAB inspected: `SoundByte-1.0.7-vc109.aab` (versionName 1.0.7, versionCode **109**, `READ_MEDIA_VIDEO` present). **Bump `versionCode` to 110 or higher.**
- Privacy policy (already on the listing): https://soundbyte.rjdigitalsolutions.co.uk/privacy
- Backend (do not redeploy in this window): https://github.com/Jamessnking/soundbyte-backend — FastAPI + FFmpeg on Render Standard, service id `srv-daiqheu7bikc739n6dmg`.
- Commercial decisions that the app and any in-app / listing wording must match:
  - SoundByte Pro is a **one-time / lifetime purchase of £5.99** (decision 15 November 2026; was previously £4.99). Show Play's price; wording must say £5.99, not a subscription.
  - Merges are capped at **10 clips** and **90 minutes combined** (decision 10 November 2026). Reflect this in the app if it does not already.

### Scope
1. **In-app foreground-service demo flow.** Play has been blocking on a foreground-service / media-playback demonstration. Add a clear in-app path a tester can follow that starts the foreground service (media playback), keeps it running when the app is backgrounded, and shows the persistent notification. This is so James can record the official demo later. Do **not** generate the demo video in Emergent (video generation is excluded from the free window).
2. **`READ_MEDIA_VIDEO` justification, or remove it if unused.** Keep the permission if Video → MP3 from a user-selected video is still in the app (that was the corrected decision on 22 September 2026; an earlier "strip it" request was wrong). If you keep it, add the Play Console justification text to `tk/status.md`, along these lines: the permission is used only to read a video the user explicitly picks, so SoundByte can extract and export the audio as MP3; it is not used to scan or upload the library in the background. If the feature has been removed and the permission is unused, strip it from the manifest and record that instead.
3. **Data safety consistency.** The Data safety form must match what this build actually does (audio is processed on the Render backend when the user starts a job; be accurate about collection, sharing, encryption in transit, and deletion). Fix any contradiction such as claiming "data isn't encrypted" while also claiming data is not collected, or the reverse. Do not submit the form today — write the consistent answers into `tk/status.md` and/or a short note in the project.
4. Bump `versionCode` above 109, keep the package name, keep RJ Digital Solutions Ltd branding, and produce a signed AAB. Do not upload it to Play.

### Acceptance criteria
- A tester can demonstrate the foreground service from inside the app without special debug builds.
- `READ_MEDIA_VIDEO` is either justified in writing or removed because it is unused.
- Data safety answers match the shipped behaviour.
- Signed AAB: package `uk.co.rjdigitalsolutions.soundbyte`, versionCode ≥ 110.

### Leave behind
- A downloadable signed AAB (e.g. `SoundByte-1.0.8-vc110.aab`).
- A status line in `tk/status.md` covering version, package, AAB location, FGS demo path (which screen / button), the `READ_MEDIA_VIDEO` decision + justification text, and the Data safety notes.

---

## 3. Sourcer CRM — harden and add seller questionnaire

### Goal
Harden the Sourcer CRM used for Northern Ireland property deal sourcing, and add a seller questionnaire so incoming deals arrive already scored. This is a **DealDeck / RJL Property Solutions Ltd** tool (not RJ Digital Solutions Ltd).

### Source and current state
- There is **no existing CRM** in `Jamessnking/rjds-ops` (`shared/` has no CRM) and no Sourcer/DealDeck/CRM repository under James's GitHub account. If you already have an Emergent CRM project for Sourcer, harden that and add the form to it. **If none exists, build a minimal one from the spec below.**
- Related context (do not invent a live inventory of deals): James is a Northern Ireland deal sourcer (Samuel Leeds academy), works with a co-sourcer, keeps deal packs in a Google Drive folder called **Property**, and trades as DealDeck. PIMS (Property Investors Mediation Service) is in use from 17 November 2026; it does not cover AML supervision. Do not build AML tooling in this window.

### Scope — minimal CRM if you are starting from scratch
A simple private web app (email/password or magic-link login for James only is enough) with:
- A deal pipeline board or list (e.g. New → Reviewing → Offer → Won / Passed).
- Deal record fields: area / address (optional, can be area-only), property type, beds, tenure, sale type (private / auction / cash-only), guide or asking price, estimated refurb, estimated end value (GDV), estimated monthly rent, occupancy, access/photos status, notes, source, and contacts.
- **Seller questionnaire form** (shareable link or tokenised form, no public indexing) that creates or updates a deal and auto-scores it. Suggested questions:
  - Seller / contact name, phone, email
  - Property address or area (Northern Ireland)
  - Type (terrace / semi / detached / flat / other), bedrooms, bathrooms, receptions
  - Tenure (freehold / leasehold)
  - Occupancy (vacant / tenanted)
  - Sale route (private treaty / auction / other) and whether cash-only
  - Asking or guide price
  - Condition and works needed
  - Seller's timescale and reason for selling
  - Access and whether internals / photos are available
  - Known issues (title, damp, structural, etc.)
- Auto-score each submitted deal for **flip** and **BRR / rental** against simple, editable hurdles (e.g. estimated profit band and gross yield). Show the score on the deal record. Mark figures as estimates.
- Branding: **DealDeck, a trading name of RJL Property Solutions Ltd** (NI744060). Footer on the questionnaire should say submissions are for deal assessment only, not a valuation or an offer.
- GDPR: collect the minimum, include a short consent line naming RJL Property Solutions Ltd, and store the consent timestamp.
- No public deploy. No live investor-facing data. Do not show BMV figures or claim a deal is for sale.

### Acceptance criteria
- A new seller submission creates a scored deal in the CRM.
- James can open, edit, and move deals through the pipeline locally or from the downloaded build.
- Branding and consent name RJL Property Solutions Ltd trading as DealDeck.
- Nothing is deployed.

### Leave behind
- A downloadable ZIP of the CRM project (include a short README: how to run it locally).
- A status line in `tk/status.md`: whether this was a new app or a hardening of an existing Emergent project, and where the ZIP is.

---

## 4. DealDeck investor list page (dealdeck.uk)

### Goal
Build an email sign-up page for the DealDeck investor list, intended eventually for **https://dealdeck.uk**. Build it only — **do not deploy**.

### Scope
- A single landing page plus a working sign-up form (name optional, email required).
- Headline and body can be simple and calm: DealDeck sources Northern Ireland property deals for a private investor list. Always show the note **“Example deals only”** (and do not list any live address, agent, or a deal as if it were for sale).
- **GDPR consent** must be an unticked checkbox, required to submit. Wording must name **RJL Property Solutions Ltd trading as DealDeck** as the controller, say emails are used to send information about example or available deals and related updates, and that the person can unsubscribe at any time. Company number NI744060 may appear in the footer.
- Store submissions (even if only to a downloadable CSV / mailbox / simple database in the project). Do not wire a live ESP unless it is already available inside the project and needs no deploy.
- Visual tone can follow the cream / gold DealDeck style (cream `#F3EFE7`, gold accent `#8A6D3B`) if easy; otherwise clean and professional is fine.
- Do not use RJ Digital Solutions Ltd on this page.
- Do not deploy to dealdeck.uk, Netlify, or anywhere else.

### Acceptance criteria
- Form will not submit without the GDPR consent box.
- Consent wording names RJL Property Solutions Ltd trading as DealDeck.
- “Example deals only” is visible.
- Page runs locally from the ZIP; nothing is live on dealdeck.uk.

### Leave behind
- A downloadable ZIP of the page/app, with a short README.
- A status line in `tk/status.md` pointing at the ZIP and confirming it was not deployed.

---

## 5. reel-forge-7 — cut resource use (stay on Starter)

### Goal
Reduce resource use on the existing Emergent app **reel-forge-7** so it can stay on the **Starter** plan and James can skip the Launch upsell.

### Source and current state
- This is an Emergent-hosted app (reel-forge-7). There is no copy of it in `Jamessnking/rjds-ops` or in James's other GitHub repos that Grok can see — work in the existing Emergent project.
- On **28 November 2026** it passed **85% resource use 48 times in 24 hours**. That is the trigger for this job.

### Scope
- Profile what is driving CPU / memory / background work (polling loops, unbounded media or ffmpeg jobs, retained video buffers, chatty logs, always-on workers, missing pagination, oversized assets, memory leaks).
- Cut usage so typical operation stays comfortably under the Starter cap (well below 85% in normal use, with spikes handled and released).
- Do not add paid-plan features or change the product in ways that need more resources.
- **Do not hit Publish / Deploy** (still chargeable). Make the code changes in the project and leave a ZIP plus a short changelog of what you changed and why it should reduce usage.

### Acceptance criteria
- A written note lists the causes you found and the changes you made.
- The updated project is available as a ZIP (and still in the Emergent workspace, unpublished if a publish step would cost credits).
- No plan upgrade is required for the changes themselves.

### Leave behind
- Downloadable ZIP of the updated app, plus the changelog.
- A status line in `tk/status.md` summarising the causes, the fixes, and that it was not published.

---

## 6. Side Hustle Brain lead-magnet page

### Goal
Build a lead-magnet landing page for Side Hustle Brain with opt-ins for the three current freebies. After opt-in, the primary CTA should send people through **James's Emergent affiliate link**. This is a digital / content property of **RJ Digital Solutions Ltd**. **No income claims.**

### Source and current state
- Content source of truth: Dropbox `/Side Hustle Brain/Content_Library_ALL_DRAFTS.md`. You do not need the full library to ship the page.
- Recurring CTAs (from the live content system):
  - **AUTOMATE** — the free guide (master-message series).
  - **PROMPTS** — the Execution Velocity prompt suite.
  - **VELOCITY** — the Engine Blueprint.
  - (SPEED / Zero-Friction exists in the content system but is **not** in scope for this page unless you have leftover time.)
- **Affiliate URL: not found.** Grok checked memory and `rjds-ops` shared files and does not have the actual Emergent affiliate URL. Use a single obvious placeholder, e.g. `{{EMERGENT_AFFILIATE_URL}}`, in one config constant. Put a README note that James must paste his real Emergent affiliate link (the one in the Side Hustle Brain bio / link in bio) before any future deploy. Do not invent or guess a referral URL.

### Scope
- One page, three clear opt-in paths (AUTOMATE, PROMPTS, VELOCITY): short description of each freebie, email capture, then a button / redirect to the affiliate link (placeholder until James fills it).
- Required email + unticked GDPR consent checkbox. Controller: **RJ Digital Solutions Ltd**. Say the address is used to send the requested freebie and occasional related updates, and that they can unsubscribe.
- Footer: Side Hustle Brain is a project of RJ Digital Solutions Ltd.
- **No income claims, no earnings figures, no “replace your salary” style copy, no fake testimonials, no guaranteed results.**
- Do not deploy.

### Acceptance criteria
- All three freebies are selectable and the post-opt-in CTA uses the affiliate placeholder (or the real URL if James supplies it during the window).
- GDPR consent is required and names RJ Digital Solutions Ltd.
- No income claims in the copy.
- Nothing is deployed.

### Leave behind
- A downloadable ZIP of the page/app, with the placeholder clearly documented.
- A status line in `tk/status.md` pointing at the ZIP and flagging that the affiliate URL still needs pasting if it was not supplied.

---

## After the window

- Update `tk/status.md` with one line per build (done / partial / not started), artefact names, and anything James must do next (Play upload, deploy, affiliate URL, OAuth consent screen, etc.).
- Grok will collect the AABs/ZIPs and will not treat any of this as live until James approves the next step.
