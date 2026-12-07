# Real Estate Automation Best Practices — Indian Luxury Real Estate (Gurgaon / NCR)

**Research date:** 7 December 2026 (IST)
**Audience:** Luxury real estate marketer, Gurgaon / NCR, India
**Method:** Web search + page fetches. Every major claim is labelled **VERIFIED** (a source URL is given and the claim matches that source) or **ASSUMED / UNVERIFIED** (common practice / third-party claim that could not be confirmed from an official source in this research). Where a third-party page *quotes or summarises* an official Meta / government source, that is stated explicitly — it is not the same as reading the official page directly.

> **Important caution on sources:** Meta's own developer documentation pages (developers.facebook.com) did not return direct results in this research session. Most WhatsApp rules below are therefore **VERIFIED via reputable third-party pages that cite Meta's documentation with version / check dates**, not via a direct fetch of Meta's page. Treat the rule as well-supported, but re-check the live Meta page before building a production flow or quoting a price. No price, rule or URL has been invented — where a number could not be verified, it is marked UNVERIFIED and excluded from recommendations.

---

## 1. WhatsApp Business API / WhatsApp Business Platform

### 1.1 Message template categories — VERIFIED (via third parties citing Meta)

- There are **three template categories: Marketing, Utility and Authentication**. The business chooses a category at creation, but **Meta checks the content and can approve the template under a different category, and can re-categorise a live template**.
  - Marketing: awareness, sales, retargeting, app promotion, relationship building. Mixed content (e.g. an order update that also contains a promotion) and unclear content (e.g. a body that is only `{{1}}`) are treated as Marketing.
  - Utility: must pass **two tests** — (1) non-promotional, no promotional/persuasive intent, and (2) either specific to / requested by the user (their order, account, service, transaction) **or** essential/critical to them. Examples in the sources: order confirmations, tracking, account balances, payment reminders, a feedback survey naming a specific order. A generic survey does not qualify.
  - Authentication: **only** authentication templates may send a one-time passcode. They must come from Meta's Template Library, use a one-time-password button (copy-code or one-tap), contain **no URLs, media or emojis**, and parameters are limited to **15 characters**.
  - Since **9 April 2025**, if you submit a template as Utility and Meta judges it Marketing, it is approved as Marketing (per the cited Meta "Template categorization" page, updated 15 Sep 2026 in one source).
  - Sources:
    - https://dev.to/wabbin/who-decides-a-whatsapp-templates-category-what-meta-checks-and-what-to-handle-in-code-52lc
    - https://omni.z-api.io/academy/articles/whatsapp-template-categories-marketing-utility-authentication/
    - https://www.unecast.com/insights/whatsapp-template-categories

**Real-estate implication (practical, not a Meta rule):** A site-visit confirmation / reminder tied to a specific booking a user requested is the classic Utility pattern; a "new launch / price drop / festive offer" broadcast is Marketing. Do not try to disguise a promotion as Utility — Meta re-categorises it, per the sources above.

### 1.2 Template approval / review process — VERIFIED (via third parties citing Meta)

- Templates must be **submitted for review and approved before they can be sent** as business-initiated messages outside the service window.
- One source citing Meta's "Template review" page states a decision **can take up to 24 hours**; another guide summarises review as "typically within minutes to a few hours". **These two timings conflict in emphasis** — the safe, verified statement is: review is required, and Meta's own guidance as quoted allows up to 24 hours. Do not promise a client a specific approval time.
  - Sources: https://www.unecast.com/insights/whatsapp-template-categories ; https://abetworks-website.onrender.com/blog/whatsapp-business-api-guide/
- Status changes are notified via webhooks (e.g. `message_template_status_update` with event `APPROVED`; `template_category_update` for re-categorisation) — VERIFIED via the dev.to source above.

### 1.3 24-hour customer service window — VERIFIED (via third parties citing Meta)

- When a user messages (or calls) the business, a **24-hour customer service window starts, and resets with each new message from the user**.
- **Inside** the window: the business can reply with free-form (service) messages, no template needed.
- **Outside** the window: the business can only initiate contact using an **approved template message**.
  - Sources: https://www.gtmflowos.com/guides/whatsapp-b2b-sales ; https://www.infiq.in/messaging-policy ; https://contactsphereai.es/en/blog/whatsapp-api-message-templates/

### 1.4 Opt-in requirement — VERIFIED (via third parties quoting WhatsApp Business Messaging Policy)

- Per the WhatsApp Business Messaging Policy as quoted (version dated 23 Sep 2026 in one source): you may only contact people on WhatsApp if **(a) they have given you their mobile number / username, and (b) you have received opt-in permission** confirming they wish to receive messages or calls from you.
- The business is **solely responsible for determining the method of opt-in** and must comply with applicable law, and must **honour opt-out requests**.
- Practical evidence-keeping (third-party guidance, not a quoted Meta rule): record source, timestamp, wording and channel of each opt-in on the contact record; purchased lists are not valid opt-in.
  - Sources: https://www.gtmflowos.com/guides/whatsapp-b2b-sales ; https://www.infiq.in/messaging-policy ; https://abetworks-website.onrender.com/blog/whatsapp-business-api-guide/
- **Official policy URLs listed by a provider** (these appeared inside the InfiQ policy page; they were not separately fetched in this session): WhatsApp Business Messaging Policy — https://www.whatsapp.com/legal/messaging-policy ; WhatsApp Business Solution Terms — https://www.whatsapp.com/legal/business-solution-terms

### 1.5 Quality rating — VERIFIED (via third parties citing Meta)

- Templates / numbers carry a **quality rating** driven by user feedback signals — blocks, reports, mutes, archives, read rates and engagement — assessed over recent days (one source says the past seven days, weighted by recency).
- Template ratings are shown as **green / yellow / red (or unknown)** in one set of sources; phone-number quality is described as **high / medium / low** in another, and it affects **messaging limits** (how many unique users you may initiate conversations with in a rolling 24 hours).
- A template that falls to the lowest rating is **paused automatically — 3 hours the first time, 6 hours the second, then disabled** (per Meta's template-pausing documentation as cited).
  - Sources: https://www.gtmflowos.com/guides/whatsapp-b2b-sales ; https://abetworks-website.onrender.com/blog/whatsapp-business-api-guide/
- **Meta-official vs third-party distinction:** The pausing durations and rating colours above are third-party summaries of Meta docs. They are consistent across sources, but were **not** read on a Meta page directly in this session.

### 1.6 Click-to-WhatsApp ads — VERIFIED (via third parties citing Meta Help / developer docs)

- Meta's definition (as quoted): ads that click to WhatsApp **"send people that click on your ads directly into conversations with your business on WhatsApp."**
- Requirements: a **WhatsApp Business account** (app or Business Platform) and a **WhatsApp number connected to your Facebook Page or business portfolio**; the number connected to the Page is the number the campaign uses.
- Supported campaign objectives in Ads Manager (per Meta docs as summarised): **Engagement, Leads, Sales and Traffic** (one Help-Centre summary also lists Awareness at the ad level — the developer docs list one fewer, so treat Awareness support as **partially verified / inconsistent across Meta's own pages** as reported).
- Formats: **image, video, carousel, slideshow**. The chat opens with a pre-filled message; Meta's default greeting quoted in sources is "Hello! Can I get more info on this?" and it can be replaced; ice-breakers / greeting-with-button options exist.
- Ads can appear on Facebook, Instagram and WhatsApp placements (per the cited Meta table).
  - Sources: https://terrads.com/blog/click-to-whatsapp-ads ; https://adsap.ai/blog/whatsapp-ads-click-to-whatsapp ; https://chatpalbot.com/guides/how-to-set-up-click-to-whatsapp-ads

### 1.7 WhatsApp catalogs — VERIFIED (via third parties citing WhatsApp Help Center)

- A catalog is a product/service showcase displayed on the business profile; customers can browse items and send an order/cart as a message in chat.
- In the **WhatsApp Business app**: Tools → Catalog → Add new item. Sources citing WhatsApp Help Center state: **up to 500 items**, **up to 10 photos/videos per item**, videos up to **50 MB**, each item needs a **name and country of origin** (price, description, link, code are optional), and **every item is reviewed before it becomes visible** to customers.
- On the **API / Commerce Manager** route, the catalog is created in Meta Commerce Manager and linked to the WhatsApp Business Account; one source (Exotel developer docs) states **only one catalog can be linked to a WhatsApp Business Account at a time**.
- For real estate, a "catalog" item would be a project/unit listing — this is a **practical adaptation**, not a WhatsApp-prescribed real-estate format. **UNVERIFIED** that Meta endorses property listings as catalog items; catalogs must follow the WhatsApp Commerce Policy (cited in sources).
  - Sources: https://chatmitra.com/blog/whatsapp-business-catalog/ ; https://theautomate.ai/blog/whatsapp-catalog/ ; https://developer.exotel.com/docs/whatsapp-support/catalog

### 1.8 Chatbots — PARTIALLY VERIFIED

- **VERIFIED:** Chatbot-style automation on the official platform is built on the **WhatsApp Business Platform / Cloud API + webhooks**: Meta sends webhook events, your system replies via the API, using free-form messages inside the 24-hour window and approved templates outside it. n8n's WhatsApp Trigger / WhatsApp Business Cloud node follows this pattern (see Section 7).
  - Source: https://codebyjawad.com/blog/automating-whatsapp-leads-n8n/
- **VERIFIED (risk):** Unofficial automation that drives the consumer WhatsApp app / WhatsApp Web (e.g. Baileys-style libraries) violates Meta's terms and risks **permanent number bans**, per multiple sources.
  - Sources: https://abetworks-website.onrender.com/blog/whatsapp-business-api-guide/ ; https://ominiflow.com/blog/n8n-whatsapp-integration
- **UNVERIFIED:** Any specific vendor claim about AI chatbot accuracy, response-time or conversion uplift for real estate. Vendor pages in this research made such claims (e.g. show-rate percentages) with no independent evidence — do not reuse them.

### 1.9 Pricing — NOT VERIFIED in this research

- Sources agree Meta charges **per delivered template message** (model in force since 1 July 2025 per one source), with the rate depending on **template category and the recipient's country**. **No India rate is stated in this doc**, because the only India figures found came from a single vendor blog and were not confirmed against Meta's rate card. Check Meta's live pricing page / your BSP before quoting any per-message cost.
  - Sources (model only, not rates): https://contactsphereai.es/en/blog/whatsapp-api-message-templates/ ; https://www.unecast.com/insights/whatsapp-template-categories

---

## 2. Call Flows — IVR, Call Tracking, Missed Calls, Recording Consent (India)

### 2.1 IVR basics — VERIFIED (general definitions from provider-comparison sources)

- **IVR (Interactive Voice Response)** is an automated phone menu that routes callers based on keys pressed (e.g. "Press 1 for Sales, 2 for Support"). Multi-level IVR, virtual numbers, call recording, call routing and CRM integration are the standard feature set offered by Indian cloud-telephony providers.
- A **virtual number** is a business number hosted by the provider (not tied to a SIM); it rings whichever staff phones/laptops are configured and can be shown on outbound calls so customers see one company number.
- **Call tracking** in this context = using distinct virtual numbers per campaign/source so inbound calls can be attributed (one comparison specifically describes MyOperator as used by marketing teams to link calls to Google Ads campaigns).
  - Sources: https://www.acefone.com/blog/virtual-number-providers/?tid=EPjBvtuyxd1D4QtUxzi3Rw_lonS4w0SO3y2 ; https://starleads.in/guides/cloud-telephony-providers-india/ ; https://callerdesk.io/blog/best-ivr-service-india-2026/

### 2.2 Providers used in India — VERIFIED that they offer these services; prices NOT relied on

- **Exotel** — positioned for high-volume, API-led calling; virtual numbers, IVR, number masking, programmable call flows, call recording, CRM/helpdesk integration.
- **Knowlarity** (also referenced as Knowlarity / Servetel in sources — branding varies by source and date; verify current legal/brand name before contracting) — virtual numbers with IVR, call routing, missed-call services, toll-free, voice bots.
- **MyOperator** — targets Indian SMBs; bundles virtual numbers with IVR and call tracking, plus WhatsApp in combined plans per comparisons.
  - Sources: https://www.acefone.com/blog/virtual-number-providers/?tid=EPjBvtuyxd1D4QtUxzi3Rw_lonS4w0SO3y2 ; https://callhippo.com/blog/country/indian-virtual-phone-number-provider ; https://callerdesk.io/blog/best-ivr-service-india-2026/
- **Prices: UNVERIFIED / do not use.** Comparison pages listed differing starting prices for the same providers on different check dates. Get a written quote from the provider; do not quote any figure from this doc.

### 2.3 Missed-call callback norms — UNVERIFIED as a formal norm

- No official / regulator "missed-call callback norm" (e.g. a mandated callback time) was found in this research. What **is** verified: missed-call services are a standard product category in India (Knowlarity is specifically described as offering a missed-call product), and providers offer automated callback workflows and missed-call-to-WhatsApp follow-ups as features.
  - Sources: https://starleads.in/guides/cloud-telephony-providers-india/ ; https://www.onlinecoaching4u.in/best-ai-business-phone-virtual-number-coaching-institutes-india
- Any specific callback SLA (e.g. "call back within X minutes") is an **internal team policy choice — ASSUMED best practice, not a verified external rule.** Do not present one as an industry standard.

### 2.4 Call recording consent in India — VERIFIED as legal-analysis consensus; NOT a single clear statute

This is the most mis-stated topic in vendor content. The careful position from legal-analysis sources:

- **No Indian statute sets an explicit "one-party consent" or "two-party consent" rule for ordinary calls** — those labels come from US wiretap law. In practice, recording a call **you are a participant in** is generally treated as lawful; **intercepting/recording a call between other people** is a different, unlawful category (interception).
- Relevant framework cited by sources: **IT Act 2000** (Section 69 = government interception powers; Section 72 = penalty for unauthorised disclosure of information obtained under the Act), the **Indian Telegraph Act 1885 / Telecommunications Act 2023** (interception regime), **Article 21 right to privacy** (Puttaswamy, 2017), the **DPDP Act 2023**, and admissibility of recordings as electronic evidence under **Bharatiya Sakshya Adhiniyam 2023, Section 63** (certification required). One source notes DPDP's main duties were stated to apply from a future date (13 May 2027 in that source) — **verify current DPDP commencement status before relying on this**.
- Key case cited: **R.M. Malkani v State of Maharashtra (Supreme Court, 1972)** — a recording made with the consent of a participant was held not to breach the Telegraph Act and was accepted as evidence.
- **Business best practice supported by all sources: announce the recording** ("This call may be recorded for quality and training purposes") at the start / in the IVR. It is described as "safer legally and ethically" and standard corporate practice, even though sources differ on whether notification is strictly legally mandated for a participant recording.
  - Sources: https://www.sonexlabs.com/blog/is-call-recording-legal-india ; https://www.apnilaw.com/legal-articles/is-recording-a-phone-call-legal-in-india/ ; https://bnblegal.com/article/call-recording-legal-in-india/
- **This section is general information, not legal advice.** For a production call-recording setup, get an Indian lawyer's sign-off.

---

## 3. Lead Qualification & Scoring for Real Estate

### 3.1 BANT framework — VERIFIED (framework definition and real-estate adaptation)

- **BANT = Budget, Authority, Need, Timeline**, a sales qualification methodology widely attributed to **IBM**. It was built for B2B sales and is adapted for real estate as follows (consistent across sources):
  - **Budget →** price range / EMI comfort, down-payment readiness, and **loan pre-approval status** (sources call pre-approval one of the strongest single predictors of near-term readiness).
  - **Authority →** the full decision unit — spouse, family members, co-buyer — not just the person enquiring. In Indian home-buying the decision-maker is very often not the person you are talking to.
  - **Need →** concrete must-haves / deal-breakers (e.g. ready-to-move vs under-construction, distance to school/work, configuration 2/3/4 BHK).
  - **Timeline →** move-in / purchase horizon; sources use bands such as **within 3 months = hot, 3–12 months = warm, 12+ months / "just exploring" = cold** in one India-focused scoring matrix.
  - Sources: https://drawmagic.in/blog/3237-qualify-buyer-leads-real-estate-agent ; https://www.ventixai.com/blog/real-estate-lead-qualification-guide ; https://televistaleadgeneration.com/blog/2025/06/17/qualify-leads-first-call-bant-framework-real-estate/

### 3.2 Real-estate-specific qualification criteria — VERIFIED (as published frameworks)

One detailed guide lists **five** real-estate criteria: (1) budget & price range, (2) timeline, (3) motivation, (4) financing / pre-approval, (5) location fit (is the target area realistic for the budget, and do you serve it?).
- Source: https://www.ventixai.com/blog/real-estate-lead-qualification-guide

### 3.3 Scoring models — PARTIALLY VERIFIED

- **VERIFIED as published examples (not standards):** point models exist in vendor/guide content, e.g. 25 points per BANT dimension, with bands like Hot 80+, Warm 50–79, Cold <50 in one AI-qualification guide. These are **that author's model**, not an industry standard.
  - Source: https://edesy.in/ai-voice-assistant/blog/ai-voice-lead-qualification-guide
- **Luxury Gurgaon/NCR adaptation (ASSUMED / practitioner's design — label as such if used):** For luxury inventory, the signals that matter most operationally are: budget band stated in ₹ crore and matching the project's ticket size; specific location/corridor preference (e.g. Golf Course Road, Dwarka Expressway, SPR); configuration + ready-vs-under-construction preference; self-use vs investment; loan/pre-approval or self-funded status; decision-unit involvement; and timeline. Weighting and hot/warm/cold cut-offs are a **team decision — no verified external standard exists**.

### 3.4 Speed-to-lead claims — UNVERIFIED

- Vendor content in this research quoted response-time/conversion multipliers (e.g. "<5 minutes = 9x"). The underlying studies were not verified from primary sources here, and one source itself flagged a cited study as old and not real-estate-specific. **Do not quote speed-to-lead statistics to clients without a primary source.**

---

## 4. Listing Creation + RERA (Haryana / HARERA)

### 4.1 No advertising before project registration — VERIFIED (RERA Act, as cited)

- **Section 3(1), Real Estate (Regulation and Development) Act, 2016:** a promoter may **not advertise, market, book, sell or offer for sale** any plot, apartment or building in a real estate project **without first registering the project** with the Authority.
- **Section 3(2) exemptions** exist (sources summarise the common thresholds: projects where land area does **not exceed 500 sq m** or number of apartments does **not exceed 8**, plus renovation/repair and completed projects with completion certificate — read the Act text for the exact wording before relying on an exemption).
- **Section 2(b)** defines "advertisement" broadly — any notice, circular, document or publicity in any form. HARERA Gurugram's directions expressly treat **social media, SMS and email** as advertising, and a **model/sample apartment as an advertisement**.
  - Sources: https://www.royalvente.com/guides/check-a-gurugram-project-on-harera ; https://www.realvibe.in/blog/rera-compliance-real-estate-marketing-advertising ; https://mypropertypoint.com/blog/haryana-rera-advertisement-guidelines-gurugram-2026

### 4.2 Registration number + Authority website on every ad — VERIFIED

- **Section 11(2), RERA Act:** an advertisement or prospectus must **prominently mention the Authority's website address and include the project's registration number**.
- **HARERA Gurugram Directions No. 3/RERA GGM Directions 2021** (issued Feb 2021; published in the Haryana Government Gazette 9 Mar 2021, per sources) prescribe execution:
  - Registration number + website (**www.haryanarera.gov.in**) in **bold letters at the top-right** of the advertisement, legible, across print, e-paper, websites, brochures/leaflets and outdoor hoardings (easily readable on large formats).
  - **Radio / TV / video / streaming:** the **abridged registration number must be spoken clearly**, along with the website.
  - Ads must be **truthful and based on facts disclosed to the Authority**, without exaggeration/misinterpretation (Section 12 territory).
  - One source states promoters must **submit a copy of any brochure/prospectus to the Authority at least 7 days before printing/circulation** — this specific 7-day point comes from a single secondary summary; **verify it in the Directions text before treating it as a hard deadline**.
  - The promoter is liable for its ads and cannot shift liability to an advertising agency (per the Royal Vente summary of the Directions).
  - Sources: https://mypropertypoint.com/blog/haryana-rera-advertisement-guidelines-gurugram-2026 ; https://www.royalvente.com/guides/check-a-gurugram-project-on-harera ; https://www.realvibe.in/blog/rera-compliance-real-estate-marketing-advertising
- **Automation implication (practical):** Every automated creative, WhatsApp template, landing page and listing for a Gurgaon project must carry the project's HARERA registration number + haryanarera.gov.in prominently (top-right, bold, per the Directions) — build this into the template/checklist, not as an afterthought. Resale/secondary listings and non-RERA-scope inventory need separate legal checking — **do not assume the same display rule or exemption without advice**.

### 4.3 Two Haryana benches — VERIFIED

- Haryana has **two RERA authorities/benches: HARERA Gurugram** (Gurugram district) and **HARERA Panchkula** (rest of Haryana). A project or agent may appear under either depending on when/where it was registered — check both before concluding something is unregistered.
  - Sources: https://www.royalvente.com/guides/check-a-gurugram-project-on-harera ; https://www.magicbricks.com/blog/rera-haryana-registration-hrera/125476.html

### 4.4 How to verify a project — VERIFIED (official portal)

- Go to **haryanarera.gov.in**, choose the Gurugram authority, open **Registered Projects**, and search by project name / promoter / registration number (no login needed for a basic search, per sources). On the project record, check: registration certificate number (must match the number on the ad/brochure/agreement), validity/status (watch for "lapsed", "suspended", "in abeyance"), promoter name, declared completion date.
- **Official agents list fetched directly in this research:** https://haryanarera.gov.in/admincontrol/registered_agents/2 — it lists, per agent: Registration Certificate No., Agent Name, District, Category (Company / Proprietorship / Individual / etc.), Certificate Issuing Date and Certificate Expiry Date, with a viewable certificate. **Check expiry dates — many early registrations shown have already expired.**
  - Sources: https://haryanarera.gov.in/admincontrol/registered_agents/2 ; https://ramayahomes.in/blog/how-to-check-hrera-registration-in-gurugram ; https://optimalrealty.in/how-to-check-rera-registered-project

### 4.5 Agent registration — VERIFIED

- A **real estate agent must be registered** with the Authority to facilitate sale/purchase of units in registered projects, and must **quote the registration number in every sale** (per sources summarising the Act). Verify any channel partner / dealer on the HARERA **Registered Agents** list before they market a project.
- Other Act points cited in sources: a promoter may not take **more than 10% of the cost** of an apartment/plot before executing and registering a written agreement for sale; **70% of amounts collected** must be kept in a separate/escrow account for the project (the 70% figure appears in a secondary guide summary — verify in the Act, Section 4(2)(l)(D), before quoting).
  - Sources: https://www.royalvente.com/guides/check-a-gurugram-project-on-harera ; https://www.prooperty.com/blog/rera-registration-haryana-local-process-and-project-guide

### 4.6 Penalties — PARTIALLY VERIFIED

- One secondary guide states failure-to-register fines of **up to 10% of total project cost**. This matches the commonly cited Section 59 penalty structure, but it was **not read from the Act text in this session** — mark as **UNVERIFIED here; check Sections 59–61 of the Act** before quoting any penalty.

---

## 5. Property Photo Standards (Indian Portals)

### 5.1 Magicbricks — VERIFIED (portal's published help guidance, via secondary summaries)

- Accepted formats: **JPG, GIF, BMP, PNG**; **maximum file size 4 MB**; **minimum dimensions 600 × 400 pixels**.
- Photos should **match the property type** in the listing. Rejection guidance flags: **contact numbers, email, names, addresses, websites, watermarks and company names in photos; human figures; animation; blurred / poor-quality images; duplicate images across properties**. (Project name is allowed on floor-plan / master-plan / location-map images, per the same guidance summary.)
- Photos are categorised (bedroom, bathroom, kitchen, etc.), screened, and — per one summary — approved photos may go live **within 24 hours**.
  - Sources: https://geekchamp.com/how-to-generate-real-estate-listing-images-from-html-for-indian-property-portals/ ; http://umatechnology.org/how-to-generate-real-estate-listing-images-from-html-for-indian-property-portals/

### 5.2 Housing.com — PARTIALLY VERIFIED

- A Housing.com support article (dated 23 Nov 2023 in sources) describes: adding images in the listing edit area, a **self-verification process for real images**, shooting in **landscape orientation (except bathrooms)**, and a **quality review** — rejected images are not shown on the site.
- **No numeric format / size / resolution limits** were established from that article. Confirm current rules in the live upload interface.
  - Sources: https://geekchamp.com/how-to-generate-real-estate-listing-images-from-html-for-indian-property-portals/ ; https://listingphotostudio.com/photo-requirements/india-property-portals

### 5.3 99acres — UNVERIFIED

- **No authoritative public photo specification for 99acres was found.** One checked source states 99acres (and NoBroker) do **not publish listing-photo size rules on public help pages** that they could find, with detailed guidelines appearing in the upload flow itself. **Do not apply Magicbricks' 4 MB / 600×400 figures to 99acres.**
  - Source: https://listingphotostudio.com/photo-requirements/india-property-portals

### 5.4 Practical photo guidance — ASSUMED / UNVERIFIED (general craft advice, not portal rules)

- Landscape, well-lit, decluttered, wide-angle interior shots; a full shot list (living, kitchen, each bedroom/bathroom, balcony, building exterior/entrance, parking, amenities); no text/watermarks on images. These are widely repeated practitioner recommendations (e.g. the Pune guide below) — useful, but **not verified portal requirements**, and any inquiry-uplift statistics in such guides (e.g. "3–5x more inquiries") are **UNVERIFIED**.
  - Source (practitioner guide): https://punerealtyhub.com/blog/pune-property-photography-listing-tips

---

## 6. Site-Visit Scheduling, CRM Sync, Payment / Booking Follow-ups

### 6.1 What is verifiable — product capability, not "norms"

There is **no published industry "norm"** for site-visit scheduling, reminder cadence or booking follow-up in India that could be verified from an authoritative source in this research. What can be verified is **capability** — that mainstream tooling supports the full flow:

- **VERIFIED (official n8n template, Section 7):** an automated flow can check Google Calendar availability, propose viewing slots, create a tentative calendar event, send the slots by WhatsApp template, and log everything to HubSpot + Google Sheets.
  - Source: https://n8n.io/workflows/19147-qualify-property-enquiries-with-openai-and-book-viewings-via-google-calendar-whatsapp-and-hubspot/
- **VERIFIED (vendor capability claims only):** Indian WhatsApp-automation vendors for real estate describe site-visit booking inside chat, calendar sync, automated reminders, brochure/floor-plan delivery, and two-way CRM sync with **HubSpot, Zoho CRM, LeadSquared, Salesforce, Sell.Do** and Google Sheets. These are **vendor marketing claims about their own products** — plausible and consistent, but not independently verified, and their performance statistics (show-rate %, response times) are **UNVERIFIED and must not be reused**.
  - Sources: https://www.waapibox.com/solutions/realestate/ ; https://bymdigital.com/whatsapp-automation-navi-mumbai ; https://www.atozmarketingkit.in/whatsapp-api-real-estate.html

### 6.2 Recommended operating pattern — ASSUMED / practitioner's design (label as such)

The following is a sensible design synthesis, **not** a verified external standard:
1. Lead captured (portal / Meta lead ad / click-to-WhatsApp / website) → webhook into CRM within minutes; auto-assign to a sales owner.
2. Instant WhatsApp acknowledgement using an approved template if outside the service window; brochure + location pin + 2–3 proposed visit slots inside the conversation.
3. Visit confirmed → calendar event for both buyer and assigned salesperson; reminder template before the visit (utility-style, tied to the specific booking); missed-visit → reschedule flow, not a generic broadcast.
4. Every touch (call recording link, WhatsApp thread outcome, visit outcome) logged against the contact/deal in HubSpot/Zoho — single source of truth, no parallel spreadsheets as the system of record.
5. Booking stage → payment-schedule follow-ups tied to the specific buyer's agreement milestones (utility pattern), never mixed with promotions in the same template (that would make it Marketing — see 1.1).
6. RERA check before any of the above is switched on for a project: registration number on the landing page, brochure and templates (Section 4.2).

### 6.3 HubSpot / Zoho specifics — PARTIALLY VERIFIED

- **VERIFIED:** n8n has built-in nodes for **HubSpot** (create/update contacts, deals, engagements) and **Zoho CRM** (create/upsert leads, contacts, deals) per integration summaries, and the official-library real-estate template upserts HubSpot contacts with custom properties (readiness score, verdict, summary, matched properties).
  - Sources: https://www.cognyx.ai/use-cases/ai-automation-real-estate-lead-follow-up ; https://n8n.io/workflows/19147-qualify-property-enquiries-with-openai-and-book-viewings-via-google-calendar-whatsapp-and-hubspot/
- **UNVERIFIED here:** the exact current feature set / pricing of any HubSpot–WhatsApp or Zoho–WhatsApp native integration. Check the CRM's own marketplace listing before committing.

---

## 7. n8n Automation Options for Real Estate

### 7.1 Official-library real-estate template — VERIFIED (fetched directly from n8n.io)

**"Qualify property enquiries with OpenAI and book viewings via Google Calendar, WhatsApp, and HubSpot"** — free template on n8n.io:
- **Trigger:** POST **webhook** locked with Header Auth.
- **Qualification:** normalises the payload (name, email, E.164 phone, message), uses **OpenAI** to extract budget, bedrooms, areas, finance/chain status and a **readiness score**, with manual-review fallback if AI fails.
- **Matching:** reads properties from **Google Sheets**, scores listings against the brief, picks up to 3 matches, sets a verdict: **VIEWING / NURTURE / WATCH / UNSCORED**.
- **Viewing flow:** if VIEWING — checks **Google Calendar** availability for the next week, proposes **two free slots within working hours**, creates a tentative calendar event.
- **WhatsApp:** if enabled and a phone number is present, sends proposed slots via a **WhatsApp Business template message** (requires WhatsApp Business Cloud account + approved template).
- **CRM + logging:** upserts a **HubSpot** contact (requires custom properties: `applicant_readiness_score`, `applicant_verdict`, `applicant_summary`, `matched_property_references`), posts a summary to **Slack**, appends the enquiry to a **Google Sheets** log.
- **Requirements (as stated on the page):** n8n **2.22.0 or later**; credentials for OpenAI, Google Sheets/Calendar (OAuth2), HubSpot (app token), Slack, WhatsApp Business Cloud. Price: **free (0 EUR)**; rating shown 4.6/5 (27 ratings) at fetch time.
  - Source (fetched directly): https://n8n.io/workflows/19147-qualify-property-enquiries-with-openai-and-book-viewings-via-google-calendar-whatsapp-and-hubspot/

### 7.2 Other real-estate templates on n8n.io — VERIFIED (existence, from n8n.io listings)

- "Qualify and route real estate leads from web and WhatsApp to HubSpot with DeepSeek and Gmail" (listed under an n8n creator profile and in the lead-generation category pages).
- Category listings also show property-enquiry scoring/routing variants (Groq/Sheets/Gmail; OpenAI/PostgreSQL/Gmail/Slack; Typeform/Groq/Airtable; Claude/Sheets). These are **community templates listed on n8n.io** — existence is verified; quality/fit is **not** endorsed here.
  - Sources: https://n8n.io/creators/divyanshugupta/ ; https://www-staging.n8n.io/workflows/categories/lead-generation/16/

### 7.3 Core n8n building blocks — VERIFIED (via docs-summarising sources + the template above)

- **WhatsApp Business Cloud node + WhatsApp Trigger** exist in n8n; alternatively a generic **Webhook** node pair can handle Meta's verification handshake (GET `hub.challenge` / verify token) and POST events, with replies sent via HTTP Request to the Graph API.
- **HubSpot node** (create/update contact), **Google Sheets node** (append/update row), **Google Calendar**, **Gmail**, **Slack**, **Facebook Lead Ads Trigger**, and generic **Webhook / HTTP Request / Code / IF-Switch** nodes are the standard kit for: lead capture → CRM, instant enquiry reply, appointment reminders, lead enrichment.
- Operational gotcha verified in sources: n8n Webhook nodes have a **Test URL and a Production URL** — automations must use the Production URL and the workflow must be published/active, or leads silently stop flowing.
  - Sources: https://www.shahrukhmajeed.com/blog/n8n-workflow-examples-and-templates ; https://codebyjawad.com/blog/automating-whatsapp-leads-n8n/

### 7.4 n8n pricing / hosting — NOT VERIFIED here

- Third-party pages quoted n8n Cloud tiers and "self-hosted Community edition is free" — these were **not checked on n8n's own pricing page in this session**. Verify current pricing on n8n.io before budgeting. Do not quote the figures from secondary blogs.
  - Source (unverified figures, for orientation only): https://www.cognyx.ai/use-cases/ai-automation-real-estate-lead-follow-up

### 7.5 Suggested starter stack for a Gurgaon luxury marketer — ASSUMED / design recommendation

1. Meta Lead Ads / click-to-WhatsApp → n8n Webhook → dedupe + phone normalisation (E.164) → HubSpot/Zoho upsert + Google Sheets log.
2. Instant WhatsApp acknowledgement (approved template) → BANT-style qualification questions in chat → readiness score + verdict fields in CRM.
3. VIEWING verdict → Calendar slot proposal → WhatsApp template with slots → confirmation + reminder flow.
4. Call layer (Exotel/Knowlarity/MyOperator) → call outcome + recording link pushed to the same CRM contact via webhook/API.
5. Weekly quality check: WhatsApp quality rating + template status in WhatsApp Manager; HARERA number check on every new creative before it enters a template.

---

## Verified vs Assumed — Summary Table

| # | Claim / Topic | Status | Key source |
|---|---|---|---|
| 1 | WhatsApp templates have 3 categories (Marketing / Utility / Authentication); Meta can re-categorise | VERIFIED (via sources citing Meta) | dev.to / unecast.com (citing Meta Template categorization) |
| 2 | Authentication templates: OTP only, no URLs/media/emojis, 15-char parameters, OTP button required | VERIFIED (via sources citing Meta) | omni.z-api.io ; unecast.com |
| 3 | Template approval required before sending; review can take up to 24 hours | VERIFIED (via sources citing Meta) | unecast.com |
| 4 | 24-hour customer service window; free-form inside, templates only outside; resets on user message | VERIFIED (via sources citing Meta) | gtmflowos.com ; infiq.in |
| 5 | Opt-in: number + permission required; business owns opt-in method; honour opt-outs | VERIFIED (quoted WhatsApp Business Messaging Policy) | gtmflowos.com |
| 6 | Quality rating from blocks/reports/engagement; low-rated templates paused 3h → 6h → disabled | VERIFIED (via sources citing Meta) — not read on Meta directly | gtmflowos.com |
| 7 | Click-to-WhatsApp ads: Page-linked WhatsApp number required; Engagement/Leads/Sales/Traffic objectives; image/video/carousel/slideshow | VERIFIED (via sources citing Meta) | terrads.com ; adsap.ai |
| 8 | WhatsApp catalog: up to 500 items (app), 10 media/item, review before visible, one catalog per WABA (API) | VERIFIED (via sources citing WhatsApp Help Center) | chatmitra.com ; developer.exotel.com |
| 9 | WhatsApp per-message India pricing | **NOT VERIFIED — no rate stated in this doc** | — |
| 10 | IVR / virtual number / call-tracking definitions; Exotel, Knowlarity, MyOperator offer them in India | VERIFIED (provider comparisons) | acefone.com ; callerdesk.io |
| 11 | Provider prices (Exotel / Knowlarity / MyOperator) | **UNVERIFIED — figures conflicted across sources; get quotes** | — |
| 12 | Any mandated missed-call callback time norm in India | **UNVERIFIED — no such norm found** | — |
| 13 | Call recording: participant recording generally lawful; interception unlawful; no statutory one/two-party rule; announcement is best practice | VERIFIED (legal-analysis consensus; not legal advice) | sonexlabs.com ; apnilaw.com |
| 14 | BANT = Budget, Authority, Need, Timeline (IBM); real-estate adaptation incl. loan pre-approval + decision unit | VERIFIED (published frameworks) | drawmagic.in ; ventixai.com |
| 15 | Specific lead-score cut-offs (e.g. Hot 80+) | ASSUMED — individual authors' models, not standards | edesy.in |
| 16 | Speed-to-lead conversion multipliers | **UNVERIFIED — do not quote** | — |
| 17 | RERA §3: no advertising before project registration; §2(b) broad ad definition incl. social/SMS/email per HARERA | VERIFIED (Act, via sources) | royalvente.com ; realvibe.in |
| 18 | RERA §11(2) + HARERA GGM Directions 2021: reg. no. + haryanarera.gov.in bold, top-right; spoken abridged no. on AV ads | VERIFIED (via sources citing the Directions) | mypropertypoint.com |
| 19 | HARERA has Gurugram + Panchkula benches; projects & agents verifiable on haryanarera.gov.in | VERIFIED (official portal fetched) | haryanarera.gov.in/admincontrol/registered_agents/2 |
| 20 | Agents must be HARERA-registered and quote reg. no. in every sale | VERIFIED (via sources) | royalvente.com |
| 21 | Brochure-to-Authority 7-day submission; 70% escrow figure; 10%-of-project-cost penalty | PARTIALLY VERIFIED — single secondary sources; check Act/Directions text | mypropertypoint.com ; prooperty.com |
| 22 | Magicbricks photos: JPG/GIF/BMP/PNG, max 4 MB, min 600×400, no watermarks/contact info in photos | VERIFIED (portal help, via summaries) | geekchamp.com |
| 23 | Housing.com photos: landscape (except bathrooms), real-image self-verification, quality review; no numeric limits published | PARTIALLY VERIFIED (2023 support article) | geekchamp.com ; listingphotostudio.com |
| 24 | 99acres photo specifications | **UNVERIFIED — none published publicly per checked source** | listingphotostudio.com |
| 25 | Site-visit scheduling / follow-up "norms" or vendor show-rate statistics | **UNVERIFIED — capability verified, norms/stats not** | waapibox.com (vendor claims) |
| 26 | n8n official-library template: webhook → OpenAI qualification → Sheets matching → Calendar slots → WhatsApp template → HubSpot upsert | VERIFIED (fetched from n8n.io) | n8n.io/workflows/19147-… |
| 27 | n8n has WhatsApp Business Cloud, HubSpot, Zoho CRM, Google Sheets, Webhook nodes | VERIFIED (template + integration summaries) | n8n.io ; cognyx.ai |
| 28 | n8n Cloud pricing tiers | **NOT VERIFIED on n8n.io in this session** | — |

---

## All Sources Consulted

**WhatsApp / Meta (via citing sources):**
- https://dev.to/wabbin/who-decides-a-whatsapp-templates-category-what-meta-checks-and-what-to-handle-in-code-52lc
- https://omni.z-api.io/academy/articles/whatsapp-template-categories-marketing-utility-authentication/
- https://www.unecast.com/insights/whatsapp-template-categories
- https://contactsphereai.es/en/blog/whatsapp-api-message-templates/
- https://www.gtmflowos.com/guides/whatsapp-b2b-sales
- https://www.infiq.in/messaging-policy
- https://abetworks-website.onrender.com/blog/whatsapp-business-api-guide/
- https://terrads.com/blog/click-to-whatsapp-ads
- https://adsap.ai/blog/whatsapp-ads-click-to-whatsapp
- https://chatpalbot.com/guides/how-to-set-up-click-to-whatsapp-ads
- https://chatmitra.com/blog/whatsapp-business-catalog/
- https://theautomate.ai/blog/whatsapp-catalog/
- https://developer.exotel.com/docs/whatsapp-support/catalog
- https://www.whatsapp.com/legal/messaging-policy (listed inside a source; not fetched directly)

**Calls / India:**
- https://www.acefone.com/blog/virtual-number-providers/?tid=EPjBvtuyxd1D4QtUxzi3Rw_lonS4w0SO3y2
- https://starleads.in/guides/cloud-telephony-providers-india/
- https://callerdesk.io/blog/best-ivr-service-india-2026/
- https://callhippo.com/blog/country/indian-virtual-phone-number-provider
- https://www.sonexlabs.com/blog/is-call-recording-legal-india
- https://www.apnilaw.com/legal-articles/is-recording-a-phone-call-legal-in-india/
- https://bnblegal.com/article/call-recording-legal-in-india/

**Lead qualification:**
- https://drawmagic.in/blog/3237-qualify-buyer-leads-real-estate-agent
- https://www.ventixai.com/blog/real-estate-lead-qualification-guide
- https://televistaleadgeneration.com/blog/2025/06/17/qualify-leads-first-call-bant-framework-real-estate/
- https://edesy.in/ai-voice-assistant/blog/ai-voice-lead-qualification-guide

**RERA / HARERA:**
- https://haryanarera.gov.in/admincontrol/registered_agents/2 (official, fetched directly)
- https://www.royalvente.com/guides/check-a-gurugram-project-on-harera
- https://mypropertypoint.com/blog/haryana-rera-advertisement-guidelines-gurugram-2026
- https://www.realvibe.in/blog/rera-compliance-real-estate-marketing-advertising
- https://www.prooperty.com/blog/rera-registration-haryana-local-process-and-project-guide
- https://ramayahomes.in/blog/how-to-check-hrera-registration-in-gurugram
- https://optimalrealty.in/how-to-check-rera-registered-project
- https://www.magicbricks.com/blog/rera-haryana-registration-hrera/125476.html

**Portals / photos:**
- https://geekchamp.com/how-to-generate-real-estate-listing-images-from-html-for-indian-property-portals/
- http://umatechnology.org/how-to-generate-real-estate-listing-images-from-html-for-indian-property-portals/
- https://listingphotostudio.com/photo-requirements/india-property-portals
- https://punerealtyhub.com/blog/pune-property-photography-listing-tips

**Site visits / CRM (vendor capability claims):**
- https://www.waapibox.com/solutions/realestate/
- https://bymdigital.com/whatsapp-automation-navi-mumbai
- https://www.atozmarketingkit.in/whatsapp-api-real-estate.html

**n8n:**
- https://n8n.io/workflows/19147-qualify-property-enquiries-with-openai-and-book-viewings-via-google-calendar-whatsapp-and-hubspot/ (fetched directly)
- https://n8n.io/creators/divyanshugupta/
- https://www-staging.n8n.io/workflows/categories/lead-generation/16/
- https://www.cognyx.ai/use-cases/ai-automation-real-estate-lead-follow-up
- https://codebyjawad.com/blog/automating-whatsapp-leads-n8n/
- https://www.shahrukhmajeed.com/blog/n8n-workflow-examples-and-templates
- https://zeegrowth.com/use-cases/n8n-for-real-estate/

*End of research doc — 7 December 2026. Re-verify time-sensitive items (Meta pricing, template rules, DPDP commencement, portal upload specs, provider pricing, HARERA directions) against the primary source before production use.*
