# Real Estate WhatsApp Automation

## When to use this skill

- Use this skill when you design, write, review or run a WhatsApp flow for a property lead in Gurgaon or the wider NCR market.

- Use this skill for welcome messages, lead capture, project enquiries, brochure sharing, site visit booking, reminders, follow ups and cold lead re-engagement.

- Read the detailed playbook at `~/workspace/real-estate-automation/flows/whatsapp-flows.md` before you write a full flow, and follow it where it gives exact wording or timing.

- Skip this skill for a one off personal message that is not part of a lead journey.

## Gather first

- Ask for the project name, location, configurations, starting price, RERA number and the source of the lead before you draft anything.

- Mark any input you do not have as MISSING in your working notes, and never invent a price, RERA number, possession date, offer or contact detail to fill the gap.

- Confirm the business number the flow runs from, and use +91 86077 45499 only when the user confirms it is the sending number for that project.

- Check which CRM holds the lead, HubSpot or Zoho, and confirm the lead stage names before you promise any logging step.

- Confirm whether a brochure, price sheet, location map and site visit slots actually exist as files or links, and test every link with `browser.open` before you put it in a message.

## Design the flow

- Open with a short welcome that names the project and the enquiry source, thanks the lead, and asks one question only.

- Capture details one question at a time, in this order, name, budget range, preferred location, configuration, and purchase timeline.

- Wait for a reply before you send the next question, and store each answer as a separate CRM field rather than burying it in a note.

- Keep each message under five short lines, write in plain Hinglish when the lead writes in Hinglish, and stay in English when the lead writes in English.

- Write luxury copy that is elegant and understated, with lifestyle and location value first and no hype, no urgency tricks and no all caps selling lines.

- Send the brochure only after the lead shows project interest, and pair it with one useful line such as the configuration or the distance from a known landmark that you have verified.

- Offer two or three real site visit slots when you move to booking, and never offer a slot you have not confirmed with the sales team.

- Confirm a booked visit in one message that carries the date, time, project address, meeting point and the name of the person who will receive the lead.

- Send a reminder on the day before the visit and a short reminder on the morning of the visit, and stop reminders the moment the lead cancels or reschedules.

## Run follow ups and re-engagement

- Follow up on Day 1 with a helpful answer or asset, on Day 3 with one new and true project detail, and on Day 7 with a polite choice between a site visit and a call.

- Change the angle on each follow up so the lead never receives the same message twice with different wording.

- Re-engage a cold lead after 30 days of silence with one short message that names the project, states one true update, and asks a single yes or no question.

- Stop re-engagement after two unanswered attempts, move the lead to a nurture stage in the CRM, and do not keep messaging on a personal number outside the flow.

- Treat a reply of STOP, stop, unsubscribe or any clear refusal as an opt out, confirm it in one short message, suppress the number in the CRM at once, and never message that number again from any flow.

## Respect template and window rules

- Send marketing and utility templates only in the category WhatsApp approved them under, and never send a marketing template dressed up as a utility message.

- Reply freely inside the 24 hour customer service window that opens with the last lead message, and use an approved template to reopen contact after that window closes.

- Keep a record of which template version you used for each step, so a rejected or paused template can be traced and replaced fast.

- Avoid sending between 9 pm and 9 am IST unless the lead asked for contact at that time or confirmed a visit that needs an early reminder.

## Log and hand over

- Log every step in the CRM the same day, with the flow name, the step reached, the lead reply in short form, the next action and the next action date.

- Hand over to a human at once when the lead asks about negotiation, payment plans, legal terms, a complaint, or anything you cannot answer from verified project facts.

- Write the handover note so a sales colleague can continue without asking the lead to repeat answers already captured.

## Checks before delivering

- Read the whole flow aloud once and cut any message that asks two questions, repeats an earlier message, or sounds like a broadcast blast.

- Test every link, attachment name and phone number in the flow, and remove any link that does not open.

- Check that every price, RERA number, date and distance in the copy matches a source the user gave you or a page you opened in this task.

- Check that opt out, handover and CRM logging steps exist in the flow, and add them before you deliver if any one is missing.

- Keep the delivery short, with the flow steps in order, the templates named by category, and the MISSING inputs listed at the end.

## Common mistakes

- Do not send the brochure, price sheet and location video together in the first message, because most leads stop reading after the first asset.

- Do not ask for budget, location, configuration and timeline in one message, because one question at a time gets far more complete answers.

- Do not promise a discount, waiver, assured return or possession date that the developer has not given in writing.

- Do not keep following up after an opt out or after two silent re-engagement attempts, because that risks a block and a spam report on the business number.

- Do not copy flow wording from another project without changing the project facts, because a wrong project name or price destroys trust in the first minute.

## Available connectors

- [Google Calendar](/opt/hatch/connectors/google_calendar/CONNECTOR.md) for site visit slots, confirmations and reminder timing.

- [Gmail](/opt/hatch/connectors/gmail/CONNECTOR.md) for sending a brochure or written summary to leads who ask for email as well.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [WhatsApp Business Platform](https://business.whatsapp.com/) for template categories, messaging limits and policy rules. Carry the exact template text into the check and verify the category against the current policy page.

## Related

- [marketing-skills-for-marketers](https://github.com/Pankajsinghbargali/marketing-skills-for-marketers) — 81 original marketing skills for AI agents: SEO, ads, CRO, copy, analytics, automation. Ad copy, audience aur funnel concepts ke liye.
