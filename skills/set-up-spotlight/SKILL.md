---
name: set-up-spotlight
description: Set up an organizer's Spotlight page, first event, or website connection. Use when an organizer asks to get started or to put their events on their own site.
---

Start with the organizer’s stated goal. If the tools are available, call `list_organizations` to identify the connected page. If authentication is needed, use the installed plugin’s connection flow. The organizer signs in and chooses their organization and permissions on Spotlight. Keep credentials in that flow.

For an existing page, use its returned `page_url`. If the organizer has no page and wants to set one up, call `create_organization` with the brand name they supplied. Ask for the name if it’s missing. If the connection cannot create a page, explain the required permission to the organizer. If a name or address is taken, ask for an alternative.

For a first event, establish the name, date, local time and time zone, location, ticket or RSVP format, and whether to save a draft or publish. For paid tickets, establish tier prices and sale times. For RSVPs, establish who can register. Use `create_event` once, reusing its idempotency key on a retry. Report the returned publication state. If Spotlight saves a draft, explain the reason and use `update_event` on that event once it is resolved.

If an organizer asks where to sell tickets, explain the two options briefly. With a Spotlight-hosted page, they can publish their ticketed event and share the page without changing their website. With Backstage, guests buy tickets through Spotlight checkout inside the organizer’s existing site. Ask which experience they want if they haven’t said. If they already chose, start there.

For a hosted page on a custom domain or checkout on an existing site, give the organizer the website section of Spotlight’s [setup guide](https://docs.spotlight.events/docs/start.md) as a reference. Use the Spotlight connection for organizer-approved Spotlight settings. For embedded checkout, give the integration steps to whoever edits the website, including a coding agent the organizer has separately authorized for that site. A Spotlight connection alone grants access only to Spotlight. The organizer handles their payout account and registrar. Confirm a domain or checkout is working before describing it as live.
