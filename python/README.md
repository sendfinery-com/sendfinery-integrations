# Sendfinery — Python SDK

Check a domain's SPF, DKIM, DMARC and MX records, look up DNS and read email headers. Web, API, MCP.

```sh
pip install sendfinery
```

[Get an API key](https://sendfinery.com/go/pypi-sdk?to=/app/api-keys) and pass it to the client:

```python
import os

from sendfinery import AuthenticatedClient
from sendfinery.api.account import get_me

client = AuthenticatedClient(
    base_url="https://api.sendfinery.com",
    token=os.environ["SENDFINERY_API_KEY"],
    auth_header_name="X-API-Key",
    prefix="",
)
print(get_me.sync(client=client))
```

Every operation is a module with `sync`, `sync_detailed`, `asyncio` and `asyncio_detailed`; file fields take a `sendfinery.types.File(payload=..., file_name=..., mime_type=...)`.

## Operations

| Operation | Module | What it does |
|---|---|---|
| `GET /v1/me` | `sendfinery.api.account.get_me` | Your plan, remaining requests, and remaining credits |
| `GET /v1/domains` | `sendfinery.api.watched_domains.list_watched_domains` | List your watched domains |
| `POST /v1/domains` | `sendfinery.api.watched_domains.watch_domain` | Watch a domain |
| `GET /v1/domains/{name}` | `sendfinery.api.watched_domains.get_watched_domain` | Get a watched domain's report |
| `DELETE /v1/domains/{name}` | `sendfinery.api.watched_domains.unwatch_domain` | Stop watching a domain |
| `POST /v1/domaincheck/check` | `sendfinery.api.domain_check.check_domain` | Check a domain's email setup (SPF, DKIM, DMARC, MX) |
| `POST /v1/headers/analyze` | `sendfinery.api.headers.analyze_email_headers` | Analyze an email header |
| `POST /v1/dns/lookup` | `sendfinery.api.dns.lookup_dns` | Look up a domain's DNS records |
| `POST /v1/mx/lookup` | `sendfinery.api.mx.lookup_mx` | Look up a domain's mail servers (MX) |
| `POST /v1/dmarc/check` | `sendfinery.api.dmarc.check_dmarc` | Check a domain's DMARC policy |
| `POST /v1/dkim/check` | `sendfinery.api.dkim.check_dkim` | Check a domain's DKIM keys |
| `POST /v1/spf/check` | `sendfinery.api.spf.check_spf` | Check a domain's SPF record |

Generated with openapi-python-client from [`openapi.sdk.json`](../openapi.sdk.json). API reference: https://sendfinery.com/docs · Support: https://sendfinery.com/support
