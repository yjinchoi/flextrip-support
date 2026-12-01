---
lang: en
title: Connect an AI agent (MCP)
permalink: /en/ai-agent/
alt: /ai-agent/
description: Let an AI agent such as Claude Code read and edit your Flex Trip Planner trips, places, costs and checklists through your own gateway. Covers installing the gateway, connecting the app and agents, skills, file transfer and troubleshooting.
---
{%- comment -%}
Screenshots: see the list in /ai-agent.md (same file names). The English page also uses mcp-help-en
(in-app help shown in English when the device language is not Korean). The rest of the app UI is Korean,
so the app screenshots are shared by both pages. No image files exist yet; capture them before publishing.
{%- endcomment -%}
# Connect an AI agent (MCP)

<p class="lead">Ask an AI agent such as Claude Code to "plan 4 days in Osaka" or "add the hotel from this booking email", and it reads and edits the trips in Flex Trip Planner directly. Your data goes only to the gateway you run and the agent you choose.</p>

<div class="toc" role="navigation" aria-label="On this page">
<ol>
  <li><a href="#what">What MCP is and what you can do</a></li>
  <li><a href="#requirements">Requirements</a></li>
  <li><a href="#install">Install the gateway (Docker)</a></li>
  <li><a href="#admin">Admin UI: server, app token, API key, logs</a></li>
  <li><a href="#app">Connect the app</a></li>
  <li><a href="#agents">Connect your agent</a></li>
  <li><a href="#skills">The 12 skills, with example prompts</a></li>
  <li><a href="#files">Uploading and downloading files</a></li>
  <li><a href="#trouble">Troubleshooting</a></li>
  <li><a href="#privacy">Privacy and security</a></li>
</ol>
</div>

<p class="tip">The app's menus are in Korean. On this page, Korean labels are shown in bold followed by an English translation, for example <strong>AI 에이전트 연결(MCP)</strong> (AI agent connection). The in-app help for this feature appears in English when your device language is not Korean.</p>

## What MCP is and what you can do {#what}

**MCP (Model Context Protocol)** is an open standard that lets AI agents use an app's features as "tools". Starting with version 1.2.0, Flex Trip Planner runs an MCP server inside the app and offers almost everything you can do on screen as about 40 tools.

```
AI agent ──HTTPS /mcp/flextrip──▶ mcp-gateway ◀──WSS /tunnel── Flex Trip Planner (iPhone)
(Claude Code…)  API key mgw_key_…   (your server)    app token mgw_app_…
```

- An iPhone app can't accept incoming connections. Instead, **the app opens an outgoing connection (a tunnel) to the gateway**, and your agent connects to the gateway as if it were an ordinary MCP server.
- The gateway, [mcp-gateway](https://github.com/yjinchoi/mcp-gateway), is open source (MIT) and **you run it yourself** on your computer, NAS or server. The developer of the app does not operate any server for this.
- Your trip data stays on your device. Only the results of the tools your agent calls pass through your gateway to your agent.

Things you can hand off to an agent:

- Create trips, search for and save places, fill in visits for each day and how you get between them (time and cost)
- Optimize a day's route, discount passes and costs (using the app's own calculators)
- Register hotels and flights from a booking email or PDF text; build a checklist
- Review a trip, write a summary for travel companions, tidy your place library
- Import and export KML, KMZ and CSV; download and restore backups (files are transferred directly, not through the chat)
- Run "back up now" to a cloud account you've already connected, sync iCloud now, and get **links** for directions and map apps

What it can't do: tips (in-app purchases), microphone recording, connecting cloud accounts (Google or Dropbox sign-in), opening map apps on your phone, or anything while the app is closed or in the background.

{% include shot.html src="mcp-help-en" alt="In-app help for the AI agent connection, shown in English" caption="In-app help: 도움말 · 설정 방법 (Help and setup) on the AI agent connection screen" %}

This page expands on the in-app help with more detail and screenshots.

## Requirements {#requirements}

| You need | Details |
| --- | --- |
| Flex Trip Planner 1.2.0 or later (iPhone) | The version with Settings › **AI 에이전트 연결(MCP)** (AI agent connection) |
| mcp-gateway 0.3.0 or later | Docker image `ghcr.io/yjinchoi/mcp-gateway` (amd64 and arm64). Thanks to the image defaults, `PUBLIC_URL` is the only value you need. Pinning a version is recommended |
| A device that runs Docker | A Mac or Windows PC (Docker Desktop), a Synology or QNAP NAS, or a Linux server. Something that stays on is most convenient |
| **An HTTPS address** | App Store and TestFlight builds only accept secure `wss://` addresses. Use a domain with Caddy, Tailscale Serve, or another HTTPS proxy |
| An MCP-capable agent | Claude Code, Claude Desktop, or any client that supports Streamable HTTP with a Bearer header |

The connection stays up **only while the app is on screen** (an iOS background limit). Keep the app open while your agent is working.

## Install the gateway (Docker) {#install}

Whichever method you choose, three things matter:

1. Keep the public port **8080** (agents at `/mcp/…`, the app at `/tunnel`, files at `/files/…`) separate from the admin UI port **8081**. **Never expose 8081 to the internet.**
2. Set `PUBLIC_URL` to **the public https address** (for example `https://gw.example.com`, no trailing `/`). The tunnel, MCP and file relay URLs are built from it.
3. **Always mount** the `/data` folder as a volume or host folder. When you recreate the container, mount the same folder so your servers and tokens are kept.

### Quickest start (docker run)

If you already have a reverse proxy with HTTPS, start the gateway with one command and point the proxy at port `8080` (WebSocket must be allowed).

```bash
docker run -d --name mcp-gateway --restart unless-stopped \
  -p 127.0.0.1:8080:8080 -p 127.0.0.1:8081:8081 \
  -e PUBLIC_URL=https://gw.example.com \
  -v mcp-gateway-data:/data \
  ghcr.io/yjinchoi/mcp-gateway:0.3.0
docker logs mcp-gateway | grep -A3 "Initial admin"   # one-time admin password, shown once
```

- The 0.3.0+ image ships with defaults, so **`PUBLIC_URL` is the only value you need** — `ADMIN_PORT=8081` (admin UI on its own port), `TRUST_PROXY=true` (trust one reverse-proxy hop), `COOKIE_SECURE=auto` (Secure cookie over HTTPS, sign-in also works over `http://` on your LAN), and empty `PUID`/`PGID` (runs as the owner of the `/data` folder).
- The public port 8080 is bound to `127.0.0.1` so only a proxy on the same machine (Caddy, Tailscale Serve, DSM) can reach it. With `TRUST_PROXY=true` (the default), anyone who can reach 8080 directly could spoof their IP and dodge the sign-in lockout. If you expose it directly to the internet without a proxy, use `-p 8080:8080` with `-e TRUST_PROXY=false`.
- To use Docker Hub instead, change the image to `yjinchoi/mcp-gateway:0.3.0`.
- Admin UI: http://localhost:8081 on the same machine. If you left `ADMIN_PASSWORD` empty and sign in with the one-time password from the log, you'll be asked to change it (12+ characters) on first sign-in.

### With a domain: docker compose + Caddy (automatic HTTPS)

If your domain's DNS points at the server and ports 80 and 443 are open, the repository's `docker-compose.yml` runs the gateway together with Caddy, which gets Let's Encrypt certificates automatically.

```bash
mkdir mcp-gateway && cd mcp-gateway
for f in docker-compose.yml .env.example deploy/Caddyfile; do
  curl -fsSL --create-dirs -o "$f" "https://raw.githubusercontent.com/yjinchoi/mcp-gateway/main/$f"
done
cp .env.example .env
# Edit .env:
#   MCP_GATEWAY_VERSION=0.3.0
#   GATEWAY_DOMAIN=gw.example.com
#   PUBLIC_URL=https://gw.example.com
#   ADMIN_PASSWORD=            (leave empty for a one-time password in the logs)
docker compose up -d
docker compose logs gateway | grep -A3 "Initial admin"
```

- Only `/mcp/*`, `/tunnel`, `/files/*` and `/healthz` are reachable from the internet. Caddy answers 404 for everything else.
- The admin UI listens only on the server's `127.0.0.1:8081`. From another machine, run `ssh -L 8081:127.0.0.1:8081 <server>` and open http://localhost:8081.

### Mac and Windows: Docker Desktop

1. Install and start [Docker Desktop](https://www.docker.com/products/docker-desktop/).
2. Run the `docker run` command above in Terminal (or PowerShell on Windows; in PowerShell replace the trailing `\` with a backtick, or put it all on one line).
3. Your iPhone needs an HTTPS address to connect. **Tailscale Serve** (below) is the easiest way, and it also works away from home.
4. The gateway stops when the computer sleeps. Keep it awake while you use the agent.

### Synology NAS (Container Manager) and QNAP NAS (Container Station)

1. **Create a folder**: In File Station, create `docker/mcp-gateway`.
2. **Get the image**: In Container Manager › Registry, download `yjinchoi/mcp-gateway`, or go to Image › Add › From URL, enter `ghcr.io/yjinchoi/mcp-gateway` and choose tag `0.3.0`. QNAP Container Station uses the same image name.
3. **Create the container**
   - Ports: local `8080` → container `8080`, local `8081` → container `8081`. **Don't forward 8081 on your router.**
   - Volume: `docker/mcp-gateway` → `/data`
   - Environment: the image defaults come pre-filled. **Enter only `PUBLIC_URL`** (for example `https://gw.yourdomain.com` or `https://nas.<tailnet>.ts.net`, no trailing `/`). Add `ADMIN_PASSWORD` if you want to choose the first password yourself
   - Turn on auto-restart.
4. **Admin UI**: `http://<NAS address>:8081` from your home network (`COOKIE_SECURE=auto` lets you sign in over http). For more safety, serve the admin UI over HTTPS with Tailscale Serve (below)
5. **Publish over HTTPS**: Use Tailscale Serve (below), or in DSM go to Control Panel › Login Portal › Advanced › **Reverse Proxy**, create HTTPS → `localhost:8080`, and add **WebSocket** under Custom Header. On QNAP, set up the same rule in the QTS reverse proxy.

The gateway does not run as root. With `PUID` and `PGID` left empty (the default), it runs as the owner of the `/data` folder, so your NAS shared folder keeps its permissions. If the folder is owned by root, it runs as `1000:1000` and hands the folder to that user.

### Linux server

Install Docker Engine and the compose plugin, then follow **docker compose + Caddy** above. In your firewall, open only 80 and 443 and keep 8080 and 8081 closed (Caddy reaches the gateway over the internal Docker network).

### No domain? Tailscale Serve

Install [Tailscale](https://tailscale.com/) on the gateway machine, your iPhone and the computer running your agent, and sign in to the same account (tailnet). You get an HTTPS address without a domain or port forwarding.

```bash
tailscale serve --bg http://127.0.0.1:8080
# Optional: the admin UI over HTTPS, inside your tailnet only
tailscale serve --bg --https=8443 http://127.0.0.1:8081
```

- The address is `https://<machine name>.<tailnet name>.ts.net`. Set it as `PUBLIC_URL` and recreate the container.
- Serve is reachable **only from devices in your tailnet**. The Tailscale VPN must be on on your iPhone for the app to connect.
- If your agent runs outside your tailnet (for example in the cloud), Tailscale **Funnel** can publish the gateway to the internet. Even then, never publish the admin UI (8081).

### Environment variables

| Variable | Default | Description |
| --- | --- | --- |
| `PUBLIC_URL` | (empty) | **The public https address — usually the only value you set.** Used for tunnel, MCP and file relay URLs. If empty, the gateway guesses from the request and shows a warning in the admin UI |
| `PORT` | 8080 | Public port (MCP, tunnel, files) |
| `ADMIN_PORT` | 8081 | Port for the admin UI and API only. Never expose it to the internet |
| `TRUST_PROXY` | true | Trusts one reverse-proxy hop (or Tailscale) and records the real client IP. Set to `false` if the gateway is exposed directly without a proxy |
| `COOKIE_SECURE` | auto | Admin UI cookie: Secure when opened over HTTPS, plain on an `http://` LAN address. `true` means HTTPS only |
| `ADMIN_USERNAME` / `ADMIN_PASSWORD` | admin / generated | The first admin account, created when the database is empty |
| `PUID` / `PGID` | (empty) | uid and gid to run as. Empty means the owner of `/data` (`1000:1000` if that is root) |
| `REQUEST_TIMEOUT_MS` | 60000 | How long to wait for the app to answer (can be changed per server in the admin UI) |
| `WAIT_FOR_DEVICE_MS` | 10000 | How long to wait for the app to reconnect after a short drop |
| `SESSION_IDLE_TIMEOUT_MS` | 3600000 | Idle timeout for agent sessions (1 hour) |
| `DEFAULT_RATE_LIMIT_PER_MIN` | 600 | Requests per minute per API key (0 = unlimited) |
| `LOG_RETENTION_DAYS` / `LOG_MAX_ROWS` | 14 / 500000 | How long, and how many, request log rows to keep |
| `FILES_ENABLED` | true | File relay (direct uploads and downloads between app and agent) |
| `FILES_MAX_BYTES` | 52428800 | Maximum size per file (50 MiB). Raise it to transfer large backups (the app allows backups up to 200 MB) |
| `FILES_SERVER_QUOTA_BYTES` / `FILES_GLOBAL_QUOTA_BYTES` | 200 MiB / 1 GiB | Total file storage per server and overall |
| `MCP_ALLOWED_ORIGINS` | (empty) | Browser origins allowed to call `/mcp`. Usually leave empty |

<p class="tip">Defaults are for the 0.3.0+ image. <strong>On 0.2.x</strong> the defaults differ, so set them yourself: <code>ADMIN_PORT=8081</code> (if unset, the admin UI is also served on the public port 8080), <code>TRUST_PROXY=true</code> behind a proxy, and <code>COOKIE_SECURE=false</code> if you open the admin UI over <code>http://</code>. Upgrading to 0.3.0 or later is recommended (recreate it with the same <code>/data</code> and your tokens and keys stay).</p>

### Persistence, upgrades and backups

- **Persistence**: Servers, app token hashes, API key hashes and logs live in SQLite (`gateway.db*`) under `/data`. They are kept as long as you don't delete the volume.
- **Upgrading**: Change the tag to the new version and recreate the container with the same volume.

  ```bash
  # compose: change MCP_GATEWAY_VERSION in .env, then
  docker compose pull && docker compose up -d
  # docker run: remove and start again with the same -v
  docker pull ghcr.io/yjinchoi/mcp-gateway:<new version>
  docker rm -f mcp-gateway && docker run … -v mcp-gateway-data:/data ghcr.io/yjinchoi/mcp-gateway:<new version>
  ```

  On a NAS, download the new tag and recreate the container with the same folder mapping. Your tokens and keys keep working.
- **Backups**: Stop the gateway briefly and copy the data folder.

  ```bash
  docker stop mcp-gateway
  docker run --rm -v mcp-gateway-data:/data -v "$PWD":/backup alpine \
    tar czf /backup/mcp-gateway-backup.tgz -C /data .
  docker start mcp-gateway
  ```

  On a NAS, back up the `docker/mcp-gateway` folder with Hyper Backup or similar. The backup contains token hashes and request logs, so store it somewhere safe.
- **Forgot the admin password?** Run `docker exec -it mcp-gateway node dist/cli/resetPassword.js admin` (with compose: `docker compose exec gateway …`).

## Admin UI: server, app token, API key, logs {#admin}

The admin UI (port 8081) is currently in Korean only. The left menu reads **대시보드** (Dashboard) · **MCP 서버** (MCP servers) · **Agent API 키** (Agent API keys) · **요청 로그** (Request log) · **이벤트·감사** (Events and audit) · **관리자** (Admins).

### Add a server

In MCP 서버 › **+ 서버 추가** (Add server), enter a name (for example `FlexTrip`) and a **경로(slug)** (path, for example `flextrip`). Your agent URL becomes `https://gw.example.com/mcp/flextrip`.

{% include shot.html src="mcp-gw-server-add" wide=true alt="Gateway admin UI, Add MCP server dialog with name FlexTrip and path flextrip" caption="MCP servers › Add server" %}

### Issue an app token

Open the server you just created and choose **앱 토큰 › + 토큰 발급** (App tokens › Issue token). Give it a name such as "My iPhone". The `mgw_app_…` token is shown **only once**. Copy it straight into the app.

{% include shot.html src="mcp-gw-app-token" wide=true alt="App token issued dialog, token value hidden" caption="Server detail › App tokens › Issue token" %}

### Issue an API key

In **Agent API 키 › + 키 발급** (Agent API keys › Issue key), enter a name (for example "Claude Code – laptop") and select this server under **접근할 서버** (Servers to access). Optionally set a per-minute limit and an expiry date. The dialog shows the `mgw_key_…` key together with ready-made **Claude Code command**, **MCP client config (JSON)** and **curl check** snippets. The key is also shown only once.

{% include shot.html src="mcp-gw-api-key" wide=true alt="API key issued dialog with a Claude Code command and JSON config, key value hidden" caption="Agent API keys › Issue key" %}

### Server detail

Shows the connection info (agent MCP URL and app tunnel URL), whether the app is connected, open agent sessions, and the tools the app reported. Under **설정** (Settings) you can change the request timeout, how long to wait for the app, and whether the server is enabled.

- We recommend turning off **요청·응답 본문 기록** (Log request and response bodies). Then only the method, status and timing are logged, and none of your trip content is stored in the gateway's logs.
- If you turn on **파일 중계 URL에도 Agent API 키 요구** (Require the API key for file relay URLs), add an `Authorization` header to your `curl` commands.

{% include shot.html src="mcp-gw-server-detail" wide=true alt="Server detail: connection info, app connected, one agent session" caption="Server detail" %}

### Logs

**요청 로그** (Request log) lists each call with its tool, status and duration. **이벤트·감사** (Events and audit) shows connections, authentication failures and revocations. If a token or key leaks, **폐기** (Revoke) it right there and issue a new one. Revoking disconnects immediately.

{% include shot.html src="mcp-gw-logs" wide=true alt="Request log: time, method or tool, status, duration" caption="Request log" %}

## Connect the app {#app}

In Flex Trip Planner, open **설정** (Settings) › AI 에이전트 › **AI 에이전트 연결(MCP)** (AI agent connection).

{% include shot.html src="mcp-settings-off" alt="AI agent connection screen, turned off, with empty gateway address and app token fields" caption="First visit (off)" %}

1. In **게이트웨이 주소** (Gateway address), enter `wss://gw.example.com/tunnel` (your `PUBLIC_URL` with `https://` changed to `wss://`, plus `/tunnel`) and tap **주소 저장** (Save address). You can also copy the "app tunnel URL" from the server detail page in the admin UI.
2. Paste `mgw_app_…` into **앱 토큰** (App token) and tap **토큰 저장** (Save token). The token is stored only in the device keychain and is masked afterwards so only the prefix and the last 4 characters show (`mgw_app_…••••XXXX`); you can match the last characters against the token you issued in the admin UI. It is never included in backups, sync or exports.
3. Turn on **AI 에이전트 연결 켜기** (Turn on AI agent connection). As the line under the switch says, when turned on, the trip, place, cost and other data the agent requests is sent to the gateway you entered and the AI agent you connected. The developer does not receive this data. When the status changes from "연결 중…" (Connecting…) to "연결됨 · FlexTrip · Agent 0개" (Connected · FlexTrip · 0 agents), you're done. When an agent connects, its name appears after "연결된 Agent:" (Connected agents).
4. For long tasks, turn on **연결 중 화면 꺼짐 방지** (Keep the screen on while connected). If the screen turns off, the app goes to the background and the connection drops. This uses more battery.

<div class="shots">
{% include shot.html src="mcp-token-saved" alt="Address and token saved; only the start and the last 4 characters of the token are shown" caption="Address and token saved" %}
{% include shot.html src="mcp-settings-connected" alt="Status Connected · FlexTrip · 1 agent, with the connected agent's name" caption="Connected" %}
</div>

### Read-only (default) and read-write

- **읽기 전용** (Read-only) is on at first. The agent sees only the tools that read data, and gets `ERR_READ_ONLY` if it tries to change anything. Read-only tasks such as reviewing or summarizing a trip work as is.
- To let the agent create and edit trips, turn off read-only and tap **읽기·쓰기 허용** (Allow read and write) in the confirmation. From then on, the agent's changes apply **immediately, without asking**.
- Every change is recorded in the app's undo history. Undo it in the app, or ask the agent to "undo what you just changed". Turn read-only back on when you're finished.

{% include shot.html src="mcp-readonly-confirm" alt="Confirmation dialog asking whether the agent may change trips, with an Allow read and write button" caption="Turning off read-only" %}

### Recent requests

**최근 요청** (Recent requests), further down the same screen, shows the last 50 calls with time, tool, success or error, and duration. Arguments and results are not recorded; the list stays on this device and is not backed up or synced. Tap **비우기** (Clear) to remove it.

{% include shot.html src="mcp-recent-requests" alt="Recent requests: trips_list succeeded in 120 ms, trip_edit succeeded in 340 ms" caption="Recent requests" %}

### Keep the app on screen

iOS doesn't keep network connections alive for long once an app leaves the screen. So the app connects to the gateway **only while it is on screen**: it closes the connection when you switch to another app and reopens it automatically when you come back. If the agent calls while the app is closed, it gets error `-32010` (app offline). The gateway holds requests for a short drop (10 seconds by default) and resumes the agent's session when the app reconnects.

## Connect your agent {#agents}

Your agent needs the **MCP URL** (`https://gw.example.com/mcp/flextrip`) and the **API key** (`mgw_key_…`). Always send the key in an `Authorization: Bearer` header, never in the URL.

### Claude Code (CLI)

```bash
claude mcp add --transport http flextrip https://gw.example.com/mcp/flextrip \
  --header "Authorization: Bearer mgw_key_…"
claude mcp list        # check that flextrip shows ✓ Connected
```

- Inside Claude Code, use `/mcp` to see the status and reconnect if needed.
- A good first prompt is "Call FlexTrip `app_info`". It returns the app version, whether it's read-only, file relay support and the list of skills.
- You can also pick a skill as a prompt, for example `/mcp__flextrip__plan-trip`.

### Claude Desktop

Claude Desktop's config file (`claude_desktop_config.json`, via Settings › Developer › Edit Config) uses the `mcp-remote` bridge to add the header for a remote server. It requires Node.js.

```json
{
  "mcpServers": {
    "flextrip": {
      "command": "npx",
      "args": [
        "-y", "mcp-remote",
        "https://gw.example.com/mcp/flextrip",
        "--header", "Authorization:${FLEXTRIP_AUTH}"
      ],
      "env": { "FLEXTRIP_AUTH": "Bearer mgw_key_…" }
    }
  }
}
```

Save the file, then quit Claude Desktop completely and reopen it. You're set when flextrip appears in the tools list. (Custom connectors under Settings › Connectors sign in with OAuth, so they can't take a gateway API key.)

### Other MCP clients

Clients that support **Streamable HTTP** with custom headers (such as Cursor or VS Code) can use the JSON snippet from the admin UI, adapted to the client's format.

```json
{
  "mcpServers": {
    "flextrip": {
      "type": "http",
      "url": "https://gw.example.com/mcp/flextrip",
      "headers": { "Authorization": "Bearer mgw_key_…" }
    }
  }
}
```

To check the connection by itself, run the "curl check" command from the admin UI and confirm you get an `initialize` response (the app must be connected).

## The 12 skills, with example prompts {#skills}

For jobs that take several tools in sequence, the app ships **skills** (step-by-step playbooks) that make agents more reliable. The agent receives the skill list when it connects and looks up the right one on its own, or you can say "follow the plan-trip skill". Skills stop and ask before steps that are hard to undo, such as applying an optimization or restoring a backup. In read-only mode they analyze and suggest changes in text only.

| Skill | What it does | Example prompt | Where to see the result |
| --- | --- | --- | --- |
| `plan-trip` | Create a trip → places → daily visits and transport → lodging → checklist | "Plan 4 days in Osaka in November, mostly food" | New trip in the Trips tab › schedule and map |
| `optimize-pass-cost` | Fill in costs → candidate passes → pass and per-day cost optimization, before and after | "Which pass is cheapest for my Switzerland trip?" | Trip detail › Cost |
| `optimize-day-route` | Fill in missing travel times → preview the route → confirm → apply | "Cut the travel time on day 2" | Schedule › visit order on that day's card |
| `import-export-files` | Import KML, KMZ and CSV; export places; download and restore backups | "Add the places in this KMZ file to my library" | Places tab, or a new draft trip |
| `register-bookings` | Pull hotels and flights out of booking emails or PDF text and register them | "Add the hotel from this booking email" | Trip detail › Info › Lodging and flights; schedule |
| `review-trip` | Check for missing travel times, opening-hour conflicts, packed days, missing costs, nights without lodging | "Is anything missing from my Tokyo trip?" | Reported in the chat (fixes only after you approve) |
| `research-discount-pass` | Research a discount pass from official sources, register it, check the savings | "Register the Kansai rail pass with current prices" | Discount passes, Cost |
| `plan-subtrip` | Create a detailed sub-plan for one leg of a trip, or reuse another trip's schedule | "Plan the Paris leg day by day" | The leg row in the parent trip's schedule › detailed plan |
| `build-checklist` | Packing and to-do list for the destination, season and activities | "Make a packing list for a January ski trip to Hokkaido" | Trip detail › Checklist |
| `tidy-place-library` | Merge duplicates, fix types, fill missing details, archive unused places | "Clean up duplicates in my place library" | Places tab |
| `trip-report` | A Markdown summary of schedule, transport and costs for companions | "Make an itinerary I can send to my friends" | In the chat (the app is unchanged) |
| `outline-to-daily` | Sketch the whole route first, then split it into city-by-city daily plans | "Lay out 3 weeks in Europe city by city, then split it into days" | Outline trip, plus a new daily trip |

{% include shot.html src="mcp-result-trip" alt="An Osaka trip created by the agent, shown in the trip list and the schedule tab" caption="Trips your agent creates appear in the app right away" %}

## Uploading and downloading files {#files}

Files such as KML, KMZ, CSV, backups and photos are never put into the chat (the agent's context). The agent and the app exchange them directly through **one-time URLs** created by the gateway. Agents that can run shell commands (such as Claude Code) handle this with `curl` on their own.

**Downloads (exports and backups)**: When the agent exports something, it gets a download URL, the size, a sha256 checksum and an expiry time.

```bash
curl -fSL -o flextrip-places.kml '<download URL>'
shasum -a 256 flextrip-places.kml     # compare with the sha256 in the result
```

**Uploads (import, restore, photo attachments)**: The agent creates an upload slot, uploads the file to the URL it gets, then goes through preview → confirm → apply.

```bash
curl -fS -T ./my-map.kmz '<upload URL>'
```

- Size limits: imports 20 MB, backups 200 MB, photos 15 MB. Files larger than the gateway's `FILES_MAX_BYTES` (50 MiB by default) need that value raised.
- Each URL works once and expires after 15 minutes (the gateway default, `FILES_DEFAULT_TTL_SEC` 900 seconds). If it expires, start over.
- If the gateway's file relay is turned off, only files up to 2 MiB can be passed through the chat.
- Download URLs are built from `PUBLIC_URL`. If it's wrong, the URLs won't open (see Troubleshooting).

## Troubleshooting {#trouble}

| Symptom | Cause and fix |
| --- | --- |
| Agent gets `-32010` (app offline) | The app isn't connected. Open the app on your iPhone, keep it on screen and check that the status says 연결됨 (Connected). The connection drops when the screen turns off, so turn on "Keep the screen on while connected" |
| `-32011` (timeout) | The app didn't answer within 60 seconds (default). For large optimizations or imports, raise the request timeout in the server settings in the admin UI |
| `-32012`, `-32013`, `-32014` | The app left the screen before answering, or the session was closed. Bring the app to the front, reconnect MCP in your agent (`/mcp` in Claude Code) and try again |
| HTTP 401 at the agent | The API key is wrong, revoked or expired, the key isn't allowed on this server, or the slug in the URL is wrong. Check the key's servers under Agent API keys in the admin UI |
| HTTP 403 | The browser origin isn't allowed (`MCP_ALLOWED_ORIGINS`). This only affects clients that call from a browser |
| HTTP 503 "This MCP server is disabled" | The server is disabled. Turn on 활성화 (Enabled) in its settings in the admin UI |
| HTTP 429 | Too many requests per minute, or repeated authentication failures caused a short block. Wait and retry; raise the key's per-minute limit if needed |
| Tool result `ERR_READ_ONLY` | Read-only mode is on. Turn it off in the app to allow changes |
| App: "앱 토큰은 mgw_app_로 시작합니다" (App tokens start with mgw_app_) | The token was copied incorrectly. Issue a new app token on the server detail page and paste it as is |
| App: "Agent용 API 키(mgw_key_…)입니다" (This is an agent API key) | You pasted the agent key into the app. The app takes `mgw_app_…`; the agent takes `mgw_key_…` |
| App: "보안 연결 주소(wss://)가 필요합니다" (A secure wss:// address is required) | App Store and TestFlight builds accept only `wss://`. Add HTTPS and use `wss://…/tunnel` |
| App: "토큰 오류 — 새 앱 토큰이 필요해요" (Token error: a new app token is needed) | The gateway rejected the token (it was revoked). Paste a new app token and tap **다시 연결** (Reconnect) |
| App: "토큰을 확인하세요 · n초 뒤 다시 시도" (Check your token · retrying in n s) | The connection keeps dropping right away. Check the token, the address and the network (is the Tailscale VPN on?) |
| App: "게이트웨이 비활성" (Gateway disabled) | The server is turned off in the admin UI. Turn it on and the app reconnects automatically |
| App: "게이트웨이 프로토콜이 맞지 않아요" (Gateway protocol mismatch) | The app or the gateway is out of date. Update both |
| File URL won't open or is refused | `PUBLIC_URL` doesn't match the real https address (for example it's `http://localhost`), or your proxy doesn't forward `/files/*`. Fix `PUBLIC_URL` and recreate the container. If "Require the API key for file relay URLs" is on, add `-H "Authorization: Bearer mgw_key_…"` to `curl` |
| File: "turn on the file relay" | The gateway's file relay is off (`FILES_ENABLED=false`) or the version doesn't support it |
| Can't sign in to the admin UI | 0.3.0+ also signs in over `http://` on your LAN. If you opened 0.2.x over `http://` on an address other than localhost, it needs `COOKIE_SECURE=false`. If you forgot the password, see "Forgot the admin password?" above |
| Admin UI says "PUBLIC_URL 이 설정되지 않았습니다" (PUBLIC_URL is not set) | Add `PUBLIC_URL=https://…` to the environment and recreate the container |

{% include shot.html src="mcp-status-token" alt="Status line showing a token error, with a hint below" caption="Status after the token was revoked" %}

Still stuck? Let us know as described on the [Support]({{ '/en/support/' | relative_url }}) page. Never include tokens, keys or your gateway address in public issues.

## Privacy and security {#privacy}

- **Where your data goes**: While the connection is on and the app is on screen, only the results your agent asks for go to **the gateway address you entered** and **the agent you connected**. The developer of the app does not receive any of it. If your agent is a cloud AI service, that service's privacy policy also applies.
- **Tokens**: The app token is stored only in the iPhone keychain and is never included in backups, iCloud sync or exports. The gateway stores only hashes of tokens and keys.
- **Safe defaults**: The connection is off by default, and read-only is the default when you turn it on. Even changes made with write access can be undone.
- **Logs**: The app's recent requests keep only the tool name, result and timing. We recommend turning off request and response body logging in the gateway.
- **Turn it off when you're not using it**: Turning the connection off in Settings disconnects immediately. If you think a key or token has leaked, revoke it in the admin UI and issue a new one.
- **Never expose the admin UI (8081) to the internet.** Open it only through an SSH tunnel or inside your tailnet. Pin the gateway image version and update when security fixes are released.

For details, see the [Privacy Policy]({{ '/en/privacy/' | relative_url }}).
