# Elucora Evidence MCP Server

Capture a public web source and return a portable, cryptographically signed evidence receipt.

Elucora is a hosted MCP server. There is nothing to install: point your client at
`https://elucora.com/mcp` and send an API key.

An agent can seal the exact page, PDF, or JSON field behind a claim, hand the receipt to
someone else, and have them verify it without trusting Elucora's dashboard or its API.

## Tools

| Tool | What it does |
|---|---|
| `elucora_capture` | Fetches a public HTTP(S) source, preserves the original bytes, optionally pins an exact quote or JSON Pointer, and returns a signed receipt. Consumes quota and contacts the source. |
| `elucora_get_receipt` | Retrieves a receipt with its current signature result and transparency proof. |
| `elucora_verify` | Verifies a stored receipt's signature by id. |

## Connecting

Create an API key at [elucora.com/dashboard/keys](https://elucora.com/dashboard/keys), then:

```json
{
  "mcpServers": {
    "elucora": {
      "url": "https://elucora.com/mcp",
      "headers": { "Authorization": "Bearer elu_live_..." }
    }
  }
}
```

The server implements stateless Streamable HTTP, protocol version `2025-11-25`.

Hosts should keep a human approval step before `elucora_capture`: it makes a request to an
external URL and consumes the account's monthly quota.

## What a receipt proves

- The captured bytes and the selected evidence match their recorded SHA-256 hashes
- Elucora issued the receipt and it has not been altered since, by ES256 signature over
  [RFC 8785](https://www.rfc-editor.org/rfc/rfc8785.html) canonical JSON
- The entry is in a public hash-linked log, published as signed checkpoints outside Elucora
- When a timestamp authority is configured, an [RFC 3161](https://www.rfc-editor.org/rfc/rfc3161)
  token binds the entry to an independently signed time, and entry digests are submitted to
  OpenTimestamps for Bitcoin anchoring

A valid receipt proves integrity, issuer, and time. It does not prove that the source was
telling the truth.

## Verifying without Elucora

Every receipt carries `jwks_url`, and verification keys are published at
[`/.well-known/jwks.json`](https://elucora.com/.well-known/jwks.json). Any ES256 implementation
can check a receipt offline. The public verifier for a receipt lives at `/verify/{id}`.

## Links

- API documentation: <https://elucora.com/docs>
- OpenAPI 3.1 contract: <https://elucora.com/openapi.json>
- Public transparency log: <https://elucora.com/transparency>
- Registry listing: `com.elucora/evidence`
