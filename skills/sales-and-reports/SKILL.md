---
name: sales-and-reports
description: Answer questions about Eventrise ticket sales, revenue, traffic sources and attendance, set up recurring reports, and send a report, an event's orders and attendees or a form's signups to Google Sheets. Use for "how are sales", sales summaries, revenue by ticket type or day, sales tax, payouts, scheduling a report, or "put this in a Google Sheet".
---

# Sales and reports

Follow `eventrise-basics` for the organization, money units and paging.

## Pick the right source

| Question | Tool |
| --- | --- |
| How is one event doing? | `organization_get_event_insights_overview` (or `organization_get_sales_dashboard` with `event_id` for the interactive view) |
| How is the whole organization doing? | `organization_get_insights_overview` (or `organization_get_sales_dashboard` without `event_id`) |
| Which tickets sell? | `organization_get_sales_by_ticket_type` or `organization_report_sales_summary` |
| Where do buyers come from? | `organization_get_sales_by_source`, and `organization_list_tracking_links` for named links |
| Sales by day | `organization_report_sales_by_day` |
| Revenue and fees | `organization_report_revenue_summary`, `organization_report_payouts_and_fees`, `organization_report_payout_summary` |
| Sales tax owed | `organization_report_sales_tax` |
| Promo code results | `organization_report_promo_code_usage` |
| Abandoned carts | `organization_report_abandoned_carts` |
| Refunds and transfers | `organization_report_refunds`, `organization_report_transfers` |
| Comps and manual orders | `organization_report_comps`, `organization_report_manual_orders` |
| Order-level detail | `organization_report_orders_details` |

## Write the answer

- Lead with the figure that answers the question, then two or three supporting numbers. Compare with the previous period when the tool returns one.
- Show money in the event's currency, converted from cents.
- Say which period the numbers cover.
- Net sales already take out discounts and refunds. Don't add or subtract them again.
- Tickets sold counts admission tickets. Add-ons are separate.
- For a table or chart, keep it short: top rows, then a total.

## Recurring reports

`organization_create_scheduled_report` sends a report on a schedule: a CSV by email to `recipients`, to a Google Sheet with `deliver_to_sheet: true`, or both. It needs at least one of the two. Confirm the report, the frequency and where it goes before you create it. List existing ones with `organization_list_scheduled_reports`; `organization_delete_scheduled_report` stops one at once, so confirm first.

A schedule's Google Sheet is one spreadsheet whose `Report` tab is replaced on every run. Its first fill starts as soon as the schedule is saved, and each schedule says in `google_sheet` where its spreadsheet is and whether it needs attention.

## Google Sheets

A report, an event's orders and attendees, or a form's signups can go to a spreadsheet in the Google account the organization connected. Google is connected in the Eventrise dashboard, under Settings and then Integrations, not here: `organization_list_google_sheets` says in `meta.connection` whether it is.

- **A report, once.** `organization_create_google_sheet` with `kind: "REPORT"` and a `report_type` writes that report's rows in a new spreadsheet each time. It takes `event_id`, `created_at_from` and `created_at_to`, and `event_ids` or `event_tags` for sales by event. Whoever may view the report may send it. One person makes at most 20 new report spreadsheets an hour.
- **An event, kept up to date.** `kind: "EVENT"` with `event_id` makes one spreadsheet per event, with an Orders tab and an Attendees tab that follow purchases, refunds, transfers and check-ins. It needs an owner or admin, and an event that has a sheet answers with that one.
- **A form, kept up to date.** `kind: "FORM"` with `form_id` does the same for a signup, presale or waitlist form.
- The answer is `BUILDING` until every row is in. `organization_get_google_sheet` gives the link and the state, and `NEEDS_ATTENTION` comes with the reason in plain words: pass it on.
- `organization_update_google_sheet` with `rebuild: true` writes the tabs again from the current data, which replaces edits people made in them. At most 3 times an hour, so confirm first.
- `organization_delete_google_sheet` ends the writes, so confirm first. The spreadsheet stays in Google Drive: Eventrise never deletes or shares a file.

The file is in the Drive of the person who connected Google. Anyone else may need them to share it before the link opens, so say whose Drive it is.

A sheet holds buyers' names, emails and answers. Confirm which report, event or form before you create one.
