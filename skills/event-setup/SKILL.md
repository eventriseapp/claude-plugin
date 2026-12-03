---
name: event-setup
description: Create and publish an Eventrise event end to end, from a draft through venue, tickets, images and questions to a passing publish checklist. Use when someone wants to set up, build, copy or launch an event on Eventrise.
---

# Set up an event

Follow `eventrise-basics` for the organization, money units and confirmations.

## 1. Gather the essentials

Ask only for what you don't have:

- Event name, start and end date and time, and time zone
- In person or online. For in-person events, the venue name and address. For online events, when to send ticket holders the join link
- Ticket types: name, price, quantity (blank means unlimited) and any sales window
- Who pays the fees, if the person cares (the organization default applies otherwise)

Online events can be free or paid. A paid one needs a tax category, and buyers pay the tax rate the organizer sets on the event or ticket (none unless they set one). Never pick a rate or say whether tax applies. Online events can't use a seat map. New events can't be both in person and online.

If they want to repeat a past event, find it with `organization_list_events` and offer `organization_duplicate_event`, which copies tickets, venues, sessions and questions. Then change only what differs.

## 2. Build the draft

1. `organization_create_event` with the name and dates, and no `status`. It starts as a draft, so nothing is public yet.
2. Where it happens:
   - In person: reuse a saved place from `organization_list_saved_locations` when it matches, otherwise `organization_create_venue`.
   - Online: pass `kind: "VIRTUAL"` when you create the event and skip the venue. Set `send_at` with `organization_update_event_online_access`. Ticket holders are emailed the join link then, or when the event starts if that's sooner. The link is private, so suggest adding it in the Eventrise dashboard on the event details page. Set it here only if the person gives it to you, and don't repeat it. You can't read it back, and it never goes in the event name, description or images. A paid online event needs a tax category; for a free one it's optional. When one is needed or wanted, show the choices from `organization_list_event_tax_categories` and let them pick. Never choose for them or say whether tax applies.
3. Tickets: `organization_create_ticket` for each type. Use `organization_calculate_ticket_price` to show what a buyer pays and what the organizer receives for each price.
4. Images: `organization_create_event_image` takes a data URI (JPG, PNG or WEBP, 10 MB at most, five per event). The first image is the cover.
5. Optional: custom checkout questions (`organization_create_custom_question`), sessions and speakers for multi-track events, and promo codes (see the `promotions` skill).

Summarize the draft after each step in one or two lines, not a full dump.

## 3. Check it is ready

Call `organization_get_event_checklist` (or `organization_get_event_studio` for the visual version). Walk through every failing item and fix what you can. Common blockers:

- `payments_connected`: a paid event needs Stripe connected. Only the organizer can do this, in the Eventrise dashboard under Settings, Payments.
- `account_confirmed`: every owner of the organization has to confirm their email address.
- `future_end_date`: the event has already ended. Move the dates.
- `online_access`: an online event needs a time to send the join link. Set `send_at`. The link itself can be added later.
- `online_sales`: an online event has a seat map. Online events can't use one, so ask the person to turn it off.
- `tax_category`: an online event that charges needs a tax category the organizer can use for paid tickets. Show the choices and let them pick.

## 4. Publish only on a clear yes

Publishing makes the event page public and opens ticket sales. Show the event name, dates, venue (for an online event, "Online" and when the join link goes out) and each ticket with its buyer price, then ask. On yes, call `organization_update_event` with `status: "PUBLISHED"`, then read the event back with `organization_get_event`.

- If the status is `PUBLISHED`, tell the person the event is live.
- If it is still a draft, Eventrise is holding the first publish for a quick review by the Eventrise team (this happens to some free events from new organizations). Tell the person it will go live once approved, and don't try to publish it again.

## After publishing

- Change an online event's join link or instructions with `organization_update_event_online_access`. If ticket holders have already been emailed, they're emailed the change, so ask first. The send time can't change after the first email.
- Stop sales but keep the page up: `organization_close_event` (reopen with `organization_reopen_event`).
- Take the page down: `organization_unpublish_event`, which works only before the first completed order.
- Cancel for good: `organization_cancel_event` works on a published or closed event, refunds every buyer in full (Eventrise's fees included) and cannot be undone. First call `organization_preview_event_cancellation` and show the person the orders affected, the refund total per currency, any shortfall in their Stripe balance and any blocker. Offer an optional note to attendees (`message_to_attendees`, plain text, up to 500 characters); it shows on the event page and in the cancellation email. Confirm twice in plain words before you call it.
- After a cancellation, `organization_get_event_cancellation` shows how the refunds are going. Orders paid outside Stripe (cash, check) or too old for Stripe wait for the organizer to refund them directly; once they have, record it with `organization_record_external_refund`. Recording refunds the buyer nothing; on a Stripe-paid order Eventrise then gives its fee back to the organizer. Orders whose buyer already won a dispute are cancelled with no further refund.
