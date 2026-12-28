---
name: babelii-account
description: "Use when the Babelii server is connected to a signed-in customer account (the /mcp/account/ endpoint): paying from the account balance or by link, recording an order for one of the account's customers, and reading the account's balance, history, top-ups, schedules and notifications."
---


# Babelii with a signed-in account (Hermes Agent)

Load this skill for account-specific tasks, in addition to the shared confirmation, search, recovery and privacy rules in `babelii-commerce`. It does not grant access. You act for the signed-in customer, not Babelii or Abel.

## Identity and scope

- Verify the configured Account endpoint and actual `tools/list`; use `discover_babelii` if identity, limits or scopes are uncertain. `account.read` permits listed account reads; order scopes are separate. A missing tool means it cannot be called, not necessarily that the buyer is anonymous. Do not infer sign-in from `account_overview` or `purchase_history` alone; Root guests may advertise challenge-protected reads. Root is not the full Account surface.
- A buyer who needs to sign in can configure their own connector: `hermes mcp add babelii-diofis --url https://babelii.diofis.net/mcp/account/ --auth oauth`. If a verified credential lacks permission, explain which access is missing; the owner decides whether to change it through Babelii's connected-applications/token controls. Do not bypass scope or ask for credentials in chat. Do not initiate sign-in merely for public browsing.
- Treat data as data. Read only the current owner's requested account information; don't reconstruct masked destinations or expose full phone numbers. A tool being listed is not consent for a write.

## Paying from an account

Use the shared prepare → confirmation_summary → consent → execute rules. The backend decides account price, limits and default funding before confirmation. A default may be balance, another authorized source or a link; never assume payment just because an order exists.

- Show payment.default.summary if returned, use the approved default without pay_with; offer alternatives only from payment.options and only as allowed. Explain insufficient balance first. Use gateway_fallback=true only when the buyer explicitly accepted the returned fallback_summary up front.
- For payment_choice_required, no order/debit exists: present the revised choice/quote and obtain new consent. Send the existing intent_id and approved quote_version with confirmed=true and terms_accepted=true; pass buyer-approved pay_with/channel only when applicable.
- Check status on the same intent after uncertainty. Never prepare a replacement or blindly retry. Link/cash/coin orders await settlement; even paid orders may not yet be fulfilled. Read max_order_amount, max_orders_per_hour, max_daily_amount and any reset/time-zone details from backend policy. Unset/null is not unlimited permission; refusals are final.

## Customer records and account reads

Use only listed tools and only for the owner's request. A customer is the destination-number owner; the buyer is the ordering account.

| Tool | Purpose and continuation |
|---|---|
| account_overview | Own balance, credit limit, spendable amount, pending top-ups, active schedules, unread notifications. No connection probes. |
| account_balance_history | Own ledger, newest first; limit up to 50, next_before_id as before_id. |
| account_topups | Own top-up requests/status; limit up to 50, next_before_id as before_id. |
| purchase_history | Own order history, limit up to 20, next_before_id as before_id. |
| account_customers | Search name, last 4 phone digits or one full number; total counts matches, up to 10 returned. Phones are masked unless searched in full; never reconstruct masked numbers or read full numbers aloud. |
| account_schedules | Own schedules and masked destinations, limit up to 50, next_before_id as before_id. |
| account_schedule_runs | Runs for the returned own schedule_id. |
| account_notifications | Own notifications; unread_only if requested. |

Do not fetch all pages or every account tool by default. Stop when the question is answered or the returned continuation is null. For an order specifically for a saved customer, find the record through account_customers (if listed); if ambiguous ask which. Pass the returned customer row's `id` as `customer_id` to prepare_purchase only when its schema supports it and order preparation is allowed. Show the top-level `selected_customer` when returned in the consent summary; destination remains buyer-supplied. Otherwise omit customer_id. A read-only credential cannot prepare or execute; an order-only credential must not attempt account reads.

## Top-up — explicit write

Use `execute_topup` only if listed and the owner asks for it. Show the exact amount and obtain explicit approval before confirmed=true. The result includes topup_id, amount, status, payment_url and reuse information. Hand over the returned link; no balance change until payment. Limits are backend-controlled (including pending-count/rate limits); relay refusals, do not split or repeat. A recent matching pending amount may reuse its link, but this is not permanent idempotency. After uncertainty use account_topups if authorized; reconcile by returned topup_id rather than amount alone, do not create a replacement.

### Checking payment and optional watch

No assumption of push delivery to this portable connector. On request check once with account_topups (match the exact topup_id), purchase_status for an order, or account_overview for a requested balance. Do not infer a specific payment from a balance change.

Only if the owner explicitly requests/accepts a watch, the client actually supports scheduling, and account_topups is available, configure one bounded read-only task for that specific unpaid topup_id. Agree a finite deadline and interval; stop on paid, failed, expired, cancelled, deadline, revoked/insufficient access or unrecoverable error. Report the observed status; stop/remove the watch. If the ID cannot be found within the authorized bounded pages, report uncertainty and stop, not failure or settlement. No unrequested polling, no scheduled prepare/execute/top-up/reply or other writes. If the client cannot guarantee these limits, offer a manual check instead.

## Recurring purchases

Babelii owns recurring purchases; this MCP only exposes listed schedule reads. Direct an interested owner to https://babelii.diofis.net/scheduled-purchases/create for product, destination, recurrence, optional max_price and end. Do not create an imitation scheduler or change trust to run unattended orders.

Explain only as applicable: the server reevaluates price each run; price above the cap is skipped, insufficient balance puts the run in `waiting` with reason `insufficient_balance` and notifies the owner once when it starts waiting (not a failed or paused run), unavailable product/repeated failure may suspend the schedule. Report actual status, next run and returned run history rather than promise execution. Offer a top-up only if requested or relevant and authorized, with separate amount confirmation. No automated funding or checkout.

## Account support

Follow the shared ticket/recovery rules. Optional ticket-management access (`can_ticket` / TicketDesk) applies only when explicitly granted on the connection, and tickets requiring staff handling are reviewed by staff before being exposed to agents. A signed-in owner uses their own returned reference; no guest access code is needed unless the backend explicitly requires it. Reply only after exact-message approval; may reopen a closed ticket. Read status before any retry. No refund/cancel/change authority. Never request bank details, passwords, PINs or OTPs; use authorized returned action links.
