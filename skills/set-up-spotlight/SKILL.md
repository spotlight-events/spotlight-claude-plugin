---
name: set-up-spotlight
description: Help an organizer start on Spotlight with their page, their first event, or events on their own website. Use when an organizer asks to get started or to put their events on their own website.
---

Start with the organizer’s stated goal. If the Spotlight tools are available, look up the organizations this connection can reach to identify the organizer’s page. If the organizer needs to sign in, Claude prompts them, and they choose their organization and what Claude may do on Spotlight’s own screen.

For an existing page, use the page address Spotlight returns. If the organizer has no page and wants one, create an organization with the brand name they supplied. Ask for the name if it’s missing. If the connection cannot create a page, explain what access is missing. If a name or page address is taken, ask for an alternative.

For a first event, establish the name, date, local time and time zone, location, ticket or RSVP format, and whether to save a draft or publish. For paid tickets, establish tier prices and sale times. For RSVPs, establish who can register. Create the event once, and reuse the same idempotency value on a retry so no duplicate is made. Report the returned publication state. If Spotlight saves a draft, explain the reason and update that same event once it is resolved.

If an organizer asks where to sell tickets, explain the two options briefly. With a Spotlight-hosted page, they can publish their ticketed event and share the page without changing their website. With Backstage, guests buy tickets through Spotlight checkout inside the organizer’s existing website. Ask which experience they want if they haven’t said. If they already chose, start there.

For a hosted page on a custom domain or checkout on an existing website, point the organizer to the website section of Spotlight’s guide, which is linked from Spotlight’s documentation. Make the changes the organizer approves inside Spotlight through the Spotlight connection. For embedded checkout, the website changes belong to whoever edits the website, including a coding agent the organizer has separately approved for that website. A Spotlight connection alone reaches only Spotlight. The organizer handles their payout account and domain registrar. Confirm a domain or checkout is working before describing it as live.
