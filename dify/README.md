# Sendfinery

Check a domain's SPF, DKIM, DMARC and MX records, look up DNS and read email headers. Web, API, MCP.

Sendfinery checks the DNS records behind a domain's email. The domain check reads SPF, DKIM, DMARC and MX at once, follows every SPF include and counts the 10 DNS lookups SPF allows. Six single checks cover SPF, DKIM, DMARC, MX lookup, DNS lookup and an email header analyzer. Each check is a web page, a REST API route and an MCP tool, and runs without an account. With an account, Sendfinery checks your domains again every week and reads the DMARC aggregate reports that arrive at your report address.

A Dify tool plugin for the [Sendfinery API](https://sendfinery.com).

## Setup

1. Install **Sendfinery** from the Dify Marketplace (Plugins → Marketplace).
2. Open the plugin's tool settings and choose **Authorize**. Leave the API key empty to try the tools on the free daily allowance, or paste a [free Sendfinery API key](https://sendfinery.com/go/dify?to=/app/api-keys) for your account's monthly credits.

Without a key, every call from one network address shares the free daily allowance. On Dify Cloud the calls come from Dify's servers, so other users may draw on the same allowance. Once it is used up, the tool's error says where to get a key.

## Usage

Add the tools to a workflow, chatflow or agent. File inputs take a Dify file; JSON object and array inputs take JSON text. JSON answers come back as JSON, text and XML as text, documents as files. A tool that queues a job returns its id: poll it with the job tool, then fetch its result with the matching result tool.

| Tool | Endpoint | What it does |
|---|---|---|
| Get me | `GET /v1/me` | Your plan, remaining requests, and remaining credits |
| List watched domains | `GET /v1/domains` | List your watched domains |
| Watch domain | `POST /v1/domains` | Watch a domain |
| Get watched domain | `GET /v1/domains/{name}` | Get a watched domain's report |
| Unwatch domain | `DELETE /v1/domains/{name}` | Stop watching a domain |
| Check domain | `POST /v1/domaincheck/check` | Check a domain's email setup (SPF, DKIM, DMARC, MX) |
| Analyze email headers | `POST /v1/headers/analyze` | Analyze an email header |
| Lookup dns | `POST /v1/dns/lookup` | Look up a domain's DNS records |
| Lookup mx | `POST /v1/mx/lookup` | Look up a domain's mail servers (MX) |
| Check dmarc | `POST /v1/dmarc/check` | Check a domain's DMARC policy |
| Check dkim | `POST /v1/dkim/check` | Check a domain's DKIM keys |
| Check spf | `POST /v1/spf/check` | Check a domain's SPF record |

## Connection

The plugin connects to `https://api.sendfinery.com` over HTTPS and sends your API key, when you set one, in the `X-API-Key` header; the Dify instance needs outbound network access to that endpoint. API reference: https://sendfinery.com/docs

## Source and support

Source repository: https://github.com/sendfinery-com/sendfinery-integrations/tree/main/dify

Support: https://sendfinery.com/support
