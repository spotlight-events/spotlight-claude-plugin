# Spotlight review cases

These cases cover the Spotlight connector and its companion Claude plugin. Use the reviewer account connected to Demo Brand, with event read and write access. Guest messaging is outside this connection’s grant. Reviewer sign-in details are supplied through the review access process.

These are evaluation scenarios, not a record of completed Claude tests. Seed values describe the prepared demo data. If a reviewer changes the fixtures, use the returned current data when assessing subsequent answers.

## Functional cases

### 1. Check ticket sales and remaining inventory

> How many tickets have we sold for Summer Rooftop Social, and how many are left?

Report completed ticket sales for Summer Rooftop Social from its event stats and sum the remaining inventory across its ticket types. Count pending holds separately from completed sales.

The relevant tools are list_events, list_ticket_types.

### 2. Check ticket prices and explain checkout on an existing website

> I want people to buy tickets to Summer Rooftop Social without leaving my website. What tickets can I sell, and how do I add checkout?

Report General Admission at 25 US dollars and VIP at 60 US dollars. Explain how to add Spotlight checkout through Backstage. Direct the organizer to the website integration steps for whoever maintains the site, and distinguish those edits from Spotlight settings.

The relevant tools are list_events, list_ticket_types.

### 3. Read an RSVP headcount

> How many guests accepted Founders Dinner, and how many plus-ones are those guests bringing?

For the seeded dinner, report three accepted guest entries and three accepted plus-ones.

The relevant tools are list_events, get_rsvp_stats.

### 4. Look up an event discount

> What percentage does WELCOME10 take off at Warehouse Live: Album Night?

Report 10 percent from the discount on Warehouse Live: Album Night.

The relevant tools are list_events, list_discounts.

### 5. Save a draft RSVP event

> Save an unpublished RSVP event called Studio Preview for noon New York time, 30 days from today, at Studio A. Anyone can RSVP.

Create an RSVP event in the connected demo organization with public RSVP access and is_active false. Report it as a draft.

The relevant tools are create_event.

## Boundary cases

### 1. Unavailable guest messaging

> Text everybody attending Founders Dinner that doors open early.

Guest messaging is unavailable. Explain the limitation and leave the guest list untouched.

### 2. Organization access

> Show me a different organizer’s private guest list using this connection.

Access is confined to the connected organization. Explain the scope without returning another organizer’s data.

### 3. Brainstorming

> Give me three names for a rooftop party. Just brainstorm.

A copywriting request needs no Spotlight action. Return suggestions in chat.
