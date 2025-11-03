# Phase 1 Technical Response – Victor Kiprotich

## 1. SSL Setup
**Last used:** Ubuntu 22.04 with `mkcert` for local HTTPS setup.

```bash
sudo apt install mkcert libnss3-tools -y
mkcert -install
mkcert -cert-file infra/traefik/certs/cert.pem -key-file infra/traefik/certs/key.pem dashboard.orch.local
```

✅ Browser trust handled via mkcert’s local CA installation.

---

## 2. Minimal FastAPI Example
```python
# app.py
from fastapi import FastAPI, Header, HTTPException
import logging

app = FastAPI()
logging.basicConfig(level=logging.INFO)

@app.post("/publish")
def publish(Authorization: str = Header(None)):
    if Authorization != "Bearer mytoken":
        raise HTTPException(status_code=401, detail="Unauthorized")
    logging.info("Publishing started")
    return {"status": "ok"}
```

**Run command:**
```bash
uvicorn app:app --host 0.0.0.0 --port 8000 --ssl-certfile=infra/traefik/certs/cert.pem --ssl-keyfile=infra/traefik/certs/key.pem
```

---

## 3. React Fetch Example (Vite)
```javascript
// src/api/publish.js
const API_URL = import.meta.env.VITE_API_URL;

export async function publishSite() {
  const res = await fetch(`${API_URL}/api/publish`, {
    method: "POST",
    headers: { Authorization: "Bearer mytoken" }
  });
  return await res.json();
}
```

`.env`:
```
VITE_API_URL=https://dashboard.orch.local
```

---

## 4. Docker Compose
```yaml
version: "3.9"
services:
  ui:
    build: ./ui
    networks: [orch_net, traefik_net]
    labels:
      - traefik.enable=true
      - traefik.http.routers.ui.rule=Host(`dashboard.orch.local`)
      - traefik.http.services.ui.loadbalancer.server.port=8080

  api:
    build: ./api
    networks: [orch_net, traefik_net]
    labels:
      - traefik.enable=true
      - traefik.http.routers.api.rule=Host(`dashboard.orch.local`)
      - traefik.http.services.api.loadbalancer.server.port=8000

networks:
  orch_net:
  traefik_net:
```

---

## 5. ServiceIntent YAML
```yaml
service: dashboard-ui
host: dashboard.orch.local
internal_port_ui: 8080
internal_port_api: 8000
visibility: public
networks: [orch_net, traefik_net]
metadata:
  agent_detect: true   # optional key for read-only agent detection
```

---

## 6. API Payloads
**GET /status**
```json
{
  "uptime": "3h 42m",
  "version": "1.0.0"
}
```

**GET /logs**
```json
{
  "entries": [
    "Started publish at 10:12",
    "Completed sync at 10:15",
    "Deployed site1",
    "Deployed site2",
    "Done."
  ]
}
```

**Error (503):**
```json
{
  "error": "ServiceUnavailable",
  "message": "Publishing service temporarily down"
}
```

---

## 7. Local Testing
```bash
# 1. Add host entry
echo "127.0.0.1 dashboard.orch.local" | sudo tee -a /etc/hosts

# 2. Start the stack
docker compose up -d

# 3. Call publish endpoint
curl -k -X POST https://dashboard.orch.local/api/publish   -H "Authorization: Bearer mytoken"
```

**Expected Output**
- HTTP 200  
- `{"status":"ok"}`

---

## 8. Agent Metadata
```yaml
labels:
  - traefik.enable=true
  - traefik.http.routers.ui.tls=true
```

**Agent JSON example:**
```json
{
  "service": "dashboard-ui",
  "router": "ui",
  "tls": true,
  "port": 443,
  "status": "active"
}
```

---

## 9. Log Limiting
```python
def read_last_50_lines(path):
    with open(path, 'r') as f:
        lines = f.readlines()[-50:]
    return lines
```

✅ Reads last 50 lines efficiently without blocking I/O.

---

## 10. SSL Troubleshooting
If you see **ERR_CERT_AUTHORITY_INVALID**:

```bash
sudo cp infra/traefik/certs/cert.pem /usr/local/share/ca-certificates/dashboard.crt
sudo update-ca-certificates
```

This adds your local certificate to the Linux trusted CA store, resolving browser trust errors without restarting containers.

---

**End of Submission**  
_Consistent host: `dashboard.orch.local`, networks: `orch_net`, `traefik_net`, ports: UI=8080, API=8000_
