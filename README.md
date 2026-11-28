# InkVoice MCP server

The MCP server of [InkVoice](https://inkvoice.net), invoicing software for businesses that bill clients in Germany.
Without a token, its tools check a Leitweg-ID and convert between net, VAT and gross amounts. With a personal access
token, they also build an XRechnung or a ZUGFeRD / Factur-X invoice (EN 16931) and check an e-invoice's XML
(XRechnung or ZUGFeRD, CII or UBL), and more tools read your own InkVoice clients and invoices; a read-write token
also creates clients and draft invoices.

This repository holds no code. It describes the server, which InkVoice runs:

- [`server.json`](server.json): the server's entry in the official MCP Registry, `net.inkvoice/inkvoice`.
- [`TOOLS.md`](TOOLS.md): every tool, with the description the server gives it.

## Connect

| | |
|---|---|
| Endpoint | `https://api.inkvoice.net/mcp` |
| Transport | Streamable HTTP |
| Install | Nothing. The server is remote |
| Authentication | Optional. Without a token, the Leitweg-ID and VAT tools answer any client. The tools that build or check a document need a personal access token, created in InkVoice under Settings › Access tokens and sent as `Authorization: Bearer inkv_…`. It also adds the tools for your own clients and invoices. |

In a client that takes a remote server URL, add `https://api.inkvoice.net/mcp`. In VS Code's `mcp.json`, for example:

```json
{
  "servers": {
    "inkvoice": { "type": "http", "url": "https://api.inkvoice.net/mcp" }
  }
}
```

In Claude, add `https://api.inkvoice.net/mcp` as a custom connector and leave its OAuth settings empty. Claude's
connector cannot send a token, so there you get the Leitweg-ID and VAT tools. With a token, Claude Code and other
clients that can set an Authorization header also get the tools that build or check a document. A built invoice can
carry only one VAT rate and one tax category. Neither the build nor
the check is the official KoSIT Prüftool; run the Prüftool before you send an invoice that must pass it.

## Tools

<!-- tools:start -->
| Tool | Title | Without a token | Read-only token | Read-write token | Changes your account |
|---|---|---|---|---|---|
| `calculate_vat` | Calculate German VAT | yes | yes | yes | no |
| `check_leitweg_id` | Check a Leitweg-ID | yes | yes | yes | no |
| `create_client` | Create a client | no | no | yes | yes |
| `create_invoice_draft` | Create a draft invoice | no | no | yes | yes |
| `create_xrechnung` | Create an XRechnung | no | yes | yes | no |
| `create_zugferd` | Create a ZUGFeRD / Factur-X invoice | no | yes | yes | no |
| `export_xrechnung` | Export an invoice as XRechnung | no | yes | yes | no |
| `get_invoice` | Get an invoice | no | yes | yes | no |
| `list_clients` | List clients | no | yes | yes | no |
| `list_invoices` | List invoices | no | yes | yes | no |
| `validate_einvoice` | Check an e-invoice | no | yes | yes | no |
<!-- tools:end -->

## What it does not do

- No tool sends anything. None emails an invoice or shares a link, and invoices are saved only as drafts.
- No tool deletes or cancels anything.
- No tool runs the official KoSIT Prüftool; use it before a deadline.
- A built invoice has one tax rate and one tax category.
- Nothing here is tax advice.

## Troubleshooting

- **429 Too Many Requests**: calls are limited per caller address, and per personal access token when you send one.
  The answer's `Retry-After` header says how many seconds to wait. In Claude, calls without a personal access token
  come from Anthropic's shared addresses, so other people's calls count too.
- **401 Unauthorized**: the personal access token is unknown or has been revoked. Create a new one, or remove the
  `Authorization` header to use the tools that need no token.
- **"This tool needs a personal access token: without one, InkVoice refuses every call to it."**: a tool that builds
  or checks a document was called without a token. Send a personal access token with every request; Claude's
  connector cannot.
- **403 Forbidden, "Origin not allowed."**: the request carried an Origin header from a site the server does not
  accept, as a web page's request does. Call the server from an MCP client, which sends no Origin header;
  browser-hosted MCP clients are refused by design.
- **"InkVoice is working on other documents. Try this call again in N seconds."**: the server is busy building or
  checking other documents. Call again after the seconds it names.
- **A tool answers with an error**: the error names what to correct; a refused invoice names each EN 16931 or
  XRechnung rule it breaks and the field concerned. Correct those and call again.

## More

- InkVoice: https://inkvoice.net
- Glama listing: https://glama.ai/mcp/connectors/net.inkvoice/inkvoice
- Privacy policy (German): https://inkvoice.net/datenschutz
- Contact: hello@inkvoice.net
