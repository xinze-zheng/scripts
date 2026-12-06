# Codex via Gemini API / Vertex AI (`copilot-api` + `vertex-bridge`)

Routes OpenAI Codex (CLI or Desktop) to Vertex AI Gemini models over localhost:

```text
Codex (Responses API) -> copilot-api (127.0.0.1:4141) -> vertex-bridge (127.0.0.1:8731) -> Vertex AI (global, ADC)
```

## Prerequisites

- Node.js 22+ (or 24+), `bun` (for building the patched `copilot-api` fork), Python 3
- `gcloud` with working Application Default Credentials (`gcloud auth application-default print-access-token` succeeds, via `gcloud auth application-default login` or GCE VM metadata)
- Codex CLI installed

## 1. Local Vertex Bridge (`127.0.0.1:8731`)

Adapts Gemini API requests (`/v1beta/models/...`) to Vertex AI and injects a short-lived ADC bearer token.

Key fixes included below:
- `TOKEN_TTL = 240` (4 min) instead of 30 min, because GCE ADC tokens can have short remaining lifetimes and trigger `401 UNAUTHENTICATED`.
- Automatic single retry with forced token refresh on `401`.
- Gemini-API-shaped `GET /v1beta/models` catalog with `supportedGenerationMethods` so `copilot-api` discovers the models.
- Lightweight `400` turn-shape logging (roles and part keys only, never message text).

Save as `~/vertex-bridge.py`:

```python
#!/usr/bin/env python3
"""Local bridge: Gemini-API requests -> Vertex AI (global) with ADC. Listens on 127.0.0.1:8731."""
import http.server, json, os, socketserver, subprocess, threading, time, urllib.request, urllib.error

PROJECT = os.environ.get("GCP_PROJECT", "<YOUR_GCP_PROJECT>")
LOCATION = os.environ.get("GCP_LOCATION", "global")
HOST = "https://aiplatform.googleapis.com"
TOKEN_TTL = 240
_tok = {"v": None, "t": 0}
_lock = threading.Lock()

def token(force=False):
    with _lock:
        if force or time.time() - _tok["t"] > TOKEN_TTL or not _tok["v"]:
            _tok["v"] = subprocess.check_output(
                ["gcloud", "auth", "application-default", "print-access-token"], text=True
            ).strip()
            _tok["t"] = time.time()
        return _tok["v"]

def _diag(data, msg):
    try:
        body = json.loads(data or b"{}")
        shape = [
            (c.get("role"), [sorted(k for k in p.keys() if k != "thoughtSignature") for p in c.get("parts", [])])
            for c in body.get("contents", [])
        ]
        print(f"[bridge] 400 from Vertex: {msg[:160]!r} contents_shape(last 6)={shape[-6:]} n={len(shape)}", flush=True)
    except Exception as ex:
        print(f"[bridge] 400 from Vertex (diag failed: {ex})", flush=True)

class H(http.server.BaseHTTPRequestHandler):
    protocol_version = "HTTP/1.1"
    def _vertex_url(self):
        if "/models/" not in self.path:
            return None
        tail = self.path.split("/models/", 1)[1]
        return f"{HOST}/v1/projects/{PROJECT}/locations/{LOCATION}/publishers/google/models/{tail}"
    def do_GET(self):
        def m(i, d):
            return {
                "name": "models/" + i,
                "displayName": d,
                "description": f"{d} via Vertex {PROJECT}",
                "inputTokenLimit": 1048576,
                "outputTokenLimit": 65536,
                "supportedGenerationMethods": ["generateContent", "streamGenerateContent"],
            }
        body = json.dumps({"models": [
            m("gemini-4-neon", "Gemini 4 Neon"),
            m("gemini-4-argon", "Gemini 4 Argon"),
            m("gemini-4-carbon", "Gemini 4 Carbon"),
        ]}).encode()
        self.send_response(200)
        self.send_header("Content-Type", "application/json")
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)
    def do_POST(self):
        url = self._vertex_url()
        if not url:
            self.send_error(404)
            return
        ln = int(self.headers.get("Content-Length", "0") or 0)
        data = self.rfile.read(ln) if ln else b""
        up = None
        for attempt in (0, 1):
            req = urllib.request.Request(
                url, data=data, method="POST",
                headers={"Authorization": f"Bearer {token(force=attempt > 0)}", "Content-Type": "application/json"},
            )
            try:
                up = urllib.request.urlopen(req, timeout=900)
                break
            except urllib.error.HTTPError as e:
                if e.code == 401 and attempt == 0:
                    continue
                msg = e.read()
                self.send_response(e.code)
                if e.code == 400:
                    _diag(data, msg)
                self.send_header("Content-Type", "application/json")
                self.send_header("Content-Length", str(len(msg)))
                self.end_headers()
                self.wfile.write(msg)
                return
        self.send_response(200)
        self.send_header("Content-Type", up.headers.get("Content-Type", "text/event-stream"))
        self.send_header("Transfer-Encoding", "chunked")
        self.end_headers()
        try:
            while True:
                chunk = up.read(2048)
                if not chunk:
                    break
                self.wfile.write(("%X\r\n" % len(chunk)).encode() + chunk + b"\r\n")
                self.wfile.flush()
            self.wfile.write(b"0\r\n\r\n")
            self.wfile.flush()
        except Exception:
            pass
    def log_message(self, *a):
        pass

class S(socketserver.ThreadingMixIn, http.server.HTTPServer):
    daemon_threads = True

S(("127.0.0.1", 8731), H).serve_forever()
```

Create `/etc/systemd/system/vertex-bridge.service` (replace `<USER>` and `<YOUR_GCP_PROJECT>`):

```ini
[Unit]
Description=Gemini-API -> Vertex bridge (localhost only 127.0.0.1:8731)
After=network-online.target
Wants=network-online.target

[Service]
User=<USER>
Environment=GCP_PROJECT=<YOUR_GCP_PROJECT>
Environment=PATH=/usr/local/bin:/usr/bin:/bin:/snap/bin
ExecStart=/usr/bin/python3 /home/<USER>/vertex-bridge.py
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

## 2. `copilot-api` Gateway (`127.0.0.1:4141`)

Build and install from the fork with the Google tool-result turn-split fix (`deploy/sercan-v2.10.6-google-turn-fix`, commit `384319c3` on top of `v2.10.6`; also on `fix/google-tool-result-turn-split`):

> **Why the fork is needed:** Without commit `384319c3` ("start a new user turn after tool results"), Vertex returns `400 "Requests ending with a model turn are not supported."` whenever Codex appends a user/steering/`<turn_aborted>` message after a tool output. Avoid running plain `npm i -g @jeffreycao/copilot-api`, which overwrites the fix.

```bash
git clone -b deploy/sercan-v2.10.6-google-turn-fix https://github.com/xinze-zheng/copilot-api.git
cd copilot-api
bun install
npm pack
sudo npm i -g ./jeffreycao-copilot-api-*.tgz
```

Configure `~/.local/share/copilot-api/config.json`:

```json
{
  "auth": {
    "apiKeyConfigs": []
  },
  "providers": {
    "github-copilot": {
      "enabled": false
    },
    "google": {
      "type": "google",
      "baseUrl": "http://127.0.0.1:8731/v1beta",
      "apiKey": "dummy",
      "models": {
        "gemini-4-neon": {
          "contextWindow": 1048576,
          "maxOutputTokens": 65536,
          "inputModalities": ["text", "image"],
          "reasoningEfforts": ["low", "medium", "high"],
          "defaultReasoningEffort": "high"
        }
      }
    }
  },
  "contextManagement": {
    "messages": true,
    "responses": false
  },
  "upstreamTransport": {
    "headersTimeoutMs": 300000,
    "streamInactivityTimeoutMs": 300000
  }
}
```

Create `/etc/systemd/system/copilot-api.service`:

```ini
[Unit]
Description=copilot-api gateway (Codex Responses API -> Gemini via vertex-bridge), localhost only 127.0.0.1:4141
After=network-online.target vertex-bridge.service
Wants=network-online.target vertex-bridge.service

[Service]
User=<USER>
WorkingDirectory=/home/<USER>
Environment=HOME=/home/<USER>
Environment=NODE_USE_SYSTEM_CA=1
Environment=PATH=/usr/local/bin:/usr/bin:/bin
ExecStart=/usr/bin/copilot-api start
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Enable and start both services:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now vertex-bridge copilot-api
```

## 3. Codex Configuration (`~/.codex/config.toml`)

```toml
model = "google/gemini-4-neon"
model_provider = "copilot_api"
model_reasoning_effort = "high"
model_context_window = 1048576

[model_providers.copilot_api]
name = "OpenAI"
base_url = "http://127.0.0.1:4141"
model_catalog_url = "http://127.0.0.1:4141/models"
requires_openai_auth = false
supports_websockets = false
wire_api = "responses"
request_max_retries = 3
stream_max_retries = 3
stream_idle_timeout_ms = 300000

[model_providers.copilot_api.auth]
command = "/bin/echo"
args = ["dummy"]

[features]
api_key_model_discovery = true
```

## 4. Ubuntu 24.04 AppArmor Fix for Codex's `bwrap` Sandbox

On Ubuntu 24.04, the default `unprivileged_userns` AppArmor profile denies `net_admin` inside user namespaces, causing Codex CLI's bubblewrap sandbox to fail (`loopback: Failed RTM_NEWADDR`). Add a per-binary profile instead of disabling sandboxing:

```bash
sudo tee /etc/apparmor.d/bwrap >/dev/null <<'EOF'
abi <abi/4.0>,
include <tunables/global>

profile bwrap /usr/bin/bwrap flags=(unconfined) {
  userns,

  include if exists <local/bwrap>
}
EOF
sudo apparmor_parser -r /etc/apparmor.d/bwrap
bwrap --ro-bind / / --dev /dev --proc /proc --unshare-net --unshare-pid --die-with-parent true && echo OK
```

## 5. Verify & Notes

```bash
systemctl status vertex-bridge copilot-api --no-pager
curl -s http://127.0.0.1:8731/v1beta/models
curl -s http://127.0.0.1:4141/models
journalctl -u copilot-api -u vertex-bridge -f
```

- **Reasoning effort:** `copilot-api`'s `translateGoogleThinking` (`src/routes/messages/google-thinking.ts`) maps efforts above `medium` to `thinkingLevel: "HIGH"`, so `xhigh` is not sent upstream without patching that function. `copilot-api` still appends Codex's client-side `ultra` tier, which resolves down to `HIGH`.
- **Hidden models:** `gemini-4-argon` is filtered out by `copilot-api` because `models.dev` marks it deprecated.
- **Network scope:** Keep both `vertex-bridge` (`8731`) and `copilot-api` (`4141`) bound to `127.0.0.1` only.
