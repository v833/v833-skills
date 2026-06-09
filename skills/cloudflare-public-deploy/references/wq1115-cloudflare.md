# wq1115.com Cloudflare Deployment Reference

Use this reference for codex.wq1115.com-style public deployment.

## Known Stable Facts

- Zone: `wq1115.com`
- Zone ID: `04498817fcaeec8126b837860322bb7c`
- Existing Cloudflare Tunnel name: `server-portal-dash-23-144-68-19`
- Existing Cloudflare Tunnel ID: `2d444dad-bbf4-4bf2-9fb9-3fbe9b66205a`
- Tunnel CNAME target: `2d444dad-bbf4-4bf2-9fb9-3fbe9b66205a.cfargotunnel.com`
- Tunnel config source: Cloudflare-managed
- Server-side tunnel container: `server-portal-cloudflared`
- Server-side compose path: `/opt/server-portal/docker-compose.yml`
- Server-side token file: `/opt/server-portal/cloudflared/token`
- Server-side tunnel command should use HTTP/2: `tunnel --no-autoupdate --protocol http2 run --token-file /etc/cloudflared/token`
- Docker network gateway from tunnel container to host: `172.22.0.1`
- Example proven route: `codex.wq1115.com -> http://172.22.0.1:5800`
- Catch-all ingress should remain: `http_status:404`
- Current full-site SSL/TLS mode was recorded as `Full`; do not change it for app deployment.

## Local Secret

This public repository does not include a real Cloudflare API token.

Use one of:

- `CLOUDFLARE_API_TOKEN`
- `references/private-token.md` copied locally from `references/private-token.example.md`
- `$HOME\.codex\secrets\cloudflare_api_token.dpapi`

Never copy a token into repository-tracked files, notes, command output, or final responses.

## API Shape

Prefer Cloudflare v4 API with `Authorization: Bearer <token>`.

Common endpoints:

- List DNS records:
  `GET https://api.cloudflare.com/client/v4/zones/{zone_id}/dns_records?type=CNAME&name={hostname}`
- Create DNS record:
  `POST https://api.cloudflare.com/client/v4/zones/{zone_id}/dns_records`
  with JSON like:
  `{ "type": "CNAME", "name": "<host>", "content": "2d444dad-bbf4-4bf2-9fb9-3fbe9b66205a.cfargotunnel.com", "proxied": true, "comment": "<app> via existing tunnel" }`
- Update DNS record:
  `PUT https://api.cloudflare.com/client/v4/zones/{zone_id}/dns_records/{record_id}`
- Get tunnel configuration:
  `GET https://api.cloudflare.com/client/v4/accounts/{account_id}/cfd_tunnel/{tunnel_id}/configurations`
- Update tunnel configuration:
  `PUT https://api.cloudflare.com/client/v4/accounts/{account_id}/cfd_tunnel/{tunnel_id}/configurations`

If account ID is needed, derive it from the API token by listing accounts:
`GET https://api.cloudflare.com/client/v4/accounts`

## Ingress Update Rules

Preserve existing ingress entries. Add the new hostname before the catch-all:

```json
{
  "hostname": "<subdomain>.wq1115.com",
  "service": "http://172.22.0.1:<port>"
}
```

Keep the final entry:

```json
{ "service": "http_status:404" }
```

## Verification

Use PowerShell 7 and UTF-8. Hide authorization headers in all output.

Minimum verification:

1. Local app responds on the chosen port.
2. Cloudflare DNS record exists and is proxied.
3. Tunnel configuration contains the hostname and service.
4. `Invoke-WebRequest https://<hostname>/` returns a successful status or the expected app response.
