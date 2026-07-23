---
name: dash-wq1115-register
description: Register, update, or list websites/apps in the Server Portal at dash.wq1115.com (apps.json catalog on host 103.240.199.204). Use when the user asks to 登记到 dash、加到 dash.wq1115.com、Server Portal 应用列表、门户收录、监控入口、apps.json、把网站加入面板, or after a new wq1115.com public app should appear on the dashboard. Complements cloudflare-public-deploy (public URL/DNS/Tunnel); this skill covers portal catalog + origin runtime on the portal host.
---

# Dash wq1115 Register

把已部署（或即将部署）的网站/服务登记进 `https://dash.wq1115.com/` 门户目录。

公网域名 / Tunnel / DNS 走 **cloudflare-public-deploy**。本 skill 负责：

1. 在门户机上保证 origin 可访问
2. 写入 `/opt/server-portal/config/apps.json`
3. 端到端校验

详细主机、字段与样例见 `references/server-portal.md`（需要时再读）。

## When to use

- 「把 xxx 登记到 dash」
- 「加到 dash.wq1115.com 项目/面板」
- 新建 `*.wq1115.com` 后要求门户可见
- 更新已有条目（端口、路径、描述、外链）

## Preconditions

- Windows 本机可 SSH：`ssh 103.240.199.204`（`~/.ssh/config` 已配）
- 门户机：`103.240.199.204`，目录 `/opt/server-portal`
- 若需要公网 HTTPS：先完成或并行使用 `cloudflare-public-deploy`
- **禁止**把 Basic Auth 密码、Cloudflare token、SSH 私钥写进 skill / 仓库 / 回复

## Workflow

### 1. 收集登记信息

最少需要：

| 字段 | 说明 | 示例 |
|------|------|------|
| `id` | 稳定短 id，小写+连字符 | `torch` |
| `name` | 展示名 | `Torch 侵蚀收益决策台` |
| `externalUrl` | 公网入口（无公网可省略） | `https://torch.wq1115.com/` |
| `healthUrl` | 门户健康检查，优先本机 loopback | `http://127.0.0.1:5811/` |
| `deployPath` | 部署目录或说明 | `/opt/torch` |
| `port` | 监听端口 | `5811` |
| `category` / `kind` | 分类与类型 | `业务` / `业务应用` |

先查是否已存在：

```bash
ssh 103.240.199.204 'python3 -c "import json;d=json.load(open(\"/opt/server-portal/config/apps.json\",encoding=\"utf-8\"));print([a[\"id\"] for a in d[\"apps\"]])"'
```

覆盖已有 `id` 或同名 hostname 前先确认。

### 2. 保证 origin 在门户机可用

在 `103.240.199.204` 上：

1. 部署代码到稳定路径（推荐 `/opt/<id>`）
2. 进程常驻（优先 **pm2**，与现网一致）
3. 校验：
   - `ss -lntp | grep <port>`
   - `curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:<port>/`
   - 若 Tunnel 指到网关：`curl http://172.22.0.1:<port>/` 也应通

**静态站（推荐，与 torch / key-material-card 一致）：**

```bash
# 上传静态文件到 /opt/<id> 后：
pm2 delete <id> 2>/dev/null
pm2 start /usr/bin/python3 --name <id> --interpreter none -- \
  -m http.server <port> --bind 0.0.0.0 --directory /opt/<id>
pm2 save
```

**Node 应用：** 使用项目自身启动方式 + `pm2`/`ecosystem`，端口绑定 `0.0.0.0` 或至少对 `172.22.0.1` 可达。

### 3. 公网入口（如需要）

若用户要 `https://<name>.wq1115.com`：

1. 调用 **cloudflare-public-deploy**
2. DNS：proxied CNAME → 现有 Tunnel
3. Ingress：`hostname` → `http://172.22.0.1:<port>`（catch-all `http_status:404` 保留）
4. 校验 `https://<hostname>/`

本机已有 DNS+ingress 时不要重复改无关记录。

### 4. 写入 apps.json

路径：`/opt/server-portal/config/apps.json`  
挂载：只读进 `server-portal` 容器；门户约 **3s** 缓存，一般**无需**重启容器。

规则：

1. **先备份**：`apps.json.bak.YYYYMMDDHHMMSS`
2. 用 Python/`jq` 改 JSON，禁止手工截断
3. `id` 唯一；插入位置：同类业务条目附近（常在 `sample-demand` 后 / `cloudflared` 前）
4. 外部机应用用 `runtime.type=external` + `external: true`（见 reference）
5. `logs` 可选；collector **仅支持** `docker` / `journal`。pm2 应用不要写 `logs.type=pm2`（会告警 unsupported log type），与 gold-monitor 一样省略即可。
6. 写完后在容器内确认：

```bash
docker exec server-portal node -e "const d=require('/app/config/apps.json');console.log(d.apps.some(a=>a.id==='<id>'))"
```

最小本机应用条目模板：

```json
{
  "id": "<id>",
  "name": "<显示名>",
  "kind": "业务应用",
  "category": "业务",
  "description": "<一句话>",
  "externalUrl": "https://<id>.wq1115.com/",
  "healthUrl": "http://127.0.0.1:<port>/",
  "deployPath": "/opt/<id>",
  "runtime": { "type": "listen", "name": "<id>" },
  "ports": [{ "port": <port>, "scope": "local" }]
}
```

### 5. 验证清单

- [ ] origin：`http://127.0.0.1:<port>/` → 2xx
- [ ] （可选）公网：`https://<hostname>/` → 2xx 或预期响应
- [ ] `apps.json` 含该 `id`；容器可读到同一份
- [ ] `pm2 save`（若用了 pm2）已执行
- [ ] 向用户汇报：外链、端口、deployPath、备份文件名

## Update / remove

- **更新**：改 origin 后同步 `healthUrl`/`ports`/`deployPath`/`externalUrl`；备份后再写
- **删除条目**：先确认；备份后从 `apps` 数组移除；**不要**顺手删无关 DNS/Tunnel/进程，除非用户明确要求下线

## Anti-patterns

- 只改 apps.json、origin 未监听就宣称完成
- 把登记当成「只配 Cloudflare」而跳过 dash 目录
- 在 skill/git 中写入密码或 token
- 重启/停止无关容器与 pm2 进程
- 为 pm2/listen 应用写 `logs.type=pm2`（collector 仅支持 docker/journal，会导致 dash 警告）
- 覆盖同名 `id` 不询问
- 改 SSL 全局模式或删 catch-all ingress

## Relationship

| Skill | 职责 |
|-------|------|
| `cloudflare-public-deploy` | DNS、Tunnel、公网 HTTPS |
| `dash-wq1115-register` | 门户机运行时 + `apps.json` 登记 |

两者常一起用：先公网可达，再登记门户；或先本机服务，再公网，再登记。