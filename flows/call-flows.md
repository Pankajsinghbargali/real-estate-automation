# Call Flows — Luxury Real Estate, Gurgaon / NCR

**For:** Pankaj Singh — Luxury Real Estate Marketing, Gurgaon / NCR
**WhatsApp Business:** +91 86077 45499
**Instagram:** @pankajsinghbargali
**CRM:** HubSpot / Zoho CRM
**Ad Channels:** Meta Ads, Google Ads

> **How to use this document**
> Every flow is written as a **script + decision points**. Lines in quotes are spoken as-is (adjust the name and project, nothing else). Decision points tell you what to do depending on the answer.
>
> **Standing rules for every call:**
> - Nothing is invented. Prices, project names, RERA numbers, offers and possession dates come only from the verified project sheet — use `{{project_name}}`, `{{price}}`, `{{rera_no}}`, `{{location}}`, `{{bhk_config}}`, `{{visit_date}}`, `{{visit_time}}` until filled from that sheet.
> - No fake testimonials, no "ek client ne abhi book kiya" pressure lines, no false scarcity.
> - If you do not know an answer, say so and commit to a callback time. Then actually call back.
> - Log every call in CRM the same hour it happens (see Section 8).

---

## 1. Inbound Call Script

**Context:** Lead calls +91 86077 45499 after seeing an ad, Instagram profile, listing or referral.

### Script

**Greeting**
> "Namaste, Pankaj Singh ki team se {{advisor_name}} bol raha hoon. Bataiye, main aapki kya help kar sakta hoon?"

**Identify the source and the interest**
> "Aapko {{project_name}} ke baare mein jaankari chahiye thi, ya aap generally Gurgaon / NCR mein kuch dekh rahe hain?"
> "Aapko hamara number kahan se mila — Instagram, ad, ya kisi ne refer kiya?"

**Permission to qualify (short)**
> "Taaki main galat options na bataun, bas 2 minute mein 3–4 chhote sawal pooch lun? Phir exact matching jaankari dunga."

Then run the Qualification Script (Section 4) — short version if the caller is in a hurry.

**Next step — always close the call with one concrete step**
> "To hum aisa karte hain — main aapko WhatsApp par {{project_name}} ka brochure aur details bhej deta hoon, aur hum {{visit_date}} ko ek site visit rakhte hain. Dono mein se pehle kya karna pasand karenge — brochure, ya seedha visit?"

**Close**
> "Bahut dhanyavaad call karne ke liye, {{lead_name}} ji. Mera number save kar lijiye — yehi mera WhatsApp number bhi hai: 86077 45499. Kuch bhi poochna ho, call ya message, jo easy lage."

### Decision Points

- **Caller asks price immediately** → Give the sheet figure with its basis, no dodging: *"{{project_name}} ke liye price {{price}} hai, official sheet ke hisaab se. Final figure unit aur floor par depend karega, wo main brochure ke saath clear bhej dunga."* Then continue qualification.
- **Caller is an existing customer** (booking / documentation query) → Do not pitch. Note the query, check the record, and either resolve it or give a named callback time. Log as a service call.
- **Caller is a vendor / job seeker / wrong number** → Polite, 20 seconds, close. Log nothing except a miscall note if needed.
- **Caller is busy** → *"Koi baat nahi. Main kab call karun — aaj shaam, ya kal subah?"* Lock one time, create the CRM task, end the call. Do not squeeze in "bas ek sawal".
- **Caller is not the decision maker** → Note who decides (spouse / parents / partner), and offer a joint call or visit including them. Never pressure the non-decision-maker to commit.

**CRM Action:** Create / update contact, source = Inbound Call, log summary + next step + agreed date before the next call is taken.

---

## 2. IVR Tree

**Context:** Menu played when +91 86077 45499 (or the connected business line) is unattended, or as the front menu for inbound calls. Keep it to one level — luxury buyers will not sit through two menus.

### Menu Script (recorded voice, Hindi first, English second)

> "Namaste, Pankaj Singh — Luxury Real Estate, Gurgaon mein aapka swagat hai.
> Welcome to Pankaj Singh Luxury Real Estate, Gurgaon.
>
> - **New property enquiry ke liye, 1 dabayein.** For a new sales enquiry, press 1.
> - **Site visit book ya reschedule karne ke liye, 2 dabayein.** For a site visit, press 2.
> - **Agar aap hamare existing customer hain, 3 dabayein.** If you are an existing customer, press 3.
> - **Kisi aur kaam ke liye, 4 dabayein.** For anything else, press 4.
>
> Agar aap koi option nahi chunte, to hum aapka number note karke aapko callback karenge. Aap chahein to humein isi number par WhatsApp bhi kar sakte hain."

### Routing Table

| Option | Routes To | If Unanswered | Fallback |
|---|---|---|---|
| 1 — Sales enquiry | Pankaj / sales advisor | Rings 25 sec → missed-call flow (Section 3) | WhatsApp welcome template |
| 2 — Site visit | Visit coordinator / Pankaj | Missed-call flow, priority tag `Visit` | WhatsApp visit-booking flow |
| 3 — Existing customer | Pankaj directly | Missed-call flow, priority tag `Existing Customer` | Callback within 2 working hours |
| 4 — Other | Pankaj | Missed-call flow | Callback same working day |
| No input / timeout | — | Number auto-logged as missed call | Treated as Option 1 until clarified |

### IVR Rules

- After-hours message (outside 10 AM – 7 PM): *"Abhi hamara office time khatam ho gaya hai. Hum kal subah 10 baje ke baad aapko khud callback karenge. Jaldi ho to isi number par WhatsApp kar dijiye, message hum sabse pehle wahi dekhenge."*
- Never play an offer, price or project claim inside the IVR — it goes stale and creates compliance risk.
- Review IVR recordings / drop-off monthly: if most callers press 0 / hang up at the menu, shorten the menu.

---

## 3. Missed-Call Callback Flow

**Trigger:** Any missed call on the business number, from IVR timeout, after-hours call, or a call that rang out.

### Timing & Attempts

| Attempt | When | Channel | Notes |
|---|---|---|---|
| 1st callback | Within 15 minutes (working hours) / first thing next working morning (after-hours) | Call | Highest priority for IVR Option 2 and 3 numbers |
| 2nd attempt | 2–3 hours after attempt 1, if unanswered | Call | Different time block than attempt 1 — do not call twice back-to-back |
| WhatsApp fallback | Immediately after attempt 2 fails | WhatsApp | Use the template below (from the WhatsApp flows document, Section 1 style) |
| 3rd attempt | Next working day, morning | Call | Last call attempt |
| Stop | After attempt 3 + WhatsApp message | — | Mark `Unreachable — 3 Attempts`; re-engagement only via the 30-day flow if opted in |

### WhatsApp Fallback Message (reference — full version lives in `whatsapp-flows.md`)

> Namaste, main {{advisor_name}} bol raha hoon, Pankaj Singh ki team se. Aapki missed call mili thi, maine callback kiya lekin baat nahi ho payi. Aap property ke baare mein poochna chahte the to yahin reply kar dijiye, ya bata dijiye kab call karun — main usi time par call karunga.

### Decision Points

- **Number matches an existing CRM lead** → Call with context: *"{{lead_name}} ji, aapki missed call mili. Aap {{project_name}} ke baare mein baat kar rahe the — usi ke baare mein call tha?"*
- **Number is new** → Treat as an inbound enquiry, run Section 1 once connected.
- **Caller says "galti se lag gaya"** → Apologise in one line, close, mark `Wrong Number`, never message that number again.
- **Repeated missed calls from the same number in one day** → It is urgent to them. Callback immediately, regardless of the attempt schedule.

**CRM Action:** Log every attempt (time, outcome) on the contact timeline. An attempt that is not logged did not happen.

---

## 4. Qualification Call Script

**Context:** Outbound call to a new lead (from Meta / Google Ads, Instagram, website) or the qualification part of an inbound call. Target length: 5–7 minutes. Five areas: **budget, location, configuration, timeline, decision maker.**

### Opening

> "Namaste {{lead_name}} ji, {{advisor_name}} bol raha hoon, Pankaj Singh ki team se. Aapne {{project_name}} / Gurgaon property ke liye enquiry ki thi — 5 minute baat kar sakte hain? Agar abhi busy hain to main aapke bataye time par call kar lunga."

*Decision point:* If busy → lock a specific callback time, create the task, hang up politely. Do not start qualifying a person who said they are busy.

### The Five Questions

**1. Purpose (ask first, it frames everything)**
> "Sabse pehle ye bataiye — ghar apne rehne ke liye dekh rahe hain, ya investment ke liye? Dono ke liye main alag options suggest karunga, isliye pooch raha hoon."

**2. Budget**
> "Budget ke baare mein ek range bata dijiye jisme aap comfortable hain. Exact amount ki zaroorat nahi hai. Aur ye range final hai ya thoda upar-neeche ho sakta hai agar kuch sach mein pasand aa jaye?"

*Decision point:* If the budget is well below the segment served, say it honestly and early: *"Sach bataun to is range mein Gurgaon ke is segment mein options bahut kam hain. Main aapko galat ummeed nahi dunga. Agar aap chahein to main aapko bata dun ki is budget mein realistically kya mil sakta hai?"* — honesty here builds the referral you actually want.

**3. Location**
> "Location mein pehli pasand kya hai — {{location}} side, ya koi aur area? Aur ye pasand kis wajah se hai — office, bachchon ka school, ya family paas mein hai?"

**4. Configuration**
> "Kitna bada ghar chahiye — {{bhk_config}}, ya usse bada / chhota? Aur koi khaas cheez jo hona hi chahiye — jaise study room, servant room, ya badi balcony?"

**5. Timeline & Decision Maker**
> "Timeline kya socha hai — is month final karna hai, ya 2–3 mahine ka time hai?"
> "Aur ek practical sawal — is decision mein aapke saath aur kaun hoga? Spouse, parents? Main chahta hoon ki site visit par wo bhi hon, taaki dobara visit na karna pade aur sabke sawal ek baar mein clear ho jayein."

### Closing the Qualification

> "Perfect, {{lead_name}} ji. Main summary kar dun — Purpose: {{purpose}}, Budget: {{budget_range}}, Location: {{location}}, Configuration: {{bhk_config}}, Timeline: {{timeline}}.
> Is hisaab se main aapko WhatsApp par best matching options aur {{project_name}} ka brochure bhejta hoon. Aur agar aap ready hon, to {{visit_date}} ko site visit bhi rakhte hain. Theek hai?"

### Decision Points

- **All five answered** → Qualified. Send brochure on WhatsApp within 30 minutes of the call (see `whatsapp-flows.md`, Section 4). Book the visit if agreed.
- **Budget or timeline vague ("dekhte hain")** → Do not force numbers. Mark `Early Research`, send the brochure, and set a Day 7 follow-up — not Day 1 pressure.
- **Decision maker is someone else entirely** → Ask for a joint call: *"Ek 10 minute ki call unke saath ho jaye to sabse best rahega — main koi selling nahi karunga, bas unke sawal jawab dunga."*
- **Lead asks you to "bas rate bata do" and refuses qualification** → Give the sheet price for the project they named, send the brochure, close politely. A lead you cannot qualify is a brochure lead, not a pipeline deal.

**CRM Action:** Fill all five fields before ending your work on this lead. Set stage = `Qualified` / `Early Research` / `Not a Fit — Budget` as applicable. Never leave budget as free text only — use the range field plus a verbatim note.

---

## 5. Site-Visit Confirmation Call Script

**Context:** Call made one day before a booked site visit (supports the WhatsApp reminder in `whatsapp-flows.md`, Section 5 — call, do not rely on WhatsApp alone, for first visits).

### Script

> "Namaste {{lead_name}} ji, {{advisor_name}} bol raha hoon. Kal {{visit_time}} par aapki {{project_name}} ki site visit hai — bas confirm karne ke liye call kiya."

**Confirm the practical details**
> "Aap kal pakka aa rahe hain? Kul kitne log honge? Aur aap kis taraf se aayenge — main aapko sabse easy route aur parking ki jagah bata dun?"

**Set expectations honestly**
> "Visit mein hum sample / actual unit (jo available hoga), clubhouse aur location ke aas-paas ka area dekhenge. Takreeban 45 minute se 1 ghanta lagega. Koi booking ka pressure nahi hoga — aap pehle dekhenge, ghar jaakar aaram se sochenge."

**Handle the decision-maker point**
> "Agar possible ho to {{decision_maker}} ko bhi saath le aaiyega — aksar hota hai ki ghar jaakar unke sawal aate hain aur phir dobara aana padta hai. Ek hi visit mein sab clear ho jayega."

**Close**
> "To kal {{visit_time}} pakka. Main aapko WhatsApp par location aur mera number phir se bhej raha hoon. Late hon ya plan change ho, bas ek message kar dijiyega — koi problem nahi hogi."

### Decision Points

- **Lead wants to reschedule** → Offer two specific alternate slots on the call itself. Never end the call with "aap bata dijiyega" — that visit usually never happens.
- **Lead sounds hesitant ("sochta hoon")** → Ask the real reason in one line: *"Bilkul, koi zabardasti nahi. Bas itna bata dijiye — dikkat time ki hai, location ki, ya abhi mann nahi bana?"* Solve that one thing, or postpone gracefully with a new date.
- **Lead unreachable** → WhatsApp reminder (Day-before template) + one more call attempt in the evening. Mark the visit `Unconfirmed` in CRM — plan your day accordingly, but still be at the site on time.
- **Lead confirms but decision maker is not coming** → Keep the visit. Note it, and plan a second short visit / joint call after — do not cancel a visit over this.

**CRM Action:** Update visit status = `Confirmed` / `Rescheduled` / `Unconfirmed`, visitor count, and who is attending. Reschedule = update the same event, not a new one.

---

## 6. Post-Visit Follow-Up Call Script

**Context:** Call 24 hours after the site visit (after the same-day WhatsApp thank-you has gone). The visit notes from CRM must be open in front of you before dialling.

### Script

**Open with their words, not your pitch**
> "Namaste {{lead_name}} ji. Kal ki visit ke baad call kar raha hoon. Aapne kaha tha ki aapko {{liked_point}} sabse achha laga, aur {{doubt_point}} par doubt tha. Uske baare mein kya socha aapne?"

**Clear the logged doubt first**
> "{{doubt_point}} ke baare mein maine confirm kiya — sahi jaankari ye hai: {{verified_answer}}. Ye jaankari project ki official sheet / RERA record ({{rera_no}}) se hai, meri taraf se banayi hui nahi hai."

*(Only say this if you actually verified it. If verification is still pending, say exactly that and give a date.)*

**Temperature check — one direct question**
> "Sach bataiye — ye property aapke liye kitni fit hai, 10 mein se? Aur wo number 10 kyun nahi hai?"

Listen. The answer to "why not 10" is the real objection list. Write it down word for word.

**Next step — match it to the temperature**
> *(Warm, 7–10):* "To agla step ye ho sakta hai — main aapko official cost sheet aur payment plan PDF mein bhej dun, aur hum {{visit_date}} ko ek baar family ke saath baith kar saare numbers clear kar lein. Theek rahega?"
>
> *(Cool, 4–6):* "Samajh gaya. Lagta hai kuch cheezein match nahi huin. Main aapko zabardasti is project ki taraf nahi le jaunga. Agar aap chahein, to aapki asli requirement ke hisaab se main doosre options dekh kar bataun — ya kuch time baad baat karein?"
>
> *(Cold, 1–3):* "Bilkul theek hai, aur batane ke liye dhanyavaad — time bachta hai dono ka. Main is project par aapko follow-up nahi karunga. Future mein kuch chahiye ho to mera number hai aapke paas."

### Decision Points

- **Lead wants numbers / negotiation** → Never negotiate invented figures on the call. Walk through the official cost sheet line by line, and put anything the developer must approve in writing to the developer. Commit only to: *"Ye main confirm karke {{date}} tak aapko likhit mein dunga."*
- **Lead wants a second visit with family** → Book it on this call, two concrete slots, same as Section 5.
- **Lead is comparing with another project** → Go to the comparison objection in Section 7. Offer a written, neutral comparison.
- **Lead has gone silent after the visit (call unanswered twice)** → Switch to WhatsApp post-visit flow; do not keep calling daily. Two call attempts + one WhatsApp message, then the Day 3 / Day 7 rhythm.

**CRM Action:** Same day — visit outcome, temperature score (their number, not yours), verbatim objections, doubt-resolution status, agreed next step and date. Stage update: `In Discussion` / `Second Visit Booked` / `Lost — Reason Logged`.

---

## 7. Objection Handling — Honest, Non-Pushy Responses

**Principle for all five:** Pehle objection ko accept karo, phir sahi jaankari do, phir decision lead par chhodo. Never argue, never belittle the concern, never invent a fact to win the moment. A buyer who feels heard and not cornered is the buyer who comes back — and refers.

---

### 7.1 "Price too high hai" / "Budget se upar hai"

**Hinglish**
> "Aap bilkul sahi keh rahe hain — ye sasta segment nahi hai, aur main aapko ye kehkar convince nahi karunga ki 'rate to badhega hi'. Do cheezein kar sakte hain: ek, main aapko cost sheet line-by-line samjha dun taaki aapko pata chale paisa kahan ja raha hai — location, construction, amenities. Aur do, agar final figure aapke budget ({{budget_range}}) se bahar hai, to main honestly bata dunga ki is budget mein kya realistic options hain, chahe wo ye project na ho. Aapko kaunsa pehle karun?"

**English**
> "You are right to question it — this is not a low-price segment, and I will not try to convince you with 'rates will only go up'. Let me do two honest things: first, walk you through the cost sheet line by line so you can see exactly what you are paying for; and second, if the final figure sits outside your budget of {{budget_range}}, I will tell you plainly what is realistically available in that budget — even if it is not this project. Which would you like first?"

*Do not:* invent a discount, a "special offer sirf aaj ke liye", or a fake competing buyer.
*Do:* offer the cost-sheet walkthrough, a smaller configuration if it genuinely exists on the sheet, or an honest exit.

---

### 7.2 "Location sahi nahi hai" / "Bahut door hai"

**Hinglish**
> "Location ka concern sabse valid hai — ghar badla ja sakta hai, location nahi. Ek kaam karte hain: aap mujhe apni roz ki do jagah bataiye — office aur bachchon ka school / parents ka ghar. Main aapko sach mein bataunga ki {{location}} se wahan ka actual travel kaisa rahega, achha ho ya bura. Aur agar ho sake, to site visit ke din hum usi time par drive karke dekhenge jis time aap roz travel karenge — peak hour mein hi asli pata chalta hai."

**English**
> "Location is the most valid concern of all — you can change a house, you cannot change its location. Let me be practical: tell me the two places you travel to most — your office, and your children's school or your parents' home. I will tell you honestly what the daily travel from {{location}} actually looks like, good or bad. And if we can, let us drive it at your real travel time on the visit day — peak hour tells the truth."

*Do not:* promise future infrastructure ("metro aa raha hai, phir rate dugna") as a fact. If a project is officially announced, name it as announced, with its source — not as a guarantee.
*Do:* offer the peak-hour drive test and real distances.

---

### 7.3 "Main bas dekh raha hoon" / "Just looking"

**Hinglish**
> "Bilkul sahi kar rahe hain. Itne bade decision se pehle dekhna aur samajhna hi chahiye. Main aapko 'book karo' wali baat bilkul nahi kahunga. Bas itna offer hai — main aapko brochure aur sahi jaankari bhej deta hoon, aap apni speed se dekhenge. Jab lage ki ab seriously sochna hai, ek message kar dijiyega. Tab tak bekaar ke follow-up calls nahi aayenge, ye pakka hai."

**English**
> "That is exactly the right approach. A decision this size should start with looking and understanding. I will not push you to book anything. My only offer is this — I will send you the brochure and accurate information, and you go through it at your own pace. When you feel ready to think seriously, just send me a message. Until then, there will be no pointless follow-up calls from my side. That is a promise."

*Do not:* treat "just looking" as a challenge to overcome. Downgrade the follow-up frequency in CRM and keep the promise — it is logged.
*Do:* mark stage = `Early Research`, brochure + Day 7 rhythm only.

---

### 7.4 "Main doosre project se compare kar raha hoon"

**Hinglish**
> "Compare karna hi chahiye — main to khud yahi kahunga. Ek madad kar sakta hoon: main dono projects ka ek seedha comparison bana dun — price, location, configuration, RERA number ({{project_name}} ka {{rera_no}}), aur possession details — bina kisi ek ko bada-chadha kar dikhaye. Phir decision aapka, jo project sahi lage wahi lijiye, chahe wo mera wala na ho. Bana dun?"

**English**
> "You absolutely should compare — I would say the same thing in your place. Let me help properly: I will make you a straight, side-by-side comparison of both projects — price, location, configuration, RERA number ({{rera_no}} for {{project_name}}), and possession details — without dressing one up over the other. Then the decision is yours; take whichever project is genuinely right for you, even if it is not mine. Shall I make it?"

*Do not:* badmouth the competing project or its builder. If there is a factual, verifiable concern (for example, a RERA record), state it as a fact with its source and let the buyer judge.
*Do:* deliver the comparison as a clean document within the promised time, and log that you sent it.

---

### 7.5 "Soch kar bataunga" / "Will decide later"

**Hinglish**
> "Bilkul, aaram se sochiye — ye decision jaldi mein lene wala hai hi nahi. Bas ek chhoti si baat: aksar 'soch kar bataunga' ke peeche ek specific doubt hota hai — price, location, ya family ki raay. Agar wo ek cheez bata dein, to main sirf usi par sahi jaankari de dunga, taaki aapka sochna aasan ho. Aur bataiye — main aapko kab follow-up karun jo aapko sahi lage? Aap date bata dijiye, usse pehle koi call nahi aayega."

**English**
> "Of course, take your time — this is not a decision to rush. Just one small thing: usually behind 'I will decide later' there is one specific doubt — the price, the location, or the family's opinion. If you tell me that one thing, I will get you accurate information on just that, so your thinking becomes easier. And tell me — when should I follow up so it suits you? You pick the date; there will be no call before it."

*Do not:* create a false deadline ("ye rate kal khatam ho jayega") unless the developer has published one in writing — in which case, share that document, not your word.
*Do:* agree one specific follow-up date, log it as a CRM task, and honour it exactly.

---

## 8. Call Recording Consent & CRM Logging Discipline

### Recording Consent Line

Say this at the **start of every recorded call**, before any qualification or discussion. Do not bury it inside the greeting.

**Hinglish**
> "Ek chhoti si jaankari — quality aur training ke liye ye call record ho sakti hai. Agar aapko isse koi dikkat hai, to bas bata dijiye, hum bina recording ke baat karenge."

**English**
> "Just a quick note — this call may be recorded for quality and training purposes. If you are not comfortable with that, please tell me and we will speak without recording."

**Rules**
- If the caller objects → stop / do not start recording, note `Recording Declined` in CRM, and continue the call normally. The conversation never depends on the recording.
- If the caller asks what the recording is used for → answer plainly: quality checks and so the team can note requirements accurately. Never say it is shared or sold.
- Consent (or refusal) is itself a log entry — every time, not just the first call.

### What To Log After Every Call — No Exceptions

Log within the same hour, in HubSpot / Zoho, on the contact + deal timeline:

1. **Basics:** Date, time, duration, direction (inbound / outbound), who spoke (advisor name), call outcome (connected / busy / no answer / wrong number).
2. **Recording consent:** Given / declined.
3. **Verbatim key lines:** Budget range, timeline and objections **in the lead's own words** — not your interpretation. ("'Soch kar bataunga — biwi se baat karni hai'" is a log; "lead is cold" is an opinion.)
4. **The five qualification fields:** Purpose, budget range, location, configuration, timeline — plus decision maker name / relationship and whether they were on the call.
5. **What you promised:** Every commitment with its date — brochure, cost sheet, comparison, verification answer, callback. Each promise = one CRM task with a due date. A promise without a task will be forgotten; a forgotten promise is how luxury buyers are lost.
6. **Agreed next step:** One step only, with a date and time (visit, joint call, follow-up call). "Will follow up" without a date is not a next step.
7. **Stage change:** Update the lead / deal stage to match reality after the call — never leave a booked visit sitting in `New`, never mark `In Discussion` for a lead who said no.
8. **Do-not-contact flags:** Opt-out, recording refusal, "call only after {{date}}", wrong number — set the flag, not just a note. Flags stop automations; notes do not.

### Logging Discipline — The Three Habits

- **Log before the next call.** Backlogs become fiction. If you cannot remember it exactly, it was not logged in time.
- **Numbers only from the sheet.** If a price, RERA number or date appears in your log, it must match the project sheet character-for-character. Copy it; do not type it from memory.
- **No invented colour.** Do not log testimonials the buyer never gave, urgency the developer never published, or interest the lead never showed. The CRM is a record, not a sales story — the next person who opens it (and the buyer, if they ever ask) must be able to trust every line.

---

*End of call flows. Companion document: `whatsapp-flows.md` — WhatsApp automation flows for the same funnel, including the missed-call WhatsApp fallback and post-visit message templates referenced above.*

---

**Related:** Ad copy, audience aur funnel concepts ke liye dekho — [marketing-skills-for-marketers](https://github.com/Pankajsinghbargali/marketing-skills-for-marketers) — 81 original marketing skills for AI agents: SEO, ads, CRO, copy, analytics, automation.
