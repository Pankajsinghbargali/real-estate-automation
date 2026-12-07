# Real Estate Listing Verification

## When to use this skill

- Use this skill when you verify a property listing before it is published, updated or boosted with ad spend on any portal, website or campaign.

- Use this skill for RERA checks, document status checks, area and price cross checks, photo checks and publish readiness decisions.

- Read the detailed playbooks at `~/workspace/real-estate-automation/flows/listing-verification.md` and `~/workspace/real-estate-automation/flows/image-standards.md` before you verify a full listing, and follow them where they give exact steps or thresholds.

- Remember that this skill flags verification status only and never gives legal opinions, legal advice or a view on title, approvals or disputes.

## Gather first

- Collect the listing draft, the project brochure, the price sheet or quote, the RERA certificate or number, the document set and the photo set before you start checking.

- Mark any input you do not have as MISSING in your working notes, and never invent a RERA number, price, area, possession date or approval status to fill the gap.

- Confirm which state the project sits in, because the RERA check must run on the official portal of that state, such as Haryana RERA for a Gurgaon project.

## Check the RERA registration

- Open the official state RERA portal with `browser.open` and search by the exact registration number first and by the project name second.

- Match the portal record against the listing on project name, promoter name, location, registration status and validity dates, and note every mismatch word for word.

- Check that the registration is active and not lapsed, suspended or under a notice that the portal itself displays, and record what the portal shows without adding your own legal reading of it.

- Save the portal result link and the date you checked it, and use `browser.open` again on the saved link to confirm it still resolves before you deliver.

- Flag the listing as blocked when the number cannot be found, the project name does not match, or the registration shows as lapsed on the portal.

- Never copy a RERA number from a brochure, banner or another portal listing as proof, because only the official portal record counts as the check.

## Flag document status

- Give every required document one of three flags, VERIFIED when you saw the document and it matches the listing, PENDING when it is awaited or under review, and NOT AVAILABLE when no document exists or was shared.

- Check at least the RERA certificate, the approved plan or layout reference, the price sheet, the payment plan and the possession timeline source for a new project listing.

- Write one short line beside each flag that says what you saw or what is still awaited, so the reader never has to guess why a flag was given.

- Never upgrade a flag because a seller, broker or developer said the document exists, because the flag reflects what you actually saw.

## Check area and price honesty

- State the carpet area and the super built up area as separate numbers exactly as the source documents give them, and never present the super built up area as the living area.

- Check that the listing, the brochure and the quote use the same area basis for the price calculation, and flag any listing where the basis changes between documents.

- Cross check the price across the portal listing, the brochure and the latest written quote, and record all three figures when they differ instead of picking the lowest.

- Check that other charges, club charges, parking, floor rise and taxes are shown the same way in each source, and flag any charge that appears in one source and vanishes in another.

- Use the price and area from the most recent dated written source when sources conflict, and name that source and its date in your report.

- Refuse to round, estimate or smooth over a price or area difference, because a small quiet change here becomes a buyer complaint at booking.

## Check the photos

- Confirm the team owns the photos or holds a written right to use them, and flag any photo taken from another portal, a competitor listing or a search result.

- Match each photo against the actual unit or project it claims to show, and flag sample flat photos that the listing presents as the actual unit.

- Check photos against the image standards playbook for light, order, cover choice and honest framing, and flag any photo that misleads on size, view or finish.

- Remove or flag photos that show readable personal details, vehicle numbers or documents, and ask for a clean version instead.

## Apply the status model

- Move a listing through DRAFT, IN REVIEW, READY and PUBLISHED in that order, and never skip a stage to meet a launch date.

- Keep a listing in DRAFT while any required field, document or photo is MISSING, and list the missing items on the listing record itself.

- Move a listing to IN REVIEW only when the full set is present, and record who reviewed it and when.

- Move a listing to READY only when the RERA check passes, no document flag blocks the portal rules, area and price agree across sources, and the photo check passes.

- Publish only from READY, and recheck the live listing with `browser.open` within one day of publishing to confirm the public page shows the verified facts.

- Send a listing back to IN REVIEW at once when a price, area, possession date or RERA detail changes, and pause ad spend on it until the recheck passes.

## Checks before delivering

- Confirm every flag in your report points to something you actually opened or read in this task, and downgrade any flag you cannot support.

- Confirm the report states status only, with no legal opinion, no title comment and no advice on whether a buyer should purchase.

- List every blocker plainly with the document, field or photo it belongs to, and name the next action that clears it.

- Keep the delivery short and token minimal, with the status, the flags, the mismatches and the MISSING inputs, and nothing else.

## Common mistakes

- Do not treat a RERA number printed in a brochure as a completed RERA check, because numbers get copied wrong and registrations lapse.

- Do not publish with a PENDING document flag hidden in a note, because a hidden pending flag reads as verified to everyone downstream.

- Do not merge carpet and super built up area into one headline number, because that is the most common honesty failure in property listings.

- Do not use attractive photos from another project to lift a weak listing, because one buyer visit exposes it and kills trust in the brand.

- Do not give a legal view on approvals, title or disputes even when asked directly in the task, because this skill reports verification status and nothing more.

## Available connectors

- [Google Drive](/opt/hatch/connectors/google_drive/CONNECTOR.md) for the brochure, price sheet, document set and photo set a listing check depends on.

- [Google Sheets](/opt/hatch/connectors/google_sheets/CONNECTOR.md) for tracking listing status, flags and recheck dates across a project portfolio.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Haryana RERA](https://haryanarera.gov.in/) for official registration records for Gurgaon and Haryana projects. Carry the exact registration number and project name into the check and record the status and validity the portal itself shows.

- [RERA India portal links](https://rera.nic.in/) for reaching the official RERA portal of other states. Carry the state and registration number into the check and verify the record on the state portal it leads to.

## Related

- [social-media-automation](https://github.com/Pankajsinghbargali/social-media-automation) — social media automation: playbooks, tools, n8n workflows for Instagram, LinkedIn, Facebook, YouTube, X. Verified listing ki social posting aur promotion ke liye.
