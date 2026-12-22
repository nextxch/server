# nextxch Sovereign Workplace Blueprint (EU Alternative to Microsoft 365 & Google Workspace)

This Docker Compose stack deploys a complete, GDPR-compliant, US-CLOUD-Act-free workplace suite in minutes:

| Component | Role | Replaces |
| --- | --- | --- |
| **nextxch Server** | Mail, Calendar, Contacts, Tasks, Team Inbox, Team Chat, Built-in nextxch Meet (WebRTC + STUN), Local Mailbox AI Assistant (RAG), Files (WebDAV), GoBD WORM Archive, Transactional ESP, Native MCP Server | Exchange Online, Outlook Web, Copilot, Teams Meetings, Shared Mailboxes, Exclaimer, SendGrid |
| **Collabora Online (CODE)** | Live collaborative document editing (DOCX, XLSX, PPTX, ODT) directly inside nextxch Files via WOPI | Word / Excel / PowerPoint Online |
| **Nextcloud (optional `--profile portal`)** | Extended document portal, public share rooms and desktop sync | SharePoint / OneDrive |
| **nextxch Meet (built in) + optional LiveKit / Jitsi** | Zero-setup WebRTC P2P video meetings with built-in RFC 5389 STUN, guest lobby & seamless LiveKit SFU upgrade (Calendar, Booking, Polls, Team Chat & Desktop) | Microsoft Teams Meetings / Google Meet |
| **nextremote Relay (optional `--profile remote`)** | Zero-port, end-to-end encrypted remote access, branded QuickSupport, Helpdesk API, signed Webhooks & 1-click SSO via nextxch | TeamViewer, AnyDesk, ScreenConnect |

## Quick Start

1. Copy `.env.example` to `.env` and fill in your domain, admin password and optional EU Smart-Host credentials (e.g. Scaleway TEM, Brevo EU, EuropeanMX, Mailjet EU):

   ```bash
   cp .env.example .env
   nano .env
   ```

2. Start `nextxch` + Collabora Online:

   ```bash
   docker compose up -d
   ```

3. Open `https://mail.example.com/admin/` and complete the 3-minute check:
   - **Operations -> Readiness Health Score (0-100)**: verify all 8 operational checks.
   - **SMTP, Queue & Relay**: test your EU Hybrid Smart-Host preset (routes Microsoft 365, Gmail and T-Online with instant IP reputation, sends all other domains direct via MX) and copy the combined SPF record.
   - **Files & WOPI**: enter your Collabora Online discovery URL (`https://office.example.com/hosting/discovery`) so users edit Office attachments directly in nextxch Webmail and nextxch Desktop.
   - **Team Chat & Meetings**: built-in `nextxch Meet` works immediately with zero external setup (WebRTC P2P + RFC 5389 STUN + guest lobby); optionally add LiveKit SFU for seamless large-room upgrades or external Jitsi/BBB servers.
   - **nextremote (optional, opt-in)**: enable under **System -> Modules & Operating Mode**, then open **System -> nextremote** to connect `rd.nextremote.com` or your self-hosted `--profile remote` relay, activate 1-click Composer & Team-Inbox support invitations, signed Webhook routing into Team Inbox / Team Chat, Booking support links, or 1-click ES256 PKCE SSO (`RELAY_SSO_*`).
   - **API & MCP**: connect Claude Code, Cursor, Codex or Ollama to `POST /api/mcp` with a scoped `mcp.read` key for AI-assisted operations.

## Optional: Isolated Disposable Verify-Worker VPS

`nextxch` protects your primary mail server IP automatically (`EmailVerify__ProtectPrimaryMailIp=true`). To run high-volume SMTP RCPT TO list verification (`/api/v1/verify`) on a separate 3-4 EUR/month VPS without touching your main mail server IP, bind the worker on loopback behind an HTTPS reverse proxy (Caddy/nginx) on the second VPS:

```bash
docker run -d --name nextxch-verify-1 --restart unless-stopped \
  --security-opt no-new-privileges:true \
  -p 127.0.0.1:8080:8080 \
  -v nextxch-verify-1-data:/app/data \
  -e NEXTXCH_ROLE=verify-worker \
  -e ASPNETCORE_URLS=http://0.0.0.0:8080 \
  -e Storage__DataDirectory=/app/data \
  -e Smtp__ServerHostName=verify1.example.com \
  -e Bootstrap__AdminEmail=worker@verify1.example.com \
  -e Bootstrap__AdminPassword="$(openssl rand -base64 24)" \
  -e Bootstrap__DefaultDomain=verify1.example.com \
  nextxch/server:1.8.2
```

Terminate HTTPS for `https://verify1.example.com` in front of `127.0.0.1:8080` and register the HTTPS worker URL in **Admin -> ESP Studio -> Email Verify** (where you can also generate a ready-to-run `docker-compose.yml` with 1 click).

## Zero Lock-In & Full-Exit Portability

Every byte of data in this stack is exportable at any time in open standards:
- **Mail:** RFC 5322 `.eml` / Maildir + signed GoBD ZIP archive
- **Calendar & Contacts:** RFC 5545 `.ics` (CalDAV) & RFC 6350 `.vcf` (CardDAV)
- **Files:** Standard WebDAV / S3 / filesystem hierarchy
- **Configuration:** Declarative GitOps YAML (`nextxch-cli config export`)
