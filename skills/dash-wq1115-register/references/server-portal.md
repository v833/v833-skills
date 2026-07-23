# Server Portal reference (dash.wq1115.com)

## Host facts

- Public portal: `https://dash.wq1115.com/`（Basic Auth；凭据仅存服务器 `.env`，勿写入 skill）
- Portal host (current): `103.240.199.204`
- SSH (from this Windows machine): `ssh 103.240.199.204`
- Install path: `/opt/server-portal`
- App catalog: `/opt/server-portal/config/apps.json`
- Compose: `/opt/server-portal/docker-compose.yml`
- Containers:
  - `server-portal` — UI/API，本机映射 `127.0.0.1:8091` → 容器 `3000`
  - `server-portal-cloudflared` — Tunnel connector
- Docker network: `server-portal-migrated`，subnet `172.22.0.0/16`，gateway **`172.22.0.1`**
- Tunnel ingress for host-local services: `http://172.22.0.1:<port>`
- Portal config cache TTL: ~`CACHE_TTL_MS` default **3000ms**（改 apps.json 后刷新即可）

## apps.json shape

```json
{
  "version": 3,
  "apps": [ /* AppEntry */ ]
}
```

### AppEntry fields

| Field | Required | Notes |
|-------|----------|--------|
| `id` | yes | unique stable slug |
| `name` | yes | UI title |
| `kind` | recommended | e.g. 业务应用 / 入口面板 / 外部应用 |
| `category` | recommended | 平台 / 存储 / 开发 / 业务 / 观测 / 网络 / 系统 / 外部 |
| `description` | recommended | one line |
| `externalUrl` | if public | `https://..../` |
| `healthUrl` | recommended | prefer `http://127.0.0.1:<port>/` on portal host |
| `deployPath` | recommended | absolute path or short note |
| `runtime.type` | yes | `docker` \| `systemd` \| `listen` \| `external` |
| `runtime.name` | yes | process/unit/container name |
| `runtime.host` | external only | e.g. `154.40.58.139` |
| `ports[]` | if any | `{ "port": number, "scope": "local"\|"public" }` |
| `logs` | optional | **only** `{ "type": "docker"\|"journal", "name": "..." }` — never `pm2` |
| `external` | external apps | `true` |
| `host` | external apps | remote host label |

### runtime.type guide

- `listen` — 本机进程（pm2/node/python 等），dash 按端口/名字监控
- `docker` — 本机容器
- `systemd` — systemd unit
- `external` — 非本机或纯外链；`healthUrl` 可用公网 URL

## Logs support (collector)

`scripts/collector.mjs` → `collectLogs()` **only** supports:

- `docker` → `docker logs --tail N <name>`
- `journal` → `journalctl -u <name> ...`

Do **not** set `logs.type=pm2` (or any other type). Unsupported types mark the app as `warning` with reason:

`log read failed: unsupported log type`

For pm2 / static listen apps (torch, gold-monitor, key-material-card, etc.): **omit the `logs` field entirely**. Runtime + port + healthUrl are enough.

## Safe edit recipe (remote)

Prefer scp a small Python script to avoid PowerShell quoting issues:

```python
import json, shutil, time
from pathlib import Path
p = Path("/opt/server-portal/config/apps.json")
bak = p.with_suffix(p.suffix + f".bak.{time.strftime('%Y%m%d%H%M%S')}")
shutil.copy2(p, bak)
data = json.loads(p.read_text(encoding="utf-8"))
apps = data["apps"]
entry = { /* ... */ }
if any(a.get("id") == entry["id"] for a in apps):
    raise SystemExit("id exists; confirm before overwrite")
ids = [a.get("id") for a in apps]
if "sample-demand" in ids:
    apps.insert(ids.index("sample-demand") + 1, entry)
elif "cloudflared" in ids:
    apps.insert(ids.index("cloudflared"), entry)
else:
    apps.append(entry)
data["apps"] = apps
p.write_text(json.dumps(data, ensure_ascii=False, indent=2) + "\n", encoding="utf-8")
print("backup", bak)
```

## Static site pattern (torch)

1. Pack local site → scp → `/opt/torch`
2. `pm2 start python3 http.server 5811 --directory /opt/torch` then `pm2 save`
3. Tunnel maps `torch.wq1115.com` → `http://172.22.0.1:5811` (and/or Cloudflare Worker for static)
4. apps.json entry `id=torch` with `runtime.type=listen`, **no `logs` field**

## Port hygiene

- Prefer free high ports already in use nearby: `58xx` for internal web UIs, avoid colliding with `8091`(portal), `5800`(codex), `5815`(gold-monitor), `5816`(raw-materials), `5174`(sample-demand), `3001`(bank-reconciliation), `18765`(key-material-card)
- Check: `ss -lntp` before binding

## Verification commands

```bash
# list ids
python3 -c 'import json;print([a["id"] for a in json.load(open("/opt/server-portal/config/apps.json",encoding="utf-8"))["apps"]])'

# container sees config
docker exec server-portal node -e "console.log(require('/app/config/apps.json').apps.map(a=>a.id).join(','))"

# origin
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:<port>/
curl -s -o /dev/null -w "%{http_code}\n" http://172.22.0.1:<port>/
```

From Windows:

```powershell
Invoke-WebRequest https://<hostname>/ -TimeoutSec 20
```

## Out of scope

- Creating Cloudflare accounts/tunnels/zones
- Changing global SSL mode
- Storing or printing portal Basic Auth password