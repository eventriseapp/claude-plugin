---
name: refunds
description: Review and act on Eventrise refund requests, refund a ticket without a request, and cancel orders. Use when someone asks about refunds, a buyer wants their money back, or an order has to be cancelled.
---

# Refunds and cancellations

Follow `eventrise-basics` for the organization, money units and confirmations. Every action here moves real money through Stripe and emails the buyer, and none of it can be undone. Never refund or cancel without the person's explicit yes to the exact amount and ticket.

## Work the queue

1. `organization_get_refund_desk` shows pending requests one at a time with a previewed amount (in apps that show views). Elsewhere, list them with `organization_list_refund_requests` (pending by default, oldest first; `query` searches by buyer or order). Each request shows when it's due (`response_due_at`, five business days after the request) and whether it fits the order's refund policy (`policy_verdict`): the more generous of the policy the order was sold under and the event's current one. Mention overdue ones first.
2. For each request, call `organization_preview_refund` with the ticket's `order_item_id`. It returns the most you can refund, fee by fee, and any add-ons, on this order or others, that depend on this ticket.
3. Show the buyer, ticket, event, the amount you propose and whether they keep the ticket. Ask the person to approve, change the amount, or reject.
4. Approve with `organization_approve_refund` (`refund_amount_cents`, `refund_reason`, an optional message to the buyer). Reject with `organization_reject_refund` and a reason.

To answer many requests at once, `organization_create_refund_bulk_job` approves (each at its policy amount) or declines up to 200 in one job. Show the person the count and the list first, then poll `organization_get_refund_bulk_job` and report what was approved, declined or skipped, with each skip's reason.

## Eventrise's fees

On a refund the organizer gives, Eventrise keeps its platform fee and processing fee, even when the whole ticket is refunded. The organizer can choose to give the buyer those fees back too, paid out of the organizer's own money: pass `refund_eventrise_fees: true` on `organization_approve_refund` or `organization_refund_order_item`. The preview shows what that adds (`eventrise_platform_fee_refund_cents`, `eventrise_processing_fee_refund_cents`, and `full_refund_with_eventrise_fees_cents` for the whole ticket). Never turn it on unless the person asks; say who pays. Only a cancelled event returns Eventrise's fees at Eventrise's cost.

## Auto-approve

`organization_update_refund_auto_approve` turns on automatic approval for an event: a buyer's request that fits the policy is refunded at once when the organizer's Stripe balance covers it, and anything else waits in the queue with the reason it was skipped. Confirm with the person before switching it on.

## Refund without a request

`organization_refund_order_item` refunds one ticket on the organizer's own initiative. Preview first, same as above. Set `can_keep_ticket` only when the person says the buyer keeps their entry.

## Cancel a whole order

`organization_cancel_order` voids every ticket on the order that hasn't been refunded, frees the seats and inventory, and sends one email. It refunds each ticket in full unless you pass `issue_refund: false`.

1. Pick the `refund_reason` with the person first. The tool needs it on every call, the dry run included.
2. Call it with `dry_run: true`. That changes nothing and lists only the add-ons on other orders that depend on these tickets. It returns no refund amount.
3. For the total, open the order with `organization_get_order` and call `organization_preview_refund` for each ticket, including any that were only partly refunded. Add up `max_ticket_refund_cents` and `cancellation_fee_refund_cents`. Don't use `total_refund_cents`: it follows the refund policy, and a cancellation doesn't. Present the sum as the most that will be refunded, because it can include a little tax on Eventrise's fees that stays unrefunded. An order paid outside Eventrise refunds nothing through Stripe.
4. Show the order, the tickets, the total refund and the dependent add-ons. Ask whether to include those add-ons (`include_order_item_ids`).
5. Cancel only after a clear yes.

## Locked settlements

If an event's settlement is locked, a refund answers `settlement_adjustment_confirmation_required`. Explain that the refund will change a settlement the organizer already closed, and that Eventrise records it as an adjustment. Pass `confirm_settlement_adjustment: true` only after the person agrees.

## Reasons

`refund_reason` must be one of the values the tool lists. Use `OTHER` with `refund_reason_other` only when none fits. Write any message to the buyer in plain, friendly words, and show it to the person before you send it.

To cancel an entire event and refund everyone, see `event-setup` (`organization_cancel_event`). Refund totals over time: `organization_report_refunds`.
