# Sendfinery integrations

Check a domain's SPF, DKIM, DMARC and MX records, look up DNS and read email headers. Web, API, MCP.

Sendfinery checks the DNS records behind a domain's email. The domain check reads SPF, DKIM, DMARC and MX at once, follows every SPF include and counts the 10 DNS lookups SPF allows. Six single checks cover SPF, DKIM, DMARC, MX lookup, DNS lookup and an email header analyzer. Each check is a web page, a REST API route and an MCP tool, and runs without an account. With an account, Sendfinery checks your domains again every week and reads the DMARC aggregate reports that arrive at your report address.

Official integrations for the [Sendfinery API](https://sendfinery.com), generated from its [OpenAPI document](openapi.json) and published from this repository.

## Get an API key

[Create a key](https://sendfinery.com/go/connectors?to=/app/api-keys) and send it in the `X-API-Key` header.

## Integrations

The first packages are on their way.

## Operations

| Operation | Endpoint | What it does |
|---|---|---|
| `get_me` | `GET /v1/me` | Your plan, remaining requests, and remaining credits |
| `list_watched_domains` | `GET /v1/domains` | List your watched domains |
| `watch_domain` | `POST /v1/domains` | Watch a domain |
| `get_watched_domain` | `GET /v1/domains/{name}` | Get a watched domain's report |
| `unwatch_domain` | `DELETE /v1/domains/{name}` | Stop watching a domain |
| `check_domain` | `POST /v1/domaincheck/check` | Check a domain's email setup (SPF, DKIM, DMARC, MX) |
| `analyze_email_headers` | `POST /v1/headers/analyze` | Analyze an email header |
| `lookup_dns` | `POST /v1/dns/lookup` | Look up a domain's DNS records |
| `lookup_mx` | `POST /v1/mx/lookup` | Look up a domain's mail servers (MX) |
| `check_dmarc` | `POST /v1/dmarc/check` | Check a domain's DMARC policy |
| `check_dkim` | `POST /v1/dkim/check` | Check a domain's DKIM keys |
| `check_spf` | `POST /v1/spf/check` | Check a domain's SPF record |

API reference: https://sendfinery.com/docs · Base URL: `https://api.sendfinery.com`

## Support

https://sendfinery.com/support

Every file listed in `.generated` is rebuilt from the live API; changes to them are overwritten.
