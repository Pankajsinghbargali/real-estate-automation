# Real Estate Call Flows

## When to use this skill

- Use this skill when you design, write, review or improve inbound or outbound call handling for property leads in Gurgaon or the wider NCR market.

- Use this skill for IVR design, missed call callbacks, qualification calls, site visit confirmation calls, post visit follow ups and objection handling scripts.

- Read the detailed playbook at `~/workspace/real-estate-automation/flows/call-flows.md` before you write a full call flow, and follow it where it gives exact wording, timing or attempt counts.

- Skip this skill for internal team calls that never touch a lead or a customer.

## Gather first

- Ask for the project name, location, configurations, starting price, RERA number and the lead source before you write any script line.

- Mark any input you do not have as MISSING in your working notes, and never invent a price, RERA number, possession date, discount or contact detail to fill the gap.

- Confirm the calling number, the working hours, the team size and who takes overflow calls, because callback promises must match real capacity.

- Check which CRM holds the lead, HubSpot or Zoho, and confirm the exact stage and disposition names before you write the logging steps.

- Confirm which slots are truly open for site visits, and test any booking or location link you plan to share after the call with `browser.open`.

## Design the inbound route

- Keep the IVR short, with a greeting that names the company, one language choice where needed, and no more than three options before a human answers.

- Route sales enquiries to the sales queue first, existing customer queries to support, and channel partner calls to the partner desk where those teams exist.

- Set a ring time that gives the team a fair chance to answer, and send every unanswered call to a missed call queue rather than to voicemail alone.

- Play the recording consent line at the start of every call in clear words, stating that the call may be recorded for quality and training, and note the consent in the CRM.

## Handle missed calls and callbacks

- Call back a missed call within 15 minutes during working hours, and within the first 30 minutes of the next working day when the call came in after hours.

- Make up to three callback attempts across one day, spaced at least two hours apart, and vary the time of day so you do not repeat a slot the lead never answers.

- Send one short WhatsApp message after the second failed attempt, naming the project and offering a callback time, and only from the approved business number.

- Stop after the third failed attempt, log the lead as unreachable with the attempt times, and move the lead into the nurture flow instead of calling again the same week.

## Run the qualification call

- Open by confirming the lead name, the project they enquired about and whether this is a good time to talk for two minutes.

- Ask about budget first, then preferred location, then configuration, then purchase timeline, then who else decides, asking one question at a time and letting the lead finish.

- Listen for end use or investment intent without pushing either frame, and reflect the lead words back so the lead feels heard rather than processed.

- Share only verified project facts on the call, and say plainly that you will confirm and send anything you do not know instead of guessing on price, charges or possession.

- Close every qualified call with one clear next step, either a booked site visit with date and time or a scheduled callback with date and time.

## Confirm and follow up the site visit

- Call on the day before the visit to confirm the time, the number of visitors, the project address and where to park or whom to meet at the gate.

- Call again about one hour before the visit only when the lead has not replied to the reminder message, and keep that call under one minute.

- Call within two hours after the visit ends to thank the lead, ask what they liked and what did not work, and note both answers word for word in the CRM.

- Send the promised follow up the same day after the post visit call, with only the documents or answers the lead actually asked for.

- Call once more on Day 3 after the visit with one new and true point, such as a verified inventory update, and then move to the agreed follow up rhythm instead of daily calls.

## Handle objections honestly

- Answer a price objection with the verified price breakup and what the price includes, and never invent a discount or say a false last unit line to force a decision.

- Answer a location objection with real distances and drive times you have checked, and offer a visit route that lets the lead judge the commute directly.

- Answer a trust objection by sharing the RERA number and the official portal where the lead can check it, and offer the developer track record only where you can source it.

- Accept a clear no with grace, ask once whether a later timeline would help, log the reason in the lead words, and stop calling when the lead asks you to stop.

- Escalate complaints, legal questions and payment disputes to a manager the same day, and never argue, raise your voice or debate the lead on a recorded line.

## Log after every call

- Log the call in the CRM within 15 minutes, with the date, time, duration, outcome, disposition and a two line summary of what the lead said.

- Record the qualification answers as separate fields for budget, location, configuration, timeline and decision maker, and mark any unanswered field as unknown rather than guessing it.

- Set the next action and its date before you close the record, and name the owner of that next action when it belongs to someone else.

## Checks before delivering

- Read each script line aloud and cut anything that sounds robotic, pushy or too long to say in one breath.

- Check that consent, qualification, objection, closing and logging steps all appear in the flow, and add any missing step before you deliver.

- Check every number in the script against a source the user gave you or a page you opened in this task, and replace anything unverified with MISSING.

- Keep the delivery short, with scripts in call order, callback timings stated plainly, and the MISSING inputs listed at the end.

## Common mistakes

- Do not open with a long project pitch before you learn the budget and timeline, because unqualified pitching wastes the lead patience and your call time.

- Do not ask every qualification question in one breath, because leads answer the last one and forget the rest.

- Do not promise a callback time your team cannot keep, because a missed callback promise loses more trust than a later honest time.

- Do not argue with an objection or dismiss it, because a lead who feels cornered ends the call and blocks the number.

- Do not end a call without a dated next step, because an open ended ending is where most property leads quietly die.

## Available connectors

- [Google Calendar](/opt/hatch/connectors/google_calendar/CONNECTOR.md) for site visit slots, callback schedules and reminder timing.

- [Gmail](/opt/hatch/connectors/gmail/CONNECTOR.md) for sending written summaries, price breakups and documents promised on a call.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Related

- [marketing-skills-for-marketers](https://github.com/Pankajsinghbargali/marketing-skills-for-marketers) — 81 original marketing skills for AI agents: SEO, ads, CRO, copy, analytics, automation. Ad copy, audience aur funnel concepts ke liye.
