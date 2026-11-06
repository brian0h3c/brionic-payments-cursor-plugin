---
name: brionic-payments
description: >-
  Create and manage non-custodial crypto invoices, payment links, charges,
  customers, refunds, and x402 pay-per-call endpoints via Brionic Payments MCP.
  Use when the user wants to get paid in Bitcoin, XRP, USDC, RLUSD, XLM, SOL, or
  SUI; send a crypto invoice; post a reusable pay link; check payment status;
  or price an API/agent resource per call. Always confirm amounts, asset, and
  recipient before any write that creates a live charge or invoice.
---

# Brionic Payments

Brionic Payments is a **non-custodial** crypto invoicing and payments platform.
Funds settle **on-chain to the merchant's own wallet**. Brionic never holds balances.

MCP endpoint: `https://pay.brionicsecurity.com/mcp`  
Docs: https://pay.brionicsecurity.com/docs · MCP guide: https://pay.brionicsecurity.com/mcp  
Privacy: https://pay.brionicsecurity.com/privacy · Terms: https://pay.brionicsecurity.com/terms

## Safety rules (mandatory)

1. **Confirm before writes.** Before calling any create/send/void/cancel/refund/x402 tool, restate to the user: asset, amount (crypto or fiat), customer/email or pay-link purpose, test vs live mode, and that funds go to *their* connected wallet.
2. Prefer **test mode** (`sk_test_…` or OAuth test) until the user explicitly asks for live.
3. Live mode over MCP requires a **Gold or Diamond** plan. **Test mode** works on every plan.
4. Always pass a unique **`idempotency_key`** on create tools so retries do not double-charge.
5. Call **`brionic_list_assets`** before creating a charge/invoice so the coin is enabled and has a receiving wallet.
6. Never invent wallet addresses, API keys, or payment IDs. Never ask the user to paste a live secret into chat if OAuth sign-in is available.
7. Refunds: Brionic does **not** send money. `brionic_create_refund` returns a wallet link for the merchant to pay; then `brionic_submit_refund` with the tx hash.

## Common workflows

### A. Invoice a customer

1. `brionic_list_assets` — pick a payable coin.
2. Optional: `brionic_create_customer` (name and/or email).
3. Confirm details with the user.
4. `brionic_create_invoice` with line items + asset (+ `send: true` only after confirm, or create draft then `brionic_send_invoice`).
5. Return the **hosted pay URL** and invoice id to the user.

### B. One-off charge / pay link for a bot or profile

- One-time: `brionic_create_charge` → share `hosted_url`.
- Reusable tip jar / product: `brionic_create_payment_link` → share public `url`.
- Poll status with `brionic_get_charge` / list filters (`pending`, `completed`, …).

### C. Check what was paid

- `brionic_list_charges` with `status: "completed"` (or `pending`, `underpaid`, `expired`); `brionic_list_invoices` with `status: "paid"` (or `open`, `overdue`).
- `brionic_list_events` for `charge.completed`, `invoice.paid`, `refund.succeeded`.

### D. x402 pay-per-call (Gold/Diamond live)

1. Confirm resource URL/purpose and price with the user.
2. `brionic_create_x402_endpoint` (any coin except Bitcoin).
3. Callers hit the endpoint, receive HTTP 402, pay on-chain, retry with payment proof.
4. Demo (no account): `GET https://pay.brionicsecurity.com/x402/demo`

### E. POS / in-person

In-person terminals are a **Gold+ dashboard** feature. From MCP, create a charge or payment link and show the hosted pay page / QR on a counter device.

## Tool map (26)

**Read-only:** `brionic_list_assets`, `brionic_list_charges`, `brionic_get_charge`, `brionic_list_refunds`, `brionic_get_refund`, `brionic_list_invoices`, `brionic_get_invoice`, `brionic_list_customers`, `brionic_get_customer`, `brionic_list_events`, `brionic_get_event`, `brionic_list_payment_links`, `brionic_get_payment_link`, `brionic_list_x402`

**Write (confirm first):** `brionic_create_charge`, `brionic_cancel_charge`, `brionic_create_refund`, `brionic_submit_refund`, `brionic_cancel_refund`, `brionic_create_invoice`, `brionic_send_invoice`, `brionic_void_invoice`, `brionic_create_customer`, `brionic_create_payment_link`, `brionic_deactivate_payment_link`, `brionic_create_x402_endpoint`

## Example prompts to suggest

- “Invoice ada@studio.com 50 RLUSD net 7 and send it.”
- “Create a $25 XRP charge and give me the pay link.”
- “List unpaid invoices.”
- “Make a reusable tip-jar payment link for 5 USDC.”
