# Brionic Payments for Cursor

[![Brionic Payments MCP connector](https://glama.ai/mcp/connectors/com.brionicsecurity.pay/payments/badges/score.svg)](https://glama.ai/mcp/connectors/com.brionicsecurity.pay/payments)

Accept **non-custodial crypto payments** from Cursor. Create invoices, charges, reusable payment links, customers, refunds, and **x402** pay-per-call endpoints in **Bitcoin, XRP, USDC, RLUSD, XLM, SOL, and SUI**. Settlements go **straight to your own wallet** — Brionic never holds funds.

- Product: [pay.brionicsecurity.com](https://pay.brionicsecurity.com)
- MCP server: `https://pay.brionicsecurity.com/mcp`
- Docs: [API & webhooks](https://pay.brionicsecurity.com/docs) · [MCP guide](https://pay.brionicsecurity.com/mcp) · [Developers](https://pay.brionicsecurity.com/developers)
- Privacy Policy: https://pay.brionicsecurity.com/privacy
- Terms of Service: https://pay.brionicsecurity.com/terms
- Support: support@brionicsecurity.com
- Operator: **Brionic Security LLC** (United States)

## What’s in this plugin

| Path | Purpose |
|------|---------|
| `.cursor-plugin/plugin.json` | Cursor plugin manifest |
| `mcp.json` | Points Cursor at the hosted MCP URL |
| `skills/brionic-payments/SKILL.md` | Agent skill: safe invoicing & payment workflows |
| `assets/logo.svg` | 1:1 brand mark for the marketplace |
| `LICENSE` | MIT |

## Tool catalog (26)

### Read-only
- `brionic_list_assets` — coins enabled with a receiving wallet
- `brionic_list_charges` / `brionic_get_charge`
- `brionic_list_refunds` / `brionic_get_refund`
- `brionic_list_invoices` / `brionic_get_invoice`
- `brionic_list_customers` / `brionic_get_customer`
- `brionic_list_events` / `brionic_get_event`
- `brionic_list_payment_links` / `brionic_get_payment_link`
- `brionic_list_x402`

### Write (confirm amount & recipient first)
- `brionic_create_charge` / `brionic_cancel_charge`
- `brionic_create_refund` / `brionic_submit_refund` / `brionic_cancel_refund`
- `brionic_create_invoice` / `brionic_send_invoice` / `brionic_void_invoice`
- `brionic_create_customer`
- `brionic_create_payment_link` / `brionic_deactivate_payment_link`
- `brionic_create_x402_endpoint`

Every create tool accepts an **`idempotency_key`**. Prefer test mode until you explicitly go live.

## Setup / OAuth sign-in

1. Install this plugin (or add the MCP URL manually).
2. When Cursor prompts, choose **Connect with Brionic** (OAuth 2.1 + PKCE).
3. Approve scopes (`payments:read`, `payments:write`, optional `refunds:write`, `x402:write`), pick **test** or **live**, and set spending limits.
4. Ask Cursor: *“List my payable coins”* or *“Create a test charge for 1 USDC and give me the pay link.”*

### Manual `mcp.json` (without the plugin)

```json
{
  "mcpServers": {
    "brionic-payments": {
      "url": "https://pay.brionicsecurity.com/mcp"
    }
  }
}
```

Optional API key instead of OAuth (scripts / CI):

```json
{
  "mcpServers": {
    "brionic-payments": {
      "url": "https://pay.brionicsecurity.com/mcp",
      "headers": {
        "Authorization": "Bearer sk_test_…"
      }
    }
  }
}
```

Create keys under **Developers → API keys** in the dashboard. Never commit live keys.

### OAuth details (for reviewers)

| Item | Value |
|------|--------|
| Resource metadata | `https://pay.brionicsecurity.com/.well-known/oauth-protected-resource/mcp` |
| Authorization server | `https://pay.brionicsecurity.com/.well-known/oauth-authorization-server` |
| Authorize | `https://pay.brionicsecurity.com/oauth/authorize` |
| Token | `https://pay.brionicsecurity.com/oauth/token` |
| Dynamic client registration | `POST https://pay.brionicsecurity.com/oauth/register` (RFC 7591) |
| PKCE | `S256` required |
| Client registration | Cursor registers itself (dynamic registration); no allowlist is needed. Its callback is `cursor://anysphere.cursor-mcp/oauth/callback`. |

Unauthenticated `tools/list` is public (tool schemas only). Writes require OAuth or a Bearer key. Unauthenticated MCP calls return `401` with:

`WWW-Authenticate: Bearer resource_metadata="https://pay.brionicsecurity.com/.well-known/oauth-protected-resource/mcp", scope="payments:read payments:write"`

## How a marketplace reviewer can test it

1. Create an account at [pay.brionicsecurity.com](https://pay.brionicsecurity.com). **Test mode works without paying for a plan**; a plan is only needed for live payments.
2. Add a **test** receiving wallet under **Wallets** (or use dashboard prompts).
3. Connect this plugin → approve **test mode** OAuth (or create `sk_test_…`).
4. In Cursor, ask:
   - “Call `brionic_list_assets`.”
   - “Create a **test** charge for 1 USDC with a random idempotency key and return the hosted pay URL.”
   - “List my pending charges.”
5. Open the hosted pay URL. Do **not** approve live mode unless you are on Gold or Diamond and intend to move real funds on-chain.

**Plans (flat monthly, 0% of payment volume):** Starter $1 · Silver $49 · Gold $99 (live MCP, terminals, x402) · Diamond $199. Details: [pricing](https://pay.brionicsecurity.com/).

## Local install (dev)

Copy this folder to `~/.cursor/plugins/local/brionic-payments` and reload Cursor. Confirm the MCP server appears under plugin MCPs as `plugin-brionic-payments-brionic-payments` (or similar).

## Privacy & terms

- Privacy Policy: https://pay.brionicsecurity.com/privacy  
- Terms of Service: https://pay.brionicsecurity.com/terms  
- Brand kit: https://pay.brionicsecurity.com/media-kit  

## Support

Email **support@brionicsecurity.com** · Status: https://pay.brionicsecurity.com/status

## License

MIT © 2026 Brionic Security LLC
