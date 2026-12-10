---
name: manage-spotlight-events
description: Manage existing Spotlight events, ticket tiers, promo codes, guest lists, and check-ins. Use when an organizer asks about ticket sales, remaining inventory, RSVP headcount or plus-ones, discounts, or changes to an event they already run.
---

Resolve the requested event inside the connected organization. Use the available event list when the event ID is unknown, and ask which event if multiple results match. Use the returned organization page address when the organizer needs their public page. Treat the current connection’s tools and permissions as authoritative.

## Ticket sales and inventory

For sales across events, use the sales summary. For a specific event, use its details or insights and ticket types as needed. Completed ticket sales, pending holds, issued tickets, and remaining inventory are separate measures. Report the measure the organizer asked for using the returned fields. Keep complimentary tickets and holds out of paid sales totals. Preserve the returned currency. A null inventory limit means unlimited, so do not calculate a finite sold-out percentage for that tier. Include release or sales-window restrictions when describing which tickets guests can currently buy.

## Guests and plus-ones

Use RSVP aggregates for a headcount question. Report accepted guest entries and accepted plus-ones separately, and add them for the confirmed party size. Keep maybe, declined, and pending responses separate. If an aggregate does not identify the plus-ones belonging to accepted guests, use the accepted guest records and complete pagination for an accurate total. Retrieve individual guest details only when the requested task needs them. For a check-in, identify the guest and requested party size, then report the actual checked-in, queued, refused, or partial outcome returned by Spotlight. Include any room-full warning and its returned occupancy and capacity in the result.

## Event, ticket, and discount changes

Read the existing event or offer before modifying it. Resolve any missing date, local time, time zone, tier, price, quantity, or discount expiration needed for the requested change. Preserve fields the organizer has not asked to change. Use the existing event ID for edits and the returned discount ID for promo-code changes. Reuse the same idempotency value if retrying an operation that supports one.

Creating a draft, publishing an event, changing admission rules, and issuing tickets have different effects. Match the organizer’s requested state. Inspect the result before claiming success. If publishing saves a draft with a reason, explain the returned reason and continue with that event. An event with registrations may reject a return to draft. Report that restriction without substituting cancellation or deletion. Preview destructive actions when the tool offers a preview, and get the organizer’s go-ahead before their actual effects.

## Website and connection boundaries

A change to a Spotlight event or its checkout options does not demonstrate that code was added to an organizer’s website. Report the Spotlight changes that succeeded and identify any website work still needed. Use the connected organization’s current options and page addresses. An unrelated organizer’s private data is outside the connection.

If a requested tool is absent, explain the available capability and permission boundary. For a request to brainstorm event names or copy without updating Spotlight, answer in the conversation without accessing event or guest records.
