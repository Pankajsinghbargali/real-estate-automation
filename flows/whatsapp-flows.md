# WhatsApp Automation Flows — Luxury Real Estate, Gurgaon / NCR

**For:** Pankaj Singh — Luxury Real Estate Marketing, Gurgaon / NCR
**WhatsApp Business:** +91 86077 45499
**Instagram:** @pankajsinghbargali
**CRM:** HubSpot / Zoho CRM
**Ad Channels:** Meta Ads, Google Ads

> **How to use this document**
> Every flow follows the same structure: **Trigger → Steps → Message Templates → CRM Action → Exit Condition**.
> Nothing in these templates invents a price, project, RERA number or offer. Always fill the placeholders from the actual project sheet before sending.
>
> **Placeholders used throughout:**
> `{{lead_name}}` `{{project_name}}` `{{location}}` `{{price}}` `{{rera_no}}` `{{bhk_config}}` `{{visit_date}}` `{{visit_time}}` `{{budget_range}}` `{{brochure_link}}` `{{location_link}}` `{{advisor_name}}`

---

## 1. Welcome Flow — New Lead From Any Source

**Trigger**
- Lead created from Meta Ads, Google Ads, Instagram DM, website form, walk-in, referral, or manual CRM entry.
- Lead has a valid mobile number and has given WhatsApp opt-in (see Section 10).

**Steps**
1. Send welcome message within 5 minutes of lead creation (working hours) or at the start of the next working window.
2. Introduce who is speaking, why you are messaging, and what happens next.
3. Ask one simple opening question — do not start the full qualification in the first message.
4. Wait for reply. If no reply in 4 hours, send one soft nudge (same day, within the 24-hour window).
5. On reply, move the lead into the Lead Capture Flow (Section 2).

**Message Templates**

*Template 1 — Welcome (Hinglish, utility/service tone):*
> Namaste {{lead_name}} ji, main {{advisor_name}} bol raha hoon, Pankaj Singh ki team se — Gurgaon / NCR mein luxury properties ke liye aapne enquiry ki thi.
>
> Main aapko sirf wahi options bhejunga jo aapke budget aur location se match karte hain, faltu spam nahi hoga.
>
> Bas ek chhota sa sawal — aap apne liye ghar dekh rahe hain ya investment ke liye?

*Template 1 — Welcome (English version):*
> Hello {{lead_name}}, this is {{advisor_name}} from Pankaj Singh's team. You enquired about luxury properties in Gurgaon / NCR.
>
> I will only share options that match your budget and preferred location — no spam, I promise.
>
> One quick question to start: are you looking for a home for yourself, or for investment?

*Template 2 — No-reply nudge (after 4 hours, same day):*
> {{lead_name}} ji, bas confirm kar raha tha ki mera pehla message mil gaya. Jab free hon, bas "Self use" ya "Investment" reply kar dijiye — usi hisaab se main options shortlist kar dunga.

**CRM Action**
- Create / update contact in HubSpot or Zoho: name, mobile, source, campaign name, first-touch date.
- Set Lead Status = `New`, Lead Stage = `Welcome Sent`.
- Log the welcome template name and send time in the activity timeline.
- Assign owner = Pankaj Singh or the assigned advisor.

**Exit Condition**
- Lead replies → exit to Lead Capture Flow.
- Lead replies STOP / not interested → exit to Opt-Out Handling (Section 10).
- No reply after the nudge + 24 hours → exit to Day 1 follow-up in Section 6 (do not keep messaging inside a closed window without a template message).

---

## 2. Lead Capture Flow — Qualification, One Question at a Time

**Trigger**
- Lead replies to the Welcome Flow, or clicks a WhatsApp ad / button and starts a chat.

**Steps**
Ask in this exact order, **one question per message**. Wait for the answer before asking the next. If the lead answers two things in one message, save both and skip ahead.

1. Purpose (self use / investment) — usually already answered in the Welcome Flow.
2. Name confirmation (if not already known from the form).
3. Budget range.
4. Preferred location.
5. Configuration (BHK).
6. Timeline to buy.
7. Summary confirmation message, then hand over to the Project Enquiry Flow or a call.

**Message Templates**

*Step — Budget:*
> Samajh gaya, dhanyavaad. Budget ke liye ek idea de dijiye — aap kis range mein comfortable hain? Example ke liye: {{budget_range}} ke aas-paas, ya usse upar / neeche? Exact figure ki zaroorat nahi, ek range kaafi hai.

*Step — Location:*
> Perfect. Location mein aapki pehli pasand kya hai — Gurgaon mein koi specific sector / road, ya Delhi / Noida side bhi chalega? Agar koi area fix nahi hai to bas "open" likh dijiye.

*Step — Configuration (BHK):*
> Aur ghar mein kitne rooms chahiye honge — 3 BHK, 4 BHK, ya usse bada? Family size ke hisaab se jo sahi lage, wahi bata dijiye.

*Step — Timeline:*
> Last sawal — aap kab tak decide karne ka soch rahe hain? Is month, agle 2–3 months mein, ya abhi sirf research phase mein hain? Teeno hi bilkul theek hain, main bas usi speed se help karunga.

*Step — Summary confirmation:*
> Bahut badhiya, {{lead_name}} ji. Main note kar raha hoon:
> • Purpose: {{purpose}}
> • Budget range: {{budget_range}}
> • Location: {{location}}
> • Configuration: {{bhk_config}}
> • Timeline: {{timeline}}
>
> Agar kuch galat hai to bata dijiye, warna main iske hisaab se best matching options shortlist karke bhejta hoon.

**CRM Action**
- Update fields: Purpose, Budget Range, Preferred Location, BHK, Timeline, Decision Stage.
- Set Lead Status = `Qualifying` while questions are open, then `Qualified` after the summary is confirmed.
- Add a note with the lead's exact words for budget and timeline — do not paraphrase numbers.

**Exit Condition**
- All five data points captured and summary confirmed → exit to Project Enquiry Flow (Section 3) or book a qualification call.
- Lead stops replying mid-flow → pause, resume once with a single reminder after 24 hours using an approved template; then exit to Follow-Up Sequence (Section 6).
- Lead says budget / requirement is outside the luxury segment served → politely close, mark `Not a Fit — Segment`, and offer to stay in touch (no false promises of inventory you do not have).

---

## 3. Project Enquiry Flow — Specific Project

**Trigger**
- Lead asks about a specific project from an ad, Instagram post, listing, or referral.
- Project details are pre-filled from the verified project sheet before this flow starts.

**Steps**
1. Acknowledge the specific project by name — never send a generic reply to a specific question.
2. Share a short, factual project snapshot using placeholders filled from the project sheet.
3. Offer the brochure (Section 4) and a site visit (Section 5) as the two clear next steps.
4. Answer basic questions in chat; for negotiation, payment plans or availability promises, move to a call — never commit figures on WhatsApp that are not on the project sheet.

**Message Templates**

*Template — Project snapshot (Hinglish):*
> {{lead_name}} ji, {{project_name}} ke baare mein jaankari ye rahi:
> • Location: {{location}}
> • Configuration: {{bhk_config}}
> • Price: {{price}} *(project sheet ke hisaab se, final confirmation site visit / call par milega)*
> • RERA No.: {{rera_no}}
>
> Main aapko iska brochure bhej dun? Aur agar aap chahein to {{visit_date}} ko ek site visit bhi plan kar sakte hain — bina kisi obligation ke.

*Template — Project snapshot (English):*
> {{lead_name}}, here are the details for {{project_name}}:
> • Location: {{location}}
> • Configuration: {{bhk_config}}
> • Price: {{price}} *(as per the project sheet; final confirmation on a call / site visit)*
> • RERA No.: {{rera_no}}
>
> Shall I send you the brochure? If you would like, we can also plan a site visit on {{visit_date}} — with no obligation at all.

**CRM Action**
- Create a Deal / Opportunity linked to `{{project_name}}`.
- Set Deal Stage = `Project Enquired`.
- Log which project, which creative / ad the lead came from, and the exact snapshot version sent.

**Exit Condition**
- Lead accepts brochure → Brochure Share Flow (Section 4).
- Lead accepts visit → Site-Visit Booking Flow (Section 5).
- Lead asks to compare with another project → stay in this flow, send the second project's snapshot in the same format, and log both projects on the deal.
- Lead goes silent → Follow-Up Sequence (Section 6).

---

## 4. Brochure Share + Follow-Up After Brochure

**Trigger**
- Lead says yes to the brochure, clicks "Get Brochure", or asks for details / PDF / floor plans.

**Steps**
1. Send the brochure PDF / link immediately — do not make the lead wait or ask again.
2. Add one line telling the lead what to look at first (layout, location page, payment-plan page) — without inventing anything that is not in the brochure.
3. Follow up after 24 hours with a question about one specific page / feature.
4. Follow up after 72 hours with an invitation to a site visit or a short call.
5. If still no response, hand over to the standard Follow-Up Sequence (Section 6).

**Message Templates**

*Template — Brochure send:*
> {{lead_name}} ji, {{project_name}} ka brochure bhej raha hoon: {{brochure_link}}
>
> Isme location, layouts aur project details sab kuch hai. Khaas taur par floor plan wala page dekhiyega — {{bhk_config}} ka layout aapki requirement se match karta hai ya nahi, ye wahi se clear hoga.
>
> Koi sawal ho to yahin pooch lijiye, main jawab dunga.

*Template — Follow-up after 24 hours:*
> {{lead_name}} ji, brochure dekhne ka time mila? Ek sawal tha — floor plan mein aapko sabse important kya laga: bada living area, zyada balconies, ya servant / study room jaisi extra space? Isse main aapko sahi unit type suggest kar paunga.

*Template — Follow-up after 72 hours:*
> Brochure mein photo aur plan ek idea dete hain, lekin actual feel site par hi aata hai. Agar aap chahein to {{visit_date}} {{visit_time}} par ek short site visit rakhte hain — main khud saari details wahan clear kar dunga. Chalega?

**CRM Action**
- Log brochure name / version and send timestamp; set Deal Stage = `Brochure Shared`.
- Create two follow-up tasks: +24 hours and +72 hours, assigned to the deal owner.
- Tag the lead `Brochure - {{project_name}}`.

**Exit Condition**
- Lead books a visit → Site-Visit Booking Flow (Section 5).
- Lead asks a price / payment question → move to a call; answer only from the project sheet and log the question in CRM.
- No response after the 72-hour message → Follow-Up Sequence (Section 6), Day count restarts from brochure date.

---

## 5. Site-Visit Booking Flow + Reminder Sequence

**Trigger**
- Lead agrees to visit, or clicks "Book Site Visit".

**Steps — Booking**
1. Offer two or three concrete date / time options (never an open-ended "kab aayenge?").
2. Confirm the chosen slot, number of people coming, and whether the decision maker will be present.
3. Share the site location link and a realistic travel-time note.
4. Confirm the booking in one clean summary message.
5. Run the reminder sequence below — no extra messages in between.

**Message Templates**

*Template — Offer slots:*
> Bahut badhiya, {{lead_name}} ji. Site visit ke liye ye slots available hain:
> 1. {{visit_date}} — {{visit_time}}
> 2. {{visit_date}} — {{visit_time}}
> 3. {{visit_date}} — {{visit_time}}
>
> Kaunsa slot aapke liye best rahega? Aur aapke saath kul kitne log aa rahe hain?

*Template — Booking confirmation:*
> Done, {{lead_name}} ji. Aapki site visit confirm hai:
> • Project: {{project_name}}
> • Date & Time: {{visit_date}}, {{visit_time}}
> • Location: {{location_link}}
> • Milne ka point: main gate / sales office — main aapko wahan receive karunga.
>
> Agar plan change ho to bas yahin message kar dijiye, hum reschedule kar denge. Koi charge ya obligation nahi hai.

**Steps — Reminders**

*Reminder 1 — One day before:*
> {{lead_name}} ji, kal {{visit_time}} par {{project_name}} ki site visit hai — bas ek friendly reminder. Kya ye time abhi bhi pakka hai? "Yes" reply kar dijiye, ya agar time badalna hai to bata dijiye.

*Reminder 2 — Morning of the visit:*
> Good morning {{lead_name}} ji. Aaj {{visit_time}} par hum {{project_name}} par mil rahe hain. Location phir se bhej raha hoon: {{location_link}}
>
> Nikalne se pehle bas ek message kar dijiye, taaki main ready rahoon.

*Reminder 3 — One hour before:*
> {{lead_name}} ji, bas 1 ghante mein aapki visit hai. Main site par hi hoon. Agar aap raste mein hain to koi jaldi nahi — aaram se aaiye. Der ho rahi ho to bas bata dijiye, main wait kar lunga.

**CRM Action**
- Create a calendar event + CRM activity: project, date, time, number of visitors, decision-maker attending (yes / no).
- Set Deal Stage = `Site Visit Booked`.
- Create the three reminder tasks at booking time itself — do not rely on memory.
- If the lead reschedules, update the same event; do not create a duplicate deal.

**Exit Condition**
- Visit completed → Post-Visit Flow (Section 8).
- Lead cancels → ask for one alternate date; if none, set stage = `Visit Cancelled`, and move to Follow-Up Sequence (Section 6).
- No-show with no reply → one polite message the same evening ("Aaj mulaqat nahi ho payi, koi baat nahi — jab time mile, naya slot bata dijiye"), then Follow-Up Sequence. Never scold a no-show.

---

## 6. Follow-Up Sequences — Day 1 / Day 3 / Day 7 After Enquiry

**Trigger**
- Lead enquired (any flow) but has not replied, booked a visit, or opted out.
- Each day uses a **different angle**. Never repeat the same "just checking" message three times.

**Steps & Message Templates**

*Day 1 — Helpful angle (answer the unasked question):*
> {{lead_name}} ji, kal ki baat ke baad ek cheez socha aapko bata dun — {{project_name}} ke baare mein sabse zyada sawal location aur connectivity par aate hain. {{location}} se aapke roz ke kaam ki jagah kitni door padegi, ye main honestly bata sakta hoon — bas apna office / area bata dijiye.

*Day 3 — Comparison / clarity angle:*
> {{lead_name}} ji, aksar is budget ({{budget_range}}) mein log 2–3 projects compare karke confuse ho jaate hain. Agar aap chahein, main {{project_name}} aur usi range ke dusre options ka ek seedha sa comparison bhej dun — price, location, possession, sab ek jagah. Koi sales pressure nahi, sirf clarity ke liye.

*Day 7 — Soft close angle (give an easy exit):*
> {{lead_name}} ji, main aapko baar-baar disturb nahi karna chahta. Bas itna bata dijiye:
> 1. Abhi interested hain, bas time nahi mila
> 2. Budget / location match nahi hua
> 3. Abhi plan postpone kar diya hai
>
> Bas number reply kar dijiye. Option 2 ya 3 hai to main file band kar dunga aur faltu message nahi aayenge.

**CRM Action**
- Log each follow-up attempt with date and angle used (Day 1 = Helpful, Day 3 = Comparison, Day 7 = Soft Close).
- If the lead replies at any point, stop the sequence immediately and return to the relevant flow.
- After Day 7 with no reply: set Lead Status = `Cold — Follow-Up Complete`, and schedule the 30-day re-engagement check (Section 7).

**Exit Condition**
- Reply received → resume conversation in the relevant flow.
- Lead picks option 2 or 3 on Day 7 → respect it, close the active sequence, move to Re-engagement Flow timing (Section 7) only if the lead has not opted out.
- Opt-out at any point → Section 10, immediately.

---

## 7. Re-engagement Flow — Cold Leads (30 / 60 / 90 Days)

**Trigger**
- Lead has been silent for 30, 60 or 90 days, has not opted out, and originally gave WhatsApp opt-in.
- Use **approved marketing template messages only** — the 24-hour service window will have closed (see Section 10).

**Steps & Message Templates**

*Day 30 — New information angle (only send if there is something genuinely new to say):*
> Namaste {{lead_name}} ji, kaafi time ho gaya baat hue. Aapne {{project_name}} / {{location}} side mein interest dikhaya tha. Us area mein kuch naye options aaye hain jo aapke purane budget ({{budget_range}}) ke aas-paas hain. Agar ab bhi plan hai to main shortlist bhej dun?

*Day 60 — Market clarity angle:*
> {{lead_name}} ji, ek chhoti si update — Gurgaon / NCR ke is segment mein pichhle kuch time mein kaafi movement hua hai. Agar aap apna plan dobara evaluate karna chahein, to main bina kisi obligation ke ek honest overview de sakta hoon — kya lena sahi rahega, kya avoid karna chahiye. Bas "Yes" reply kar dijiye.

*Day 90 — Final, respectful close:*
> {{lead_name}} ji, ye mera aakhri message hoga is series mein. Agar ghar / investment ka plan future mein bane, to mera number save kar lijiye: +91 86077 45499 (Pankaj Singh). Aur agar aap chahtay hain ki main bilkul message na karun, to bas "STOP" likh dijiye — turant band ho jayega.

**CRM Action**
- Log each re-engagement attempt and result.
- After Day 90 with no reply: set Lead Status = `Dormant`. Do not keep cycling messages.
- If the lead replies at any stage, re-run the Lead Capture Flow briefly to confirm budget / timeline have not changed — old data goes stale.

**Exit Condition**
- Reply → Lead Capture Flow (Section 2), short version.
- STOP / opt-out → Section 10.
- No reply after Day 90 → Dormant. No further automated messages unless the lead re-enquires or a genuinely new, opted-in campaign applies.

---

## 8. Post-Visit Follow-Up & Booking / Payment Next-Step Flow

**Trigger**
- Site visit is marked completed in CRM.

**Steps**
1. Send a thank-you message the same day, within 2–3 hours of the visit.
2. Recap what the lead liked and what doubts they raised — in their own words as logged during the visit.
3. Next day, offer a family / decision-maker discussion or a second visit if needed.
4. If the lead wants to proceed, explain the **generic** booking steps in order (below). Never invent amounts, discounts, deadlines or payment percentages — those come only from the developer's official sheet for that project, shared as a document, not typed from memory.
5. Share every document (cost sheet, payment plan, allotment terms) as an official PDF from the project file, and confirm receipt.

**Message Templates**

*Template — Same-day thank-you:*
> {{lead_name}} ji, aaj {{project_name}} ki site visit ke liye time nikaalne ka bahut dhanyavaad. Aapko khaas taur par {{liked_point}} pasand aaya, aur {{doubt_point}} par aapko aur clarity chahiye — dono note kar liye hain.
>
> Main {{doubt_point}} ki sahi jaankari confirm karke kal tak bhej dunga. Koi bhi sawal ho, yahin poochiye.

*Template — Next-day next step:*
> {{lead_name}} ji, kal ki visit ke baad agar family ke saath discuss karna ho, to main ek short call ya dobara visit arrange kar sakta hoon jisme sabke sawal ek saath clear ho jayein. Ya agar aap aage badhne ke liye ready hain, to main booking ke steps simple shabdon mein samjha dun?

*Template — Generic booking steps (no amounts):*
> Booking ki process aam taur par is order mein hoti hai:
> 1. Unit selection — jo unit aap final karein, uski availability confirm ki jati hai
> 2. Booking form + KYC documents (ID proof, address proof, photo)
> 3. Booking amount — developer ki official cost sheet ke hisaab se, jo main aapko PDF mein bhejunga
> 4. Allotment letter aur agreement ki process
> 5. Uske baad payment plan — official payment schedule ke hisaab se, har step pehle se likhit mein milega
>
> Koi bhi payment sirf developer ke official account / channel mein hota hai — kabhi bhi kisi personal account mein paisa mat bhejiye. Har step par main aapko pehle document bhejunga, phir aap confirm karenge.

**CRM Action**
- Set Deal Stage = `Visit Done` → `In Discussion` → `Booking Initiated` as each real step happens (never in advance).
- Log visit notes the same day: who came, what they liked, objections, decision maker status, agreed next step and date.
- Attach every document shared (cost sheet, payment plan) to the deal record.
- Create a follow-up task for every promise made ("kal tak bhej dunga" = task for tomorrow, without fail).

**Exit Condition**
- Booking completed per developer process → move to post-booking service updates only (construction / documentation updates as officially received); marketing messages stop.
- Lead decides not to proceed → thank them, ask one honest reason (for CRM learning), set stage = `Lost — Reason Logged`, and stop selling messages. Re-engagement only per Section 7 timing and opt-in status.
- Lead undecided → agree one specific follow-up date with the lead and message only on that date.

---

## 9. Quick-Reply Library (For Manual Chats Inside Any Flow)

Use these inside a live conversation. Keep the tone the same as the templates above.

- **Price asked before qualification:**
  > Bilkul sahi sawal hai. Price project aur unit par depend karta hai — {{project_name}} ke liye price {{price}} se shuru hota hai *(official sheet ke hisaab se)*. Taaki main galat figure na dun, ek baar aapka budget range confirm ho jaye to exact matching units ki price bhej dunga.
- **"Brochure bhej do" (direct):** → Go straight to Section 4. No extra questions first.
- **"Site kahan hai, location bhejo":**
  > Ye raha location: {{location_link}} — {{location}}. Agar aap apna current area bata dein to main honestly bata dunga ki roz ka travel kaisa rahega.
- **"Abhi sirf dekh raha hoon":**
  > Bilkul theek hai, {{lead_name}} ji. Dekhna hi sahi shuruaat hai. Main aapko zabardasti kuch nahi bechunga — jab ready hon, bas message kar dijiye. Tab tak koi follow-up spam nahi aayega.
- **"Doosre project se compare kar raha hoon":**
  > Compare karna hi chahiye, itna bada decision hai. Aap chahein to main dono ka ek neutral comparison bana dun — price, location, RERA status ({{rera_no}}), possession — taaki decision aasan ho. Bhej dun?

---

## 10. Opt-Out Handling & Template-Category Notes (Practical Guidance)

### Opt-Out Handling

**Trigger:** Lead sends STOP, "band karo", "message mat karo", "not interested", blocks the number, or asks to be removed in any language.

**Steps**
1. Stop all marketing and follow-up messages **immediately** — same minute, not end of day.
2. Send **one** final confirmation message only if it fits inside an open service window and your setup requires a confirmation. If in doubt, send nothing further.
3. Mark the contact in CRM: `WhatsApp Opt-Out = Yes`, with date, time and the exact words used.
4. Suppress the number from every broadcast list, campaign audience and re-engagement flow.
5. A service message about an **already active transaction** (for example, a booked visit the lead themselves scheduled) may still be necessary — keep it strictly transactional, and if the lead objects to that too, stop completely and use a phone call / email only with their permission.

*Confirmation template (only if sent):*
> Samajh gaya, {{lead_name}} ji. Aapko ab meri taraf se koi promotional message nahi aayega. Agar future mein aapko khud kuch poochna ho, to is number par kabhi bhi message kar sakte hain. Dhanyavaad.

**CRM Action:** Opt-out flag + suppression list update + activity log entry.
**Exit Condition:** Permanent for marketing. Re-entry only if the lead themselves messages first or gives fresh opt-in — never re-add an opted-out number from an old list.

### Template Categories — Utility vs Marketing

- **Marketing templates:** Anything promotional — new project updates, re-engagement messages (Section 7), comparison offers, campaign follow-ups. These need prior opt-in, are charged / categorised as marketing by WhatsApp, and a user can opt out of marketing specifically. Treat Day 30 / 60 / 90 messages as marketing.
- **Utility templates:** Messages tied to an action the lead themselves took — site-visit booking confirmation and reminders (Section 5), brochure delivery confirmation, booking-process updates (Section 8). Keep utility templates strictly factual: no promotional line, no cross-selling, no "also check this new project" add-on — mixing promotion into a utility template can get it reclassified or rejected.
- **Practical rule:** If the message would still make sense to someone who never wants any selling, it is utility. If its purpose is to restart interest, it is marketing. When unsure, classify it as marketing.

### The 24-Hour Window

- When a lead messages you, a 24-hour customer service window opens. Inside it, you can send free-form replies (the normal chat messages in Sections 1–6 and 8–9).
- Once 24 hours pass without a reply from the lead, free-form messages cannot be sent. You must use a pre-approved template message (marketing or utility, as applicable) to reopen the conversation.
- Plan flows around this: qualification and follow-ups work best while the window is open; re-engagement after 30+ days always starts with a template message.
- Never try to bypass the window with repeated low-value template pings — that is exactly what gets numbers reported and restricted.

### Opt-In Discipline

- Take opt-in at the source: Meta / Google lead forms, website forms and Instagram flows should carry a clear WhatsApp consent line (what will be sent, and that STOP ends it).
- Store the opt-in source and date in CRM for every contact. No opt-in record = no marketing templates.
- One number, one consent: consent given for one project does not automatically mean unlimited campaigns forever — keep messages relevant to the stated interest (Gurgaon / NCR luxury property) and honour frequency sanity: if a lead has ignored a full Day 1 / 3 / 7 cycle plus a re-engagement cycle, let them go dormant.
- Purchased or scraped number lists: do not message them. Every flow in this document assumes the lead enquired first.

---

*End of WhatsApp flows. Companion document: `call-flows.md` — call scripts, IVR tree, and objection handling for the same funnel.*

---

**Related:** Ad copy, audience aur funnel concepts ke liye dekho — [marketing-skills-for-marketers](https://github.com/Pankajsinghbargali/marketing-skills-for-marketers) — 81 original marketing skills for AI agents: SEO, ads, CRO, copy, analytics, automation.
