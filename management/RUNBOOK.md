# Launch runbook: days 1 to 14, then steady state

Work in order. Each step has a done test. If a step fails its test, stop and report; do not paper over it with the next step.

## Build steps (before any launch day counts)

### B1. Real intake
Replace the mailto placeholder form with a working form that writes to a roster store (sheet or database). Fields: full name, 18+ confirmation (required), handle, follower range, niche, sample video link, email. Add a second form for brand briefs and a third for employers listing a standard role (role title, description, location/remote scope, poster email for applications).
Done test: a test application, a test brief, and a test role listing each land in the store and can be read back.

### B2. Daily job scraper
Daily job that pulls new remote roles matching the lazy girl profile from sources whose terms allow it (public APIs and permissive feeds first: Remote OK API and similar). Filter: remote, coordinator/admin/document/contract/programme/procurement titles, posted in the last 24 hours. Deduplicate. Store with source link and poster contact where public.
Done test: three consecutive daily runs each produce a clean, deduplicated list with no manual fixes.

### B3. Matching and application flow
Member profile (the one form) matched against feed roles and agency briefs. On a match the member confirms, the application goes through, and the poster receives it by email.
Done test: one end-to-end application delivered to a test poster inbox.

### B4. Payments (gated)
Do not build checkout until Gwen verifies a payment rail. When unblocked: Creator Pro subscription first, brand campaign fee second, creator payouts third, each with the consent and disclosure rules from `management/README.md` enforced in the flow.
Done test: a $1 test transaction in each direction, refunded, with records matching.

## Launch sequence

### Days 1 to 7: fill the roster
GTM runs the daily video test (`gtm/DAILY-VIDEO.md`). You process applications daily: check 18+ confirmation, watch the sample video, sort Main board vs New Faces, send the consent pack to accepted creators, file signed packs before marking anyone rostered.
Target: 20 rostered creators with signed consent packs.

### Days 8 to 14: sell
Send the employer free-listing invitations (Tier 2 of `docs/employer-outreach-list.md`) and the brand campaign pitch (Tier 1), only on Gwen's go-ahead, exact text approved. Goal: 20 live roles in the feed and the first paid brand launch fee.
Day-14 gate: report paid Pro members, paid brand fees, live roles, rostered creators. No paid anything by day 14 means stop and review the niche with Gwen before spending more.

## Steady state (after day 14, if the gate passes)

- Daily: scraper run checked, applications processed, matches sent.
- Weekly: STATE.md updated; numbers reported to Gwen in one batch (applications, qualified, rostered, roles live, revenue, churn).
- Monthly: rate card reviewed against real campaign data; the dollar table is published only from that data.
- Always: consent packs filed before payment; disclosure on every post; no copy that promises fame or income.
