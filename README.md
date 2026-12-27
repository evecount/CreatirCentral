# CreatirCentral

## Why this repo exists

**The internet keeps it forever. We put an end date on it.**

It started with a TikTok: "how to land a lazy remote girl job." Document control specialist. Contract administrator. Programme coordinator. Comment REMOTE and I will send you the link. The link went to a job board charging job seekers $29 a month, and the girl in the video earned a commission on every subscription she hooked, if she earned anything at all. Same script, a dozen creators, all of them the pretty lure on somebody else's fishing line.

So we built the fish.

CreatirCentral is what sits behind the lure. A standard model agency framework, built for creators: a roster, a published rate card, usage licensing with a stated duration, signed consent before anyone films a frame, and a commission printed on the contract in three numbers, gross, our cut, your net. The creator was always going to make the video. The only question this business answers is whether she makes it as bait or as talent.

Then it grew teeth:

- **The job feed.** A daily scrape of new remote roles matching the lazy girl profile. Members fill in one form once; matched applications go through; the job poster gets them by email. The feed waits for no one. If you want to see the jobs, you sign up.
- **The Yelp play.** Agencies and employers are listed from their own public information, because they are businesses and this is a business listing channel. We do not ask permission. We notify them they are featured, and claiming their page is free.
- **The response rate.** Because applications flow through us, every listing publishes how often, and how fast, that agency answers the people who apply. Agencies check in because their number is showing. The scoreboard does the chasing.

And underneath all of it, the reason for the paperwork: a girl films a dance in a giant t-shirt at nineteen and it feels like nothing. Ten years later a boss pulls it up in a boardroom. Nothing she posted herself ever came with an expiry date, a usage scope, or a signature. Ours does. Twelve months, stated channels, then the brand's right to her face ends. The agency contract everyone calls exploitative is the only version of her image that ever comes back.

That is why this repo exists. Everything below is the machinery.

## The machinery

- **Creators** apply free, get briefs and script help, film short vertical videos, and get paid on brand approval. Creator Pro membership buys what free boards do not have: agency-only briefs and the daily job feed. Pro is never required to apply.
- **Brands** send one brief, get a shortlist of vetted, consent-signed creators, approve the videos they want, and pay on approval.
- **Employers and agencies** list standard remote roles free, or get listed, and receive matched applications by email.
- **The niche** at launch is careers, remote work, and AI job tools, Singapore first. The same machine later carries actors, musicians, speakers, and voice actors. One board at a time.
- **Run the project:** `management/` is the business manager's folder (state, runbook, hard rules). `gtm/` is the go-to-market folder (positioning, daily video, outreach sequences). An agent can run this repo from those two folders alone.

**Honest guardrails:** no fee just to apply, no guaranteed fame or income, paid content and affiliate links always disclosed, creators 18 or older only, no fake demand of any kind. Under-18s are served only by Safe Start (`docs/safe-start.md`), a separate education track with a parent in the room, no brand campaigns, and no public profiles, parked until its own legal and safeguarding gates pass.

**Consent first:** no creator is rostered or paid without the signed consent pack in `docs/consent-pack/` (age and identity, model release, content usage licence, disclosure acknowledgement, PDPA consent, payment details, code of conduct and withdrawal). Every template is marked TEMPLATE - FOR LEGAL REVIEW BEFORE USE.

**Status (28 Dec 2026):** landing page live at https://evecount.github.io/CreatirCentral/ with the lazy girl hero, the rate card, the listing claim, and the public response rate. Intake form is still a mailto placeholder; scraper, matching flow, and payments are build steps B1 to B4 in `management/RUNBOOK.md`. The first repo Gwen runs fully machine-automated.

A Motion and Still distribution project.
