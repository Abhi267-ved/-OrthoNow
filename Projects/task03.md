# Task 03 — Integration Design: Landing Page → HubSpot → WhatsApp → Google Ads

## Architecture — what connects to what

I'd split this into two separate paths, not one long chain. Chaining everything through one system means one slow step delays everything behind it, and we only have two minutes on the WhatsApp side.

- **Google Ads conversion** fires straight from the browser, through the GTM tag reading the dataLayer event we already push. It doesn't wait on HubSpot or Karix at all. If ad tracking depends on the CRM being up, a HubSpot outage quietly stops Google from learning which clicks convert, and nobody notices until performance drops for no obvious reason.
- **HubSpot write + WhatsApp send** both go to one small backend endpoint — a single Cloud Function — that the form calls directly on submit.

I'd skip Zapier or Make here — they add an extra hop and their own delay, and a 2-minute SLA doesn't leave room for that. I'd also skip HubSpot's native form embed, since it hands the dedup logic over to HubSpot's own defaults — which is exactly where the real problem sits.

## Biggest failure point — HubSpot's phone dedup

HubSpot deduplicates contacts by email by default, not phone. This form never collects an email, so out of the box, every submission from the same person creates a fresh contact instead of updating the old one.

**The fix:** mark phone number as a unique property in HubSpot, and have the backend search by phone before deciding to create or update.

That raises the real edge case — two different patients sharing one phone number, common in Indian households. Overwrite blindly on a phone match, and the second submission wipes out the first person's name and enquiry. So on a match with a different name, I wouldn't overwrite — I'd log the new submission as a note on the existing contact and flag it for review.

## Protecting the WhatsApp 2-minute SLA

What's most likely to break it: Karix having a rough moment, an expired or unapproved message template, or a badly formatted phone number.

What I'd put in place:

- A quick retry with backoff if the first send fails
- A fallback to SMS through the same Karix account if WhatsApp fails outright
- An alert if any message hasn't gone out within 90 seconds — a buffer before the SLA actually breaks
- A daily check comparing new HubSpot contacts against messages sent, to catch anything that failed silently in between
