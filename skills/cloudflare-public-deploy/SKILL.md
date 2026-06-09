---
name: cloudflare-public-deploy
description: Use this when the user asks to generate, build, create, run, publish, expose, deploy, or share a new program, website, web app, demo, frontend, service, port, localhost app, or Codex-created project on the public internet through Cloudflare, Cloudflare Tunnel, wq1115.com, codex.wq1115.com-style deployment, public URL, HTTPS URL, domain, subdomain, or direct公网访问. Trigger phrases include "帮我生成一个新程序/网页", "直接部署", "公网端口访问", "公网访问", "给我一个公网链接", "接管 cloudflare", "Cloudflare Tunnel", "wq1115.com 子域名", "部署到公网", "expose this app", "public URL", and "make it accessible online".
---

# Cloudflare Public Deploy

Core rule: never print, paste, commit, or store Cloudflare tokens in plaintext. This public skill must not contain real secrets.

## Workflow

1. Build or run the user's app locally first.
   - Identify the listening host and port.
   - Verify it returns HTTP 200 or a useful app response locally.
   - Prefer binding dev servers to `0.0.0.0` only when the deployment path requires host access.
2. If the user modifies an already public app, update the public deployment promptly.
   - Rebuild or restart the app as required by the project.
   - Preserve the existing public hostname unless the user asks for a new one.
   - Reuse existing DNS and Tunnel ingress when the port/host did not change.
   - If the listening port changed, update only that hostname's ingress service.
   - Verify the public HTTPS URL after every user-requested change.
3. Load deployment facts only when needed.
   - Read `references/wq1115-cloudflare.md` for zone, tunnel, DNS target, token source, API workflow, and HTTP/2 tunnel note.
   - Read a local private token file only when a Cloudflare API call requires the token.
4. Choose a public hostname.
   - Default pattern: `<short-app-name>.wq1115.com`.
   - Reuse an existing hostname only if the user explicitly asked for that name.
   - If overwriting an existing DNS record or tunnel ingress hostname, ask for confirmation first.
5. Use the existing Cloudflare Tunnel pattern.
   - DNS: create/update proxied CNAME to the tunnel target.
   - Tunnel ingress: map hostname to `http://172.22.0.1:<port>` for services running on the tunnel host.
   - Keep the existing catch-all `http_status:404`.
6. Verify end to end.
   - Test local service.
   - Test Cloudflare DNS/API state.
   - Test `https://<hostname>/` from Windows.
   - Report the public URL and concise verification result.

## Token Handling

Resolve a token in this order:

1. `CLOUDFLARE_API_TOKEN` environment variable.
2. A local private file copied from `references/private-token.example.md` to `references/private-token.md`.
3. A local DPAPI encrypted file, if present, such as `$HOME\.codex\secrets\cloudflare_api_token.dpapi`.

Do not commit `references/private-token.md`. Do not echo authorization headers.

PowerShell DPAPI fallback pattern:

```powershell
$secretPath = Join-Path $HOME ".codex\secrets\cloudflare_api_token.dpapi"
$secure = Get-Content -LiteralPath $secretPath -Encoding UTF8 | ConvertTo-SecureString
$bstr = [Runtime.InteropServices.Marshal]::SecureStringToBSTR($secure)
try { $cfToken = [Runtime.InteropServices.Marshal]::PtrToStringBSTR($bstr) }
finally { [Runtime.InteropServices.Marshal]::ZeroFreeBSTR($bstr) }
```

After API calls, clear `$cfToken` when practical.

## Confirmation Gates

Ask before:
- Replacing an existing public hostname.
- Changing global SSL/TLS settings.
- Deleting DNS records, Workers, routes, or tunnel ingress entries.
- Stopping remote services unrelated to the current app.

No extra confirmation is needed for creating a new subdomain for a freshly built app when the user asked for public deployment.
No extra confirmation is needed for redeploying or restarting an app after the user requested code/content changes for that same public app.

## Anti-Patterns

- Do not deploy only to localhost and call the task done.
- Do not leave a public app stale after making user-requested changes; redeploy/restart and verify the public URL.
- Do not expose secrets in final responses, logs, skill files, Obsidian notes, commits, or generated deliverables.
- Do not create a new Cloudflare account, tunnel, zone, or Pages project unless the existing tunnel cannot serve the app.
- Do not change unrelated DNS records or tunnel routes.
- Do not use `cloudflared` or `wrangler` assumptions before checking whether they exist; the API flow works without them.
