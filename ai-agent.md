---
lang: ko
title: AI 에이전트 연결(MCP)
permalink: /ai-agent/
alt: /en/ai-agent/
description: Claude Code 같은 AI 에이전트가 내 게이트웨이를 거쳐 여행 계획 수립 앱의 여행·장소·비용·체크리스트를 읽고 고치게 하는 방법입니다. 게이트웨이 설치, 앱·에이전트 연결, 스킬, 파일 주고받기, 문제 해결을 안내합니다.
---
{%- comment -%}
필요한 화면(아직 파일이 없습니다 — 게시 전에 찍어 assets/img/blog/<이름>.png 로 넣으세요. 모든 토큰·키·주소는 예시 값으로 가립니다.)
  앱(세로, 390×848 비율로 표시) — 앱 저장소 apps/mobile/e2e/blog/07_mcp.yaml 이 아래 이름 그대로 찍습니다(Apple Tester 요청).
  모의 게이트웨이라 "Mock Gateway"·"모의 게이트웨이(E2E)" 줄이 보이므로 그 줄은 잘라 냅니다.
  - mcp-settings-off        AI 에이전트 연결 화면, 꺼짐(주소·토큰 빈칸)
  - mcp-token-saved         주소·토큰 저장 뒤(토큰 mgw_app_…•••• 로 가려짐)
  - mcp-settings-connected  켜짐 · "연결됨 · FlexTrip · Agent 1개", 연결된 Agent 이름
  - mcp-readonly-confirm    읽기 전용을 끌 때 확인 대화상자
  - mcp-recent-requests     최근 요청 목록(도구·성공/오류·걸린 시간)
  - mcp-status-token        "토큰 오류 — 새 앱 토큰이 필요해요" 상태(관리자가 토큰 폐기)
  - mcp-help                앱 안 사용 안내(한국어)
  - mcp-help-en             앱 안 사용 안내(영어, 기기 언어가 한국어가 아닐 때)
  - mcp-result-trip         에이전트가 만든 여행(오사카 MCP)이 여행 목록에 보이는 화면
  게이트웨이 관리 UI(데스크톱, 가로 1000px로 줄임, wide=true — 사람이 브라우저로 찍음)
  - mcp-gw-server-add       MCP 서버 › + 서버 추가 대화상자(이름·경로(slug))
  - mcp-gw-app-token        서버 상세 › 앱 토큰 › + 토큰 발급 → 한 번만 보이는 토큰(가림)
  - mcp-gw-api-key          Agent API 키 › + 키 발급 → Claude Code·JSON 예시(키 가림)
  - mcp-gw-server-detail    서버 상세: 접속 정보(Agent용 MCP URL·앱 터널 URL)·앱 연결·Agent 세션
  - mcp-gw-logs             요청 로그(도구·상태·소요 시간)
{%- endcomment -%}
# AI 에이전트 연결(MCP)

<p class="lead">Claude Code 같은 AI 에이전트에게 "오사카 3박 4일 일정 짜 줘", "이 예약 메일로 숙소 넣어 줘"라고 말하면, 에이전트가 여행 계획 수립 앱 안의 여행을 직접 읽고 고칩니다. 내 데이터는 내가 띄운 게이트웨이와 내가 고른 에이전트에게만 갑니다.</p>

<div class="toc" role="navigation" aria-label="이 페이지의 목차">
<ol>
  <li><a href="#what">MCP란, 무엇을 할 수 있나</a></li>
  <li><a href="#requirements">준비물</a></li>
  <li><a href="#install">게이트웨이 설치(Docker)</a></li>
  <li><a href="#admin">관리 UI — 서버·앱 토큰·API 키·로그</a></li>
  <li><a href="#app">앱 연결</a></li>
  <li><a href="#agents">에이전트 연결</a></li>
  <li><a href="#skills">스킬 12개와 예시 요청</a></li>
  <li><a href="#files">파일 올리기·받기</a></li>
  <li><a href="#trouble">문제 해결</a></li>
  <li><a href="#privacy">개인정보와 보안</a></li>
</ol>
</div>

## MCP란, 무엇을 할 수 있나 {#what}

**MCP(Model Context Protocol)** 는 AI 에이전트가 앱·서비스의 기능을 "도구"로 불러 쓰게 하는 공개 규격입니다. 여행 계획 수립 앱은 1.2.0부터 앱 안에 MCP 서버를 두고, 화면에서 할 수 있는 거의 모든 일을 도구 약 40개로 제공합니다.

```
AI 에이전트 ──HTTPS /mcp/flextrip──▶ mcp-gateway ◀──WSS /tunnel── 여행 계획 수립 앱(iPhone)
(Claude Code 등)   API 키 mgw_key_…     (내 서버)       앱 토큰 mgw_app_…
```

- iPhone 앱은 밖에서 들어오는 연결을 받을 수 없습니다. 그래서 **앱이 게이트웨이로 나가는 연결(터널)** 을 열고, 에이전트는 게이트웨이를 보통의 MCP 서버로 보고 붙습니다.
- 게이트웨이 [mcp-gateway](https://github.com/yjinchoi/mcp-gateway)는 공개된 오픈 소스(MIT)이고, **내 컴퓨터·NAS·서버에 내가 직접** 띄웁니다. 앱 제작자가 운영하는 서버는 없습니다.
- 여행 데이터는 계속 기기에 있습니다. 에이전트가 도구로 요청한 결과만 게이트웨이를 거쳐 에이전트에게 갑니다.

에이전트에게 맡길 수 있는 일:

- 여행 만들기, 장소 검색·저장, 일자별 방문·이동수단(시간·비용) 채우기
- 동선 최적화·할인 패스와 비용 최적화(앱의 계산기를 그대로 씀)
- 예약 메일·PDF 글에서 숙소·항공편 등록, 체크리스트 만들기
- 일정 점검, 동행자에게 보낼 요약 만들기, 장소 라이브러리 정리
- KML·KMZ·CSV 가져오기·내보내기, 백업 받기·복원(파일은 대화에 싣지 않고 직접 주고받음)
- 이미 연결한 클라우드에 "지금 백업", iCloud 지금 동기화, 길찾기·지도 앱 **링크** 받기

할 수 없는 일: 개발 응원(인앱 구입), 마이크 녹음, 클라우드 계정 연결(Google·Dropbox 로그인), 폰에서 지도 앱 열기, 앱이 꺼져 있거나 뒤에 있을 때의 접속.

{% include shot.html src="mcp-help" alt="앱 안 AI 에이전트 연결 도움말 화면, 묶음 네 개가 접혀 있음" caption="앱 안 도움말(AI 에이전트 연결 화면의 「도움말 · 설정 방법」)" %}

<p class="tip">앱 안 도움말은 기기 언어가 한국어가 아니면 영어로 보입니다. 이 페이지는 그 안내를 더 자세히 풀고 화면을 더한 것입니다.</p>

## 준비물 {#requirements}

| 필요한 것 | 설명 |
| --- | --- |
| 여행 계획 수립 1.2.0 이상(iPhone) | 설정 › **AI 에이전트 연결(MCP)** 이 있는 버전 |
| mcp-gateway 0.3.0 이상 | Docker 이미지 `ghcr.io/yjinchoi/mcp-gateway`(amd64·arm64). 이미지 기본값 덕분에 `PUBLIC_URL`만 넣으면 됩니다. 버전을 고정해 쓰기를 권장 |
| Docker가 도는 기기 | Mac·Windows(Docker Desktop), Synology·QNAP NAS, Linux 서버 중 하나. 항상 켜져 있으면 편합니다 |
| **HTTPS 주소** | 출시 빌드(App Store·TestFlight)는 `wss://`(보안 연결) 주소만 받습니다. 도메인 + Caddy, 또는 Tailscale Serve 등 |
| MCP를 지원하는 에이전트 | Claude Code, Claude Desktop, 그 밖의 Streamable HTTP + Bearer 헤더를 지원하는 클라이언트 |

연결은 **앱이 화면에 떠 있을 때만** 유지됩니다(iOS 백그라운드 제약). 에이전트에게 일을 시키는 동안 앱을 켜 두세요.

## 게이트웨이 설치(Docker) {#install}

어느 방법이든 핵심은 세 가지입니다.

1. 공개 포트 **8080**(에이전트 `/mcp/…`·앱 `/tunnel`·파일 `/files/…`)과 관리 UI 포트 **8081**을 나눕니다. **8081은 인터넷에 열지 마세요.**
2. `PUBLIC_URL`에 **밖에서 보이는 https 주소**(예: `https://gw.example.com`, 끝에 `/` 없음)를 넣습니다. 앱 터널·MCP·파일 중계 주소가 이 값으로 만들어집니다.
3. 데이터 폴더 `/data`를 볼륨이나 호스트 폴더로 **꼭 연결**합니다. 컨테이너를 다시 만들어도 같은 폴더를 연결해야 서버·토큰이 남습니다.

### 가장 간단한 실행(docker run)

이미 리버스 프록시(HTTPS)가 있다면 한 줄로 띄우고 프록시에서 `8080`으로 넘깁니다(WebSocket 허용 필수).

```bash
docker run -d --name mcp-gateway --restart unless-stopped \
  -p 127.0.0.1:8080:8080 -p 127.0.0.1:8081:8081 \
  -e PUBLIC_URL=https://gw.example.com \
  -v mcp-gateway-data:/data \
  ghcr.io/yjinchoi/mcp-gateway:0.3.0
docker logs mcp-gateway | grep -A3 "Initial admin"   # 처음 한 번만 보이는 관리자 비밀번호
```

- 0.3.0 이상 이미지에는 기본값이 들어 있어 **`PUBLIC_URL`만 넣으면 됩니다** — `ADMIN_PORT=8081`(관리 UI 별도 포트), `TRUST_PROXY=true`(리버스 프록시 한 단계 신뢰), `COOKIE_SECURE=auto`(HTTPS면 Secure 쿠키, `http://` 내부망에서도 로그인), `PUID`·`PGID` 비움(`/data` 폴더 주인으로 실행).
- 공개 포트 8080은 `127.0.0.1`에만 열어 같은 기기의 프록시(Caddy·Tailscale Serve·DSM)만 닿게 합니다. `TRUST_PROXY=true`(기본)인데 8080에 직접 닿을 수 있으면 IP를 속여 로그인 실패 잠금을 피할 수 있습니다. 프록시 없이 인터넷에 바로 열 때는 `-p 8080:8080`에 `-e TRUST_PROXY=false`.
- Docker Hub를 쓰려면 이미지 이름을 `yjinchoi/mcp-gateway:0.3.0`으로 바꿉니다.
- 관리 UI: 같은 기기에서 http://localhost:8081. `ADMIN_PASSWORD`를 비워 로그의 1회용 비밀번호로 들어가면 첫 로그인 때 비밀번호를 12자 이상으로 바꿉니다.

### 도메인이 있을 때 — docker compose + Caddy(HTTPS 자동)

도메인의 DNS를 서버로 향하게 하고 80·443 포트를 열 수 있다면, 저장소의 `docker-compose.yml`이 게이트웨이와 Caddy(Let's Encrypt 인증서 자동 발급)를 함께 띄웁니다.

```bash
mkdir mcp-gateway && cd mcp-gateway
for f in docker-compose.yml .env.example deploy/Caddyfile; do
  curl -fsSL --create-dirs -o "$f" "https://raw.githubusercontent.com/yjinchoi/mcp-gateway/main/$f"
done
cp .env.example .env
# .env 에서 고칠 것:
#   MCP_GATEWAY_VERSION=0.3.0
#   GATEWAY_DOMAIN=gw.example.com
#   PUBLIC_URL=https://gw.example.com
#   ADMIN_PASSWORD=            (비우면 로그에 1회용 비밀번호)
docker compose up -d
docker compose logs gateway | grep -A3 "Initial admin"
```

- 인터넷에는 `/mcp/*`·`/tunnel`·`/files/*`·`/healthz`만 열립니다(나머지는 Caddy가 404).
- 관리 UI는 서버의 `127.0.0.1:8081`에만 열립니다. 원격에서는 `ssh -L 8081:127.0.0.1:8081 <서버>` 후 http://localhost:8081 로 엽니다.

### Mac·Windows — Docker Desktop

1. [Docker Desktop](https://www.docker.com/products/docker-desktop/)을 설치하고 켭니다.
2. 터미널(Windows는 PowerShell)에서 위 `docker run`을 실행합니다. PowerShell에서는 줄 끝 `\` 대신 `` ` ``를 쓰거나 한 줄로 붙입니다.
3. iPhone이 붙으려면 HTTPS 주소가 필요합니다. 집 밖에서도 쓰려면 아래 **Tailscale Serve**가 가장 쉽습니다.
4. 컴퓨터가 잠자기에 들면 게이트웨이도 멈춥니다. 쓰는 동안은 잠자기를 막아 두세요.

### Synology NAS(Container Manager)·QNAP NAS(Container Station)

1. **폴더 만들기**: File Station에서 `docker/mcp-gateway` 폴더를 만듭니다.
2. **이미지 받기**: Container Manager › 레지스트리에서 `yjinchoi/mcp-gateway`를 받거나, 이미지 › 추가 › URL에 `ghcr.io/yjinchoi/mcp-gateway`를 넣고 태그 `0.3.0`을 고릅니다. QNAP Container Station도 같은 이미지 이름으로 받습니다.
3. **컨테이너 만들기**
   - 포트: 로컬 `8080` → 컨테이너 `8080`, 로컬 `8081` → 컨테이너 `8081`. **8081은 공유기 포트 포워딩에 넣지 마세요.**
   - 볼륨: `docker/mcp-gateway` → `/data`
   - 환경 변수: 이미지 기본값이 미리 채워져 있습니다. **`PUBLIC_URL`만 입력**합니다(예: `https://gw.내도메인` 또는 `https://nas.<tailnet>.ts.net`, 끝에 `/` 없이). 처음 비밀번호를 정하려면 `ADMIN_PASSWORD`를 더합니다
   - 자동 재시작을 켭니다.
4. **관리 UI**: 같은 네트워크에서 `http://NAS주소:8081`(`COOKIE_SECURE=auto`라 http 주소에서도 로그인됩니다). 더 안전하게는 Tailscale Serve로 관리 UI도 HTTPS로 엽니다(아래)
5. **HTTPS로 공개**: Tailscale Serve(아래), 또는 DSM 제어판 › 로그인 포털 › 고급 › **역방향 프록시**에서 HTTPS → `localhost:8080`을 만들고 사용자 지정 헤더에 **WebSocket**을 추가합니다. QNAP은 QTS의 역방향 프록시에서 같은 식으로 설정합니다.

게이트웨이는 root로 돌지 않습니다. `PUID`·`PGID`를 비워 두면(기본) `/data` 폴더 주인으로 실행해 NAS 공유 폴더 권한을 그대로 씁니다. 폴더 주인이 root이면 `1000:1000`으로 실행하고 폴더 주인을 그쪽으로 맞춥니다.

### Linux 서버

Docker Engine과 compose 플러그인을 설치한 뒤 위 **docker compose + Caddy** 방법을 그대로 씁니다. 방화벽에서는 80·443만 열고 8080·8081은 막아 둡니다(Caddy가 같은 Docker 네트워크에서 게이트웨이로 넘깁니다).

### 도메인 없이 — Tailscale Serve

[Tailscale](https://tailscale.com/)을 게이트웨이 기기와 iPhone·에이전트 컴퓨터에 깔고 같은 계정(tailnet)으로 로그인하면, 도메인·포트 포워딩 없이 HTTPS 주소가 생깁니다.

```bash
tailscale serve --bg http://127.0.0.1:8080
# 관리 UI도 tailnet 안에서 HTTPS로 쓰려면(선택)
tailscale serve --bg --https=8443 http://127.0.0.1:8081
```

- 주소는 `https://<기기 이름>.<tailnet 이름>.ts.net`입니다. 이 값을 `PUBLIC_URL`로 넣고 컨테이너를 다시 만듭니다.
- Serve는 **내 tailnet 안의 기기만** 접속할 수 있습니다. iPhone에서 Tailscale VPN이 켜져 있어야 앱이 붙습니다.
- 클라우드에서 도는 에이전트처럼 tailnet 밖에서 붙어야 하면 Tailscale **Funnel**로 공개할 수 있지만, 그러면 인터넷에 열립니다. 이때도 관리 UI(8081)는 열지 마세요.

### 환경 변수

| 변수 | 기본값 | 설명 |
| --- | --- | --- |
| `PUBLIC_URL` | (비움) | **밖에서 보이는 https 주소 — 보통 이것만 넣습니다.** 앱 터널·MCP·파일 중계 주소의 기준. 비우면 요청 주소로 추측하고 관리 UI에 경고가 뜹니다 |
| `PORT` | 8080 | 공개 포트(MCP·터널·파일) |
| `ADMIN_PORT` | 8081 | 관리 UI·API 전용 포트. 인터넷에 열지 않습니다 |
| `TRUST_PROXY` | true | 리버스 프록시·Tailscale 한 단계를 믿고 실제 IP를 기록. 프록시 없이 인터넷에 직접 열면 `false` |
| `COOKIE_SECURE` | auto | 관리 UI 쿠키. HTTPS로 열면 Secure 쿠키, `http://` 내부망이면 일반 쿠키. `true`는 HTTPS 전용 |
| `ADMIN_USERNAME` / `ADMIN_PASSWORD` | admin / 자동 | 빈 데이터베이스에서 처음 만드는 관리자 |
| `PUID` / `PGID` | (비움) | 실행할 uid·gid. 비우면 `/data` 폴더 주인(root이면 `1000:1000`) |
| `REQUEST_TIMEOUT_MS` | 60000 | 앱 응답 시간 한도(서버마다 관리 UI에서 바꿀 수 있음) |
| `WAIT_FOR_DEVICE_MS` | 10000 | 앱이 잠시 끊겼을 때 재접속을 기다리는 시간 |
| `SESSION_IDLE_TIMEOUT_MS` | 3600000 | 에이전트 세션 유휴 만료(1시간) |
| `DEFAULT_RATE_LIMIT_PER_MIN` | 600 | API 키별 분당 요청 한도(0 = 무제한) |
| `LOG_RETENTION_DAYS` / `LOG_MAX_ROWS` | 14 / 500000 | 요청 로그 보존 기간·최대 행 수 |
| `FILES_ENABLED` | true | 파일 중계(앱 ↔ 에이전트 직접 업로드·다운로드) |
| `FILES_MAX_BYTES` | 52428800 | 파일 하나 최대 크기(50 MiB). 큰 백업을 주고받으려면 늘립니다(앱 백업 상한 200 MB) |
| `FILES_SERVER_QUOTA_BYTES` / `FILES_GLOBAL_QUOTA_BYTES` | 200 MiB / 1 GiB | 서버별·전체 파일 총량 |
| `MCP_ALLOWED_ORIGINS` | (비움) | `/mcp`를 부를 수 있는 브라우저 Origin. 보통 비워 둡니다 |

<p class="tip">기본값은 0.3.0 이상 이미지 기준입니다. <strong>0.2.x</strong>는 기본값이 달라 <code>ADMIN_PORT=8081</code>(비우면 관리 UI가 공개 포트 8080에 함께 열림), 프록시 뒤면 <code>TRUST_PROXY=true</code>, 관리 UI를 <code>http://</code>로 열면 <code>COOKIE_SECURE=false</code>를 직접 넣어야 합니다. 0.3.0 이상으로 올리기를 권합니다(같은 <code>/data</code>로 다시 만들면 토큰·키가 그대로 남습니다).</p>

### 데이터 보존·업그레이드·백업

- **보존**: 서버·앱 토큰(해시)·API 키(해시)·로그는 `/data`의 SQLite(`gateway.db*`)에 있습니다. 볼륨을 지우지 않는 한 남습니다.
- **업그레이드**: 태그를 새 버전으로 바꾸고 같은 볼륨으로 다시 만듭니다.

  ```bash
  # compose: .env 의 MCP_GATEWAY_VERSION 을 바꾼 뒤
  docker compose pull && docker compose up -d
  # docker run: 지우고 같은 -v 로 다시 실행
  docker pull ghcr.io/yjinchoi/mcp-gateway:<새 버전>
  docker rm -f mcp-gateway && docker run … -v mcp-gateway-data:/data ghcr.io/yjinchoi/mcp-gateway:<새 버전>
  ```

  NAS는 새 태그 이미지를 받은 뒤 컨테이너를 같은 폴더 연결로 다시 만듭니다. 토큰과 키는 그대로 씁니다.
- **백업**: 게이트웨이를 잠깐 멈추고 데이터 폴더를 복사합니다.

  ```bash
  docker stop mcp-gateway
  docker run --rm -v mcp-gateway-data:/data -v "$PWD":/backup alpine \
    tar czf /backup/mcp-gateway-backup.tgz -C /data .
  docker start mcp-gateway
  ```

  NAS는 `docker/mcp-gateway` 폴더를 Hyper Backup 등으로 백업하면 됩니다. 백업 파일에는 토큰 해시와 요청 로그가 들어 있으니 안전한 곳에 둡니다.
- **관리자 비밀번호를 잊었을 때**: `docker exec -it mcp-gateway node dist/cli/resetPassword.js admin`(compose는 `docker compose exec gateway …`).

## 관리 UI — 서버·앱 토큰·API 키·로그 {#admin}

관리 UI(포트 8081)는 지금 한국어로만 나옵니다. 왼쪽 메뉴는 **대시보드 · MCP 서버 · Agent API 키 · 요청 로그 · 이벤트·감사 · 관리자**입니다.

### 서버 추가

MCP 서버 › **+ 서버 추가**에서 이름(예: `FlexTrip`)과 **경로(slug)**(예: `flextrip`)를 넣습니다. 에이전트 주소가 `https://gw.example.com/mcp/flextrip`이 됩니다.

{% include shot.html src="mcp-gw-server-add" wide=true alt="게이트웨이 관리 UI의 MCP 서버 추가 대화상자: 이름 FlexTrip, 경로 flextrip" caption="MCP 서버 › + 서버 추가" %}

### 앱 토큰 발급

방금 만든 서버를 열고 **앱 토큰 › + 토큰 발급**. 이름(예: "내 iPhone")을 넣으면 `mgw_app_…` 토큰이 **한 번만** 보입니다. 바로 복사해 앱에 붙여 넣습니다.

{% include shot.html src="mcp-gw-app-token" wide=true alt="앱 토큰이 발급되었습니다 대화상자, 토큰 값은 가려짐" caption="서버 상세 › 앱 토큰 › + 토큰 발급" %}

### API 키 발급

**Agent API 키 › + 키 발급**에서 이름(예: "Claude Code – 노트북")을 넣고 **접근할 서버**로 이 서버를 고릅니다. 필요하면 분당 요청 한도·만료일을 정합니다. 발급 화면에 `mgw_key_…` 키와 **Claude Code 명령 · MCP 클라이언트 설정(JSON) · curl 확인** 예시가 함께 나옵니다. 키도 한 번만 보입니다.

{% include shot.html src="mcp-gw-api-key" wide=true alt="API 키가 발급되었습니다 대화상자: Claude Code 명령과 JSON 설정 예시, 키 값은 가려짐" caption="Agent API 키 › + 키 발급" %}

### 서버 상세 보기

접속 정보(Agent용 MCP URL·앱 터널 URL), 앱 연결 상태, 열린 Agent 세션, 앱이 알려 준 도구 목록이 보입니다. **설정**에서 요청 시간 한도·앱 접속 대기·활성화를 바꿉니다.

- **요청·응답 본문 기록**은 끄기를 권장합니다. 끄면 메서드·상태·시간만 남고 여행 내용은 게이트웨이 로그에 남지 않습니다.
- **파일 중계 URL에도 Agent API 키 요구**를 켜면 `curl`에 `Authorization` 헤더를 붙여야 합니다.

{% include shot.html src="mcp-gw-server-detail" wide=true alt="서버 상세: 접속 정보, 앱 연결됨, Agent 세션 1개" caption="서버 상세" %}

### 로그

**요청 로그**에서 도구·상태·소요 시간을 보고, **이벤트·감사**에서 연결·인증 실패·토큰 폐기 기록을 봅니다. 토큰이나 키가 새면 그 자리에서 **폐기**하고 새로 발급합니다(폐기하면 연결이 바로 끊깁니다).

{% include shot.html src="mcp-gw-logs" wide=true alt="요청 로그 목록: 시각, 메서드·도구, 상태, 소요 시간" caption="요청 로그" %}

## 앱 연결 {#app}

여행 계획 수립 › **설정** › AI 에이전트 › **AI 에이전트 연결(MCP)**.

{% include shot.html src="mcp-settings-off" alt="AI 에이전트 연결 화면, 꺼짐 상태, 게이트웨이 주소와 앱 토큰 빈칸" caption="처음 연 화면(꺼짐)" %}

1. **게이트웨이 주소**에 `wss://gw.example.com/tunnel`(PUBLIC_URL의 `https://`를 `wss://`로, 끝에 `/tunnel`)을 넣고 **주소 저장**을 누릅니다. 관리 UI 서버 상세의 "앱 터널 URL"을 그대로 써도 됩니다.
2. **앱 토큰**에 `mgw_app_…`을 붙여 넣고 **토큰 저장**. 토큰은 기기 키체인에만 저장되고, 저장 뒤에는 앞부분과 끝 4자리만 보이게(`mgw_app_…••••XXXX`) 가려집니다. 관리 UI에서 발급한 토큰과 끝자리로 맞춰 볼 수 있습니다. 백업·동기화·내보내기에 들어가지 않습니다.
3. **AI 에이전트 연결 켜기**를 켭니다. 스위치 아래 안내처럼, 켜면 에이전트가 요청한 여행·장소·비용 등의 데이터가 내가 입력한 게이트웨이와 내가 연결한 AI 에이전트로 전송됩니다. 개발자는 이 데이터를 받지 않습니다. 상태가 "연결 중…" → "연결됨 · FlexTrip · Agent 0개"가 되면 끝입니다. 에이전트가 붙으면 "연결된 Agent:" 뒤에 이름이 보입니다.
4. 오래 걸리는 작업을 맡길 때는 **연결 중 화면 꺼짐 방지**를 켭니다. 화면이 꺼지면 앱이 뒤로 가서 연결이 끊깁니다(배터리를 더 씁니다).

<div class="shots">
{% include shot.html src="mcp-token-saved" alt="주소와 토큰을 저장한 화면, 토큰은 앞부분과 끝 4자리만 보이고 가려짐" caption="주소·토큰 저장" %}
{% include shot.html src="mcp-settings-connected" alt="연결됨 · FlexTrip · Agent 1개 상태와 연결된 Agent 이름" caption="연결됨" %}
</div>

### 읽기 전용(기본)과 읽기·쓰기

- 처음에는 **읽기 전용**이 켜져 있습니다. 에이전트는 조회 도구만 보고, 바꾸는 도구를 부르면 `ERR_READ_ONLY`를 받습니다. 일정 점검·요약처럼 읽기만 하는 일은 이대로 됩니다.
- 에이전트가 여행을 만들고 고치게 하려면 **읽기 전용**을 끄고 확인 대화상자에서 **읽기·쓰기 허용**을 누릅니다. 그 뒤 에이전트의 변경은 **묻지 않고 바로** 반영됩니다.
- 모든 변경은 앱의 실행 취소 기록에 남습니다. 앱에서 실행 취소하거나, 에이전트에게 "방금 바꾼 것 되돌려 줘"라고 하면 됩니다. 일이 끝나면 다시 읽기 전용을 켜 두세요.

{% include shot.html src="mcp-readonly-confirm" alt="에이전트가 여행을 바꿀 수 있게 할까요? 확인 대화상자, 읽기·쓰기 허용 버튼" caption="읽기 전용을 끌 때" %}

### 최근 요청

같은 화면 아래 **최근 요청**에 마지막 50건(시각·도구·성공/오류·걸린 시간)이 보입니다. 요청 인자와 결과 내용은 남기지 않고, 이 기기에만 있으며 백업·동기화하지 않습니다. **비우기**로 지웁니다.

{% include shot.html src="mcp-recent-requests" alt="최근 요청 목록: trips_list 성공 120ms, trip_edit 성공 340ms" caption="최근 요청" %}

### 앱을 화면에 켜 두기

iOS는 뒤로 간 앱의 네트워크 연결을 오래 유지하지 않습니다. 그래서 앱은 **화면에 떠 있을 때만** 게이트웨이에 연결하고, 다른 앱으로 가면 연결을 닫고, 돌아오면 자동으로 다시 엽니다. 앱이 꺼져 있는 동안 에이전트가 부르면 `-32010`(앱 오프라인) 오류가 납니다. 게이트웨이는 앱이 잠깐 끊긴 동안(기본 10초) 요청을 기다려 주고, 다시 붙으면 에이전트 세션을 이어 줍니다.

## 에이전트 연결 {#agents}

에이전트 쪽에는 **MCP 주소**(`https://gw.example.com/mcp/flextrip`)와 **API 키**(`mgw_key_…`)를 넣습니다. 키는 항상 `Authorization: Bearer` 헤더로만 보내고 주소에 넣지 않습니다.

### Claude Code(CLI)

```bash
claude mcp add --transport http flextrip https://gw.example.com/mcp/flextrip \
  --header "Authorization: Bearer mgw_key_…"
claude mcp list        # flextrip ✓ Connected 확인
```

- Claude Code 안에서 `/mcp`로 상태를 보고, 끊겼으면 다시 연결합니다.
- 처음에는 "FlexTrip `app_info` 불러 봐"라고 해 보세요. 앱 버전·읽기 전용 여부·파일 중계 지원·스킬 목록이 나옵니다.
- 스킬은 프롬프트로도 고를 수 있습니다: `/mcp__flextrip__plan-trip`.

### Claude Desktop

Claude Desktop의 설정 파일(`claude_desktop_config.json`, 설정 › 개발자 › 설정 편집)은 원격 서버에 헤더를 붙이기 위해 `mcp-remote` 다리를 씁니다(Node.js 필요).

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

저장한 뒤 Claude Desktop을 완전히 끄고 다시 켭니다. 도구 목록에 flextrip이 보이면 됩니다. (설정 › 커넥터의 "사용자 지정 커넥터"는 OAuth 로그인 방식이라 게이트웨이 API 키를 넣을 수 없습니다.)

### 그 밖의 MCP 클라이언트

**Streamable HTTP**와 사용자 지정 헤더를 지원하는 클라이언트(Cursor, VS Code 등)는 관리 UI가 보여 주는 JSON 예시를 그 클라이언트 형식에 맞춰 넣으면 됩니다.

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

연결만 확인하려면 관리 UI의 "curl로 확인" 명령을 실행해 `initialize` 응답이 오는지 봅니다(앱이 연결되어 있어야 합니다).

## 스킬 12개와 예시 요청 {#skills}

여러 도구를 차례로 써야 하는 일은 앱이 함께 주는 **스킬**(작업 절차서)을 따르게 하면 안정적입니다. 에이전트는 연결할 때 스킬 목록을 받아 알아서 찾아 읽고, 직접 "plan-trip 스킬대로 해 줘"라고 해도 됩니다. 스킬은 최적화 적용·백업 복원처럼 되돌리기 어려운 단계 앞에서 멈추고 물어봅니다. 읽기 전용이면 분석해서 글로 제안만 합니다.

| 스킬 | 하는 일 | 예시 요청 | 앱에서 결과 보기 |
| --- | --- | --- | --- |
| `plan-trip` | 여행 만들기 → 장소 → 일자별 방문·이동 → 숙소 → 체크리스트 | "11월 오사카 3박 4일, 먹거리 위주로 일정 짜 줘" | 여행 탭의 새 여행 › 일정·지도 |
| `optimize-pass-cost` | 비용 채우기 → 할인 패스 후보 → 패스·일자별 비용 최적화, 전후 비교 | "이번 스위스 여행에 어떤 패스가 제일 싸?" | 여행 상세 › 비용 |
| `optimize-day-route` | 빈 이동 시간 채우기 → 동선 미리보기 → 확인 → 적용 | "2일차 동선 이동 시간 줄여 줘" | 일정 › 그날 카드의 방문 순서 |
| `import-export-files` | KML·KMZ·CSV 가져오기, 장소 내보내기, 백업 받기·복원 | "이 KMZ 파일 장소를 라이브러리에 넣어 줘" | 장소 탭, 새 초안 여행 |
| `register-bookings` | 예약 메일·PDF 글에서 숙소·항공편 뽑아 등록 | "이 호텔 예약 메일 보고 숙소 넣어 줘" | 여행 상세 › 정보 › 숙소·항공편, 일정 |
| `review-trip` | 빈 이동 시간·영업시간 충돌·과밀·비용 누락·숙소 없는 밤 점검 | "도쿄 여행 빠진 거 있는지 봐 줘" | 대화에 보고(고치기는 허락 뒤) |
| `research-discount-pass` | 공식 출처로 할인 패스 조사·등록, 효과 확인 | "간사이 레일웨이 패스 최신 가격으로 등록해 줘" | 할인 패스 목록, 비용 |
| `plan-subtrip` | 상위 여행 구간에 세부 계획 만들기·다른 여행 일정 가져오기 | "파리 구간을 하루 단위로 자세히 짜 줘" | 상위 여행 일정의 구간 줄 › 세부 계획 |
| `build-checklist` | 목적지·계절·활동에 맞는 준비물·할 일 | "1월 홋카이도 스키 여행 준비물 만들어 줘" | 여행 상세 › 체크리스트 |
| `tidy-place-library` | 중복 장소 합치기·유형 정리·빈 정보 채우기·안 쓰는 장소 보관 | "장소 라이브러리 중복 정리해 줘" | 장소 탭 |
| `trip-report` | 동행자에게 보낼 일정·이동·비용 요약(마크다운) | "친구들한테 보낼 일정표 만들어 줘" | 대화에 결과(앱은 그대로) |
| `outline-to-daily` | 전체 동선을 먼저 짜고 도시별·일별 계획으로 | "유럽 3주 도시 순서부터 잡고 일별로 나눠 줘" | 전체 동선 여행 · 새 일별 여행 |

{% include shot.html src="mcp-result-trip" alt="에이전트가 만든 오사카 여행이 여행 목록과 일정 탭에 보이는 화면" caption="에이전트가 만든 여행은 바로 앱에 보입니다" %}

## 파일 올리기·받기 {#files}

KML·KMZ·CSV·백업·사진 같은 파일은 대화(에이전트의 문맥)에 싣지 않습니다. 게이트웨이가 만든 **한 번 쓰는 주소**로 에이전트와 앱이 직접 주고받습니다. 셸을 쓸 수 있는 에이전트(Claude Code 등)는 `curl`로 알아서 처리합니다.

**받기(내보내기·백업)** — 에이전트가 내보내기를 부르면 다운로드 주소·크기·sha256·만료 시각이 옵니다.

```bash
curl -fSL -o flextrip-places.kml '<받은 다운로드 주소>'
shasum -a 256 flextrip-places.kml     # 결과의 sha256과 같은지 비교
```

**올리기(가져오기·복원·사진 첨부)** — 에이전트가 업로드 자리를 만들어 받은 주소로 파일을 올린 뒤, 미리보기 → 확인 → 적용 순으로 진행합니다.

```bash
curl -fS -T ./my-map.kmz '<받은 업로드 주소>'
```

- 크기 상한: 가져오기 20 MB, 백업 200 MB, 사진 15 MB. 게이트웨이의 `FILES_MAX_BYTES`(기본 50 MiB)보다 큰 파일은 그 값을 늘려야 합니다.
- 주소는 한 번 쓰면 끝나고 게이트웨이 기본값(`FILES_DEFAULT_TTL_SEC` 900초)대로 15분 뒤 만료됩니다. 만료되면 처음부터 다시 합니다.
- 게이트웨이의 파일 중계가 꺼져 있으면 2 MiB 이하 파일만 대화로 넘길 수 있습니다.
- 다운로드 주소에는 `PUBLIC_URL`이 들어갑니다. 값이 틀리면 주소가 열리지 않습니다(아래 문제 해결).

## 문제 해결 {#trouble}

| 증상 | 원인과 할 일 |
| --- | --- |
| 에이전트가 `-32010`(앱 오프라인) | 앱이 연결되어 있지 않습니다. iPhone에서 앱을 열어 화면에 두고 상태가 "연결됨"인지 봅니다. 화면이 꺼지면 끊기므로 "연결 중 화면 꺼짐 방지"를 켭니다 |
| `-32011`(시간 초과) | 앱이 기본 60초 안에 답하지 못했습니다. 큰 최적화·가져오기라면 관리 UI 서버 설정의 "요청 시간 한도"를 늘립니다 |
| `-32012`·`-32013`·`-32014` | 응답 전에 앱이 뒤로 갔거나 세션이 닫혔습니다. 앱을 앞에 두고 에이전트에서 MCP를 다시 연결(Claude Code `/mcp`)한 뒤 다시 요청합니다 |
| 에이전트에서 HTTP 401 | API 키가 틀렸거나 폐기·만료됐거나, 키가 이 서버를 허용하지 않거나, 주소의 slug가 틀렸습니다. 관리 UI의 Agent API 키에서 "접근 서버"를 확인합니다 |
| HTTP 403 | 브라우저 Origin이 허용되지 않았습니다(`MCP_ALLOWED_ORIGINS`). 브라우저에서 부르는 클라이언트만 해당합니다 |
| HTTP 503 "This MCP server is disabled" | 서버가 비활성입니다. 관리 UI 서버 설정의 "활성화"를 켭니다 |
| HTTP 429 | 분당 요청 한도를 넘었거나 인증 실패가 반복돼 잠시 막혔습니다. 잠시 뒤 다시 하고, 필요하면 키의 분당 한도를 늘립니다 |
| 도구 결과 `ERR_READ_ONLY` | 읽기 전용 모드입니다. 바꾸게 하려면 앱에서 읽기 전용을 끕니다 |
| 앱 "앱 토큰은 mgw_app_로 시작합니다" | 토큰을 잘못 복사했습니다. 서버 상세의 앱 토큰을 새로 발급해 그대로 붙여 넣습니다 |
| 앱 "Agent용 API 키(mgw_key_…)입니다" | 에이전트용 키를 앱에 넣었습니다. 앱에는 `mgw_app_…`, 에이전트에는 `mgw_key_…`를 넣습니다 |
| 앱 "보안 연결 주소(wss://)가 필요합니다" | 출시 빌드는 `wss://`만 받습니다. HTTPS를 붙이고 `wss://…/tunnel`을 씁니다 |
| 앱 "토큰 오류 — 새 앱 토큰이 필요해요" | 게이트웨이가 토큰을 거부했습니다(폐기됨). 새 앱 토큰을 붙여 넣고 **다시 연결**을 누릅니다 |
| 앱 "토큰을 확인하세요 · n초 뒤 다시 시도" | 연결이 계속 바로 끊깁니다. 토큰·주소·네트워크(Tailscale VPN 켜짐 여부)를 확인합니다 |
| 앱 "게이트웨이 비활성" | 관리 UI에서 서버가 꺼져 있습니다. 켜면 자동으로 붙습니다 |
| 앱 "게이트웨이 프로토콜이 맞지 않아요" | 앱이나 게이트웨이가 오래됐습니다. 둘 다 최신으로 올립니다 |
| 파일 주소가 열리지 않음·연결 거부 | `PUBLIC_URL`이 실제 https 주소와 다르거나(`http://localhost` 등) 프록시가 `/files/*`를 넘기지 않습니다. `PUBLIC_URL`을 고치고 컨테이너를 다시 만듭니다. "파일 중계 URL에도 Agent API 키 요구"가 켜져 있으면 `curl`에 `-H "Authorization: Bearer mgw_key_…"`를 붙입니다 |
| 파일 "파일 중계를 켜세요" | 게이트웨이의 파일 중계가 꺼져 있거나(`FILES_ENABLED=false`) 지원하지 않는 버전입니다 |
| 관리 UI 로그인이 되지 않음 | 0.3.0 이상은 `http://` 내부망에서도 로그인됩니다. 0.2.x를 `http://`(localhost가 아닌 주소)로 열었다면 `COOKIE_SECURE=false`가 필요합니다. 비밀번호를 잊었다면 위 "관리자 비밀번호를 잊었을 때" |
| 관리 UI에 "PUBLIC_URL 이 설정되지 않았습니다" | 환경 변수에 `PUBLIC_URL=https://…`을 넣고 컨테이너를 다시 만듭니다 |

{% include shot.html src="mcp-status-token" alt="상태 줄: 토큰 오류 — 새 앱 토큰이 필요해요, 아래 안내 문구" caption="토큰이 폐기됐을 때의 상태" %}

풀리지 않으면 [지원]({{ '/support/' | relative_url }}) 페이지의 방법으로 알려 주세요. 공개 이슈에는 토큰·키·게이트웨이 주소를 적지 마세요.

## 개인정보와 보안 {#privacy}

- **데이터가 가는 곳**: 연결을 켜고 앱이 화면에 떠 있는 동안, 에이전트가 요청한 결과만 **내가 입력한 게이트웨이**와 **내가 연결한 에이전트**로 갑니다. 앱 제작자는 이 내용을 받지 않습니다. 에이전트가 클라우드 AI 서비스라면 그 서비스의 개인정보 정책도 적용됩니다.
- **토큰**: 앱 토큰은 iPhone 키체인에만 저장되고 백업·iCloud 동기화·내보내기에 들어가지 않습니다. 게이트웨이는 토큰과 키의 해시만 저장합니다.
- **기본값은 안전하게**: 연결은 기본으로 꺼져 있고, 켜도 읽기 전용이 기본입니다. 쓰기를 허용한 변경도 실행 취소할 수 있습니다.
- **로그**: 앱의 최근 요청에는 도구 이름·결과·시간만 남습니다. 게이트웨이의 "요청·응답 본문 기록"은 끄기를 권장합니다.
- **쓰지 않을 때는 끄세요**: 설정에서 연결을 끄면 바로 끊깁니다. 키·토큰이 샜다고 생각되면 관리 UI에서 폐기하고 새로 발급합니다.
- **관리 UI(8081)는 인터넷에 열지 마세요.** SSH 터널이나 tailnet 안에서만 엽니다. 게이트웨이 이미지는 버전을 고정하고 보안 업데이트가 나오면 올립니다.

자세한 처리 내용은 [개인정보처리방침]({{ '/privacy/' | relative_url }})을 보세요.
