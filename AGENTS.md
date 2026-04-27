## Deployment server

Production server for Freshlocal Automation:

- IP: 91.98.200.160
- Purpose: Freshlocal Automation / Hermes + Codex + Telegram
- Runtime: Docker Compose
- OS target: Ubuntu 24.04
- Services:
  - Hermes Agent
  - Freshlocal API
  - Freshlocal worker
  - Postgres
  - Redis
  - n8n
  - Telegram gateway
  - Playwright
  - media generation workflows

Old server `188.245.146.148` should be treated as deprecated/test unless explicitly requested.
