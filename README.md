# Real Estate Automation

A complete, practical automation system for real estate lead handling — WhatsApp flows, call flows, listing verification, image standards, ready-to-import n8n workflows and Muse skills — built for high-ticket property sales in India (Gurgaon/NCR), Hindi/English buyers.

## Repo structure

- `docs/research.md` — Researched best practices with sources, verified vs assumed notes
- `flows/whatsapp-flows.md` — WhatsApp automation flows and ready message templates
- `flows/call-flows.md` — Call scripts, IVR tree, callback and follow-up flows
- `flows/listing-verification.md` — Listing creation and RERA/document verification system
- `flows/image-standards.md` — Property photography and AI-enhancement rules
- `workflows/` — 4 import-ready n8n workflow JSONs (Meta lead to WhatsApp+CRM, website enquiry, site-visit reminders, daily follow-up digest) — see workflows/README.md
- `skills/` — 3 Muse skills: real-estate-whatsapp, real-estate-calls, real-estate-listing-verification
- `tools/TOOLS.md` — 16 recommended tools for India (WhatsApp providers, call tracking, CRM, listing portals, scheduling, payments) with prices checked 7 Dec 2026

## How to use

1. Start with `docs/research.md` to understand the principles, constraints, and decisions behind the system.
2. Adopt the files in `flows/` as SOPs for your team — WhatsApp, calls, listing verification, and image standards.
3. Import the workflows from `workflows/` into n8n and replace all placeholders with your own accounts, numbers, templates, and field mappings.
4. Install the Muse skills by copying a skill folder from `skills/` into `~/workspace/custom-skills/`.

## Setup requirements

- WhatsApp Business Account (WABA) with an approved number and approved message templates
- Meta app for Lead Ads / Cloud API
- HubSpot or Zoho CRM account
- Google account for Sheets
- n8n instance (self-hosted or cloud)
- A call provider with virtual numbers and recording, if call tracking is wanted

Typical stack in use: Meta Ads and Google Ads for acquisition, HubSpot / Zoho CRM for pipeline, GA4 / GTM / Looker Studio for measurement.

## Honest limits

- Templates need Meta approval before use.
- The 24-hour window rule applies to free-form messages on WhatsApp.
- RERA numbers and prices must always come from official documents — placeholders in this repo are not real data.
- Call recording needs consent.
- Workflows must be tested with your own number before going live.
- No credentials or keys are stored in this repo.

## Built for

Built for Pankaj Singh's real estate marketing work (Bargali AI / First Brick Interior context), December 2026.

Contact: WhatsApp +91 86077 45499 · Instagram @pankajsinghbargali
