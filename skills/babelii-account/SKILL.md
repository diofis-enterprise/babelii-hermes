---
name: babelii-account
description: "Use when the Babelii server is connected to a signed-in customer account (the /mcp/account/ endpoint): paying from the account balance or by link, recording an order for one of the account's customers, and reading the account's balance, history, top-ups, schedules and notifications."
---

# Babelii with a signed-in account (Hermes Agent)

Use this together with `babelii-commerce`: the buying flow is the same (search, prepare, buyer confirms, execute). What changes is who pays and what you can read.
You act for the customer who signed in; never present yourself as Babelii or as its adviser Abel.

## How to tell which endpoint you are on

Look at the tools you were given, not at what you expect:

- `account_overview` (and the other `account_*` tools) are listed: the customer signed in AND allowed reading the account.
- `purchase_history` is listed but no `account_*` tool: they signed in but did not allow reading the account (or signed in before that permission existed).
  Say so and tell them they can sign in again to allow it (or, for a personal token, set *Account data* to read on the AI agent tokens page); never guess balances or history.
- Neither is listed: this is the anonymous endpoint. Orders there are paid through a link. If the customer says they have an account or a balance, tell them to run
  `hermes mcp add babelii-diofis --url https://babelii.diofis.net/mcp/account/ --auth oauth`.

## Paying

The service decides how an order is paid (balance first), and `prepare_purchase` shows it as `payment.default` BEFORE the customer confirms.

- When `payment.default.summary` is present, say that one sentence in your summary (it says either that the balance pays, or that a payment link will be created), ask ONE confirmation, then call `execute_purchase` WITHOUT `pay_with`: it debits the balance or creates the link exactly as shown.
- When `payment.default.fallback_summary` is present and the customer agrees to it up front (for example: use my balance, and if it is short make a QRIS), pass `gateway_fallback=true`. Never set `gateway_fallback` on your own.
- A result with `state=payment_choice_required` means NO order was created and nothing was debited. Tell the customer its message in plain words, ask again, and only after a yes call `execute_purchase` with the `pay_with` it names.
- Without `payment.default.summary` the default is the account's own source of funds (balance, or the partner wallet). If `payment.default.sufficient` is `false`, say so BEFORE asking for consent and offer the payment link, or to top up the balance with `execute_topup` (see below).
- If the customer says they want to pay another way (a QRIS or payment link, cash, coins), pass `pay_with` (and a `channel` from `payment.options` for `gateway`) to `execute_purchase`.
  Offer only what `payment.options` lists; never pick one for the customer.
- A link, cash or coin order is NOT paid yet: it waits for payment. Hand over `payment_url` when there is one, say the order is waiting for payment, and do not call it done or fulfilled until `purchase_status` says so.
- A balance order is paid the moment it is created; fulfilment can still take a while or fail, so report what `purchase_status` returns.
- Read the active limits from `prepare_purchase.policy`: `max_order_amount`, `max_orders_per_hour`, and `max_daily_amount` when set. A refusal for a limit is final: relay it, do not split an order to get around it.

## Customers (owners of destination numbers)

A customer is the owner of the destination number; the buyer is the account placing the order. Accounts that sell to others keep a list of their customers.

- `account_customers` is listed when the connection may read the account, view-only connections included. Use it to list, search or count them: `query` takes a name, the last 4 phone digits or one full number; `total` counts all matches; up to 10 rows come back, latest first.
- Use it when the buyer says who an order is for, or asks about their customers. Without such a request, order as usual and omit `customer_id`.
- To record an order for a customer, pass the `id` as `customer_id` to `prepare_purchase`, and name that customer (`selected_customer`) in the summary before asking for consent. The destination is still whatever the buyer gives.
- Never invent or guess an id. If several customers match, ask the buyer which one.
- Picking a customer needs the right to order. A view-only connection can look but not pick: tell the buyer they can change what this connection may do in their Babelii account (connected applications), without signing in again.
- Phone numbers are masked unless searched in full. Do not read full numbers aloud, and use the list only for the buyer's own request.

## Reading the account (read only; none of these change anything)

| Tool | Use it for |
|---|---|
| `account_overview` | balance, credit limit, spendable amount, counts of pending top-ups, active schedules, unread notifications |
| `account_balance_history` | the balance ledger, newest first (`limit` up to 50; pass `next_before_id` as `before_id` for the next page) |
| `account_topups` | top-up requests and their status |
| `execute_topup` | requests a top-up of the own balance: creates a payment link for the amount (min Rp10,000, max Rp1,000,000 per request, up to 3 unpaid at a time). Nothing is debited and the balance does NOT change until the link is paid. Show the amount, get the owner's approval, then pass `confirmed=true` and hand over `payment_url`; never call it done. Needs the right to order (`orders.execute`); the same pending amount returns the same link |
| `account_schedules` | scheduled purchases: product, masked destination, recurrence, status, next run |
| `account_schedule_runs` | what happened on each run of one schedule (`schedule_id` from `account_schedules`) |
| `account_notifications` | notifications, `unread_only` to filter |
| `account_customers` | the account's customers: list, search or count (see *Customers* above) |
| `purchase_history` | the account's orders |

- State amounts exactly as returned. Destinations are masked by the server; do not try to reconstruct them.
- Only the signed-in customer's own data is reachable. If asked about someone else's account, say you cannot.
- Never ask for passwords, PINs or OTPs. Signing in happens in the customer's browser on babelii.diofis.net, not through you.

## Knowing when a payment link was paid

Babelii does not send your agent a message when a payment link is paid. This holds for a top-up and for an order paid by link: your Hermes has no public address for Babelii to call, and a signed-in connection has no callback registered. Nothing arrives by itself, so:

- After you hand over a payment link, say plainly that you will not be told when it is paid, and that the customer can ask you to check.
- When the customer asks whether it went through, check ONCE: `account_topups` for a top-up (status `paid`, `pending`, `expired` or `cancelled`), `purchase_status` for an order, and `account_overview` for the balance. Report what the tool returns; never assume a payment arrived.
- Offer, in one line and only for a link that is still unpaid, to watch it for them. Only if the customer says yes, set up ONE scheduled task in Hermes's own scheduler that calls the read-only `account_topups` every few minutes, tells the customer as soon as the status is `paid`, and stops (removes itself) on `paid`, `expired` or `cancelled`. Never leave it running with no end.
- The watch only reads. It must not call `execute_topup`, `prepare_purchase`, `execute_purchase` or any other tool that writes, and you must never schedule a purchase or top-up on your own: a write tool is refused in unattended runs and needs the customer's approval each time.
- Do not poll on your own initiative, and do not start a watch the customer did not accept.

## Recurring purchases (phone credit, electricity, top-ups on a schedule)

Babelii runs scheduled purchases itself. Do not rebuild them in Hermes's scheduler.

- The customer creates the schedule on their account at `https://babelii.diofis.net/scheduled-purchases/create`: product, destination, how often, an optional price cap (`max_price`) and an end. You cannot create one yet; you can only read them (`account_schedules`, `account_schedule_runs`, and the counts in `account_overview`). Say so plainly and give the link.
- What the customer can rely on, and may be told when they ask: the price is worked out again at every run, never frozen from the day it was set up; a run whose price is above the cap is skipped; a run with too little balance waits and the customer is told; a product that has disappeared from the catalogue stops the schedule and the customer is asked to choose a replacement; after repeated failures in a row (three by default) the schedule is suspended and the customer is told how to turn it back on.
- Your part is reading, not running: report the next run and the last results from `account_schedules` and `account_schedule_runs`, and if `account_overview` shows the spendable balance is below what the next run costs, say so and offer a top-up (`execute_topup`, with the customer's approval).
- Do not imitate a schedule by having Hermes's scheduler call `execute_purchase`. Write tools are refused in unattended runs under `trust: untrusted`, and if the customer raised the trust level, an unattended order would bypass the cap and the stop rules above. A schedule on Babelii is the safer way.
