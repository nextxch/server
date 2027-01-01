# nextxch Server - Deployment, Helm Charts, GitOps & Community Hub

[![Latest Server Release](https://img.shields.io/badge/nextxch%20Server-v1.9.1-2563EB?style=flat-square)](https://nextxch.com/trust/)
[![nextxch Desktop](https://img.shields.io/badge/nextxch%20Desktop-v1.9.1-059669?style=flat-square)](https://nextxch.com/desktop/)
[![Docker Pulls](https://img.shields.io/docker/pulls/nextxch/server?style=flat-square&color=0EA5E9)](https://hub.docker.com/r/nextxch/server)
[![Made in Germany](https://img.shields.io/badge/Engineered%20in-Germany%20(EU)-1E293B?style=flat-square)](https://nextxch.com/compliance/)

Official public operations, deployment, Kubernetes/Helm, GitOps, verification, and issue-tracking repository for **nextxch** - the single-binary sovereign mail and groupware server engineered in Germany by [iqmeta GmbH](https://nextxch.com/).

- **Website & Docs:** [nextxch.com](https://nextxch.com/) · [Admin Manual](https://nextxch.com/docs/) · [Live Demo (Zero Signup)](https://nextxch.com/demo/)
- **Docker Hub:** [`nextxch/server`](https://hub.docker.com/r/nextxch/server) (`linux/amd64` & `linux/arm64`, Cosign-signed)
- **Native Desktop Client:** [nextxch Desktop](https://nextxch.com/desktop/) (10 MB Rust + Tauri 2 for Windows, macOS & Raspberry Pi 5 - free & ad-free for any mail server · macOS: `brew tap nextxch/tap && brew install --cask nextxch/tap/nextxch-desktop` via [`nextxch/homebrew-tap`](https://github.com/nextxch/homebrew-tap))
- **Open-Source Standalone Webmail:** [`nextxch/nextxch-litewebmail`](https://github.com/nextxch/nextxch-litewebmail) (AGPLv3)
- **Mobile Apps:** [Apple App Store](https://apps.apple.com/app/nextxch-mail-calendar/id6837568901) · [Google Play](https://play.google.com/store/apps/details?id=com.iqmeta.nextxch)

> Note: This repository hosts deployment blueprints, Helm charts, Kubernetes manifests, GitOps workflows, JSON schemas, public Cosign verification keys, release notes, and the public issue tracker. The commercial `nextxch Server` source code is maintained privately by iqmeta GmbH (with optional Multi-Beneficiary Source-Code Escrow and a built-in 1-click Full-Exit into open RFC formats).

---

## Why nextxch?

- **Single Native Binary (~45 MB Idle RAM):** Runs on Linux (`.deb` / `.tar.gz`), Windows Server (`.msi` service), macOS, Docker (`amd64` / `arm64`), and Kubernetes with SQLite WAL, PostgreSQL 18, or Microsoft SQL Server - zero Redis, zero Kafka, zero multi-container sprawl.
- **Open Standards + Native Exchange Protocols:** ESMTP, IMAP4rev2, POP3, JMAP (RFC 8620/8621), CalDAV, CardDAV, WebDAV, and ManageSieve included in every tier, plus optional native Microsoft Outlook (MAPI over HTTP, EWS) and Exchange ActiveSync.
- **All-in-One Workplace Built In:** Webmail PWA (31 languages incl. RTL), synced RSS/Atom/JSON Feed reader, Mail Merge Studio & Datasource Hub (CSV, Excel `.xlsx`, REST API, Contacts & Cloud Files), Waves 1-3 Power Suite parity across Webmail and `nextxch Desktop`, Team Inbox on shared mailboxes (assignees, SLA, internal `@notes`), Team Chat, centralized corporate email signatures, Outbound Smart-DLP, WOPI Online Office (Collabora / ONLYOFFICE), local & cloud AI Assistant (Summaries, Drafts, Pre-Send Check & 1-Click Translation), GoBD WORM archive with ZUGFeRD/OCR, and a built-in transactional ESP (`/api/v1/send` + SendGrid/Postmark/Resend/Mailgun drop-in adapters).
- **Post-Quantum & Zero-Lock-In Security:** Hybrid Post-Quantum TLS 1.3 (`X25519MLKEM768`, FIPS 203), passwordless BSI TR-02102 hybrid device authentication (`Ed25519 + ML-DSA-65`, FIPS 204), Dual-DKIM (`Ed25519 + RSA-2048`), 8-engine AV/SpamGuard, NIS2 incident dossiers, and a 1-click Full-Exit migrator away from nextxch at any time.
- **Transparent Pricing:** Free forever up to **10 active mailboxes** (unlimited domains, aliases, shared mailboxes, and distribution lists). Business starts at EUR 2.40 down to EUR 1.20 per mailbox/year net.

---

## Highlights in v1.9.1

- **`nextxch Server v1.9.1` (Admin Cockpit UX, Unified Suppressions & API-Key Mailbox Send-As):** Self-hosted `'Inter'` (`tabular-nums`) & `'JetBrains Mono'` typography, all 8 sub-tabbed Admin views (`pLive`, `pOps`, `pSmtpQueue`, `pNetwork`, `pRules`, `pIntegrations`, `pSessions`, `pNextRemote`), complete Edit/Delete dialogs across ESP Studio, Retention/Legal Holds & Mail Merge, and 603 synced EN/DE i18n keys (`sw.js v243`); unified 4-store Suppression List (`/api/admin/reputation-shield/suppressions`) with 1-click release and automatic `530`/auth self-healing; API keys bound to real mailboxes (`ForwardAddress` / `mode=user`) authorize primary, alias & alias-domain senders over `/api/v1/send` and SMTP 587/465.
- **Protocol, Sieve, OutboundGuard, Smart-DLP & Webhook Parity:** OutboundGuard daily/hourly counter reset & persistent unlocked flags; visual Sieve recompilation & `AutoReplyLedger` reset on vacation/forwarding updates; `Bcc:` stripping, Smart-DLP (with local approver alerts & hold preview) & corporate signatures on SMTP relay bridge; Webhook health reset & key rotation; unified `SendAs`/`SendOnBehalf`, `SaveSentCopyToOwner`, group expansion & GoBD WORM across ActiveSync, EWS, SMTP 587 & JMAP.
- **`nextxch Desktop v1.9.1` (Account Isolation, Hybrid-PQC Resilience & Outbox Recovery across all 7 artifacts):** Disabled accounts (`enabled = 0`) strictly isolated across unread counts, badges, Unified Inbox, calendar reminders & sender pickers with full vault/crypto cleanup on deletion; Hybrid-PQC server clock-skew compensation, canonical primary email storage on alias login & stale `> 1024`B keyring cleanup; direct online send error reporting without draft loss (`retry_outbox_item` & `reopen_outbox_item`), Reply-from-Sent addressing & hardened auto-updater spawn.
- **Sovereign Meeting Recording, Local Whisper STT & AI Meeting Minutes (v1.9.0):** Fail-closed GDPR / Section 201 StGB recording in `nextxch Meet` (zero-container WebRTC host mix, REC banner, mandatory consent incl. lobby guests), local OpenAI-compatible Whisper STT (`.vtt` speaker correlation) & structured AI minutes (Zero-Retention, 1-click CalDAV tasks, Mailbox AI RAG), plus Desktop Recordings & AI Minutes modal.
- **Built on v1.8.x Foundations:** Hardened MailEnable/large-mailbox IMAP migration, ephemeral `nextxch Meet` chat images/PDFs, self-healing Desktop mail reconciler (JMAP/IMAP/REST), multi-OS rollback updaters, built-in `--healthcheck`, Local Mailbox AI Assistant (GDPR RAG), macOS AVFoundation & Camera/Mic entitlements, and inner-signed Windows binaries.

---

## 60-Second Quick Start

### Docker Compose (SQLite WAL, Zero-Config)

```bash
curl -fsSLO https://raw.githubusercontent.com/nextxch/server/main/docker/docker-compose.yml
docker compose up -d
```

Open `https://<your-server>/admin/` - the initial administrator password is written to `./nextxch-data/initial-admin-credentials.txt`.

### Native Linux Installer (Debian / Ubuntu / RHEL / ARM64)

```bash
curl -fsSL https://nextxch.com/install.sh | sudo bash
```

### Native Windows Server Installer (MSI Service)

```powershell
irm https://nextxch.com/install.ps1 | iex
```

---

## Verify Container & Release Signatures

Every `nextxch/server` Docker image and release tarball is signed with Sigstore Cosign using the public key committed in [`security/cosign.pub`](security/cosign.pub):

```bash
cosign verify \
  --key https://raw.githubusercontent.com/nextxch/server/main/security/cosign.pub \
  docker.io/nextxch/server:1.9.1
```

SHA-256 checksums and detached signatures for all binary installers are published at [nextxch.com/downloads/SHA256SUMS.txt](https://nextxch.com/downloads/SHA256SUMS.txt).

---

## Repository Contents

| Path | Description |
| :--- | :--- |
| [`docker/docker-compose.yml`](docker/docker-compose.yml) | Minimal 1-container production stack (SQLite WAL) |
| [`docker/docker-compose.postgres-s3.yml`](docker/docker-compose.postgres-s3.yml) | Active-Active PostgreSQL 18 + S3 Object Storage stack (zero Redis) |
| [`docker/sovereign-workplace/`](docker/sovereign-workplace/) | Complete EU Sovereign Workplace blueprint (`nextxch` + Collabora/ONLYOFFICE + Ollama + optional `nextremote`) |
| [`helm/nextxch/`](helm/nextxch/) | Official Kubernetes Helm v3 Chart (active-active, HPA, PDB, zero sticky sessions) |
| [`kubernetes/`](kubernetes/) | Raw Kustomize manifests for EKS, AKS, GKE, Hetzner, IONOS, OVHcloud, and K3s/RKE2 |
| [`gitops/`](gitops/) | Configuration-as-Code (`nextxch-cli config plan/apply`) for GitHub Actions & GitLab CI |
| [`ci/`](ci/) | Automated backup, restore, and DR probe pipelines (Ansible, GitHub Actions, GitLab CI, Azure DevOps) |
| [`schemas/nextxch-config-v1.schema.json`](schemas/nextxch-config-v1.schema.json) | JSON Schema (Draft 2020-12) for YAML editor autocomplete & validation |
| [`benchmarks/run-benchmark.sh`](benchmarks/run-benchmark.sh) | Reproducible memory and throughput benchmark helper |
| [`security/cosign.pub`](security/cosign.pub) | Official ECDSA P-256 Cosign public key for image & release verification |
| [`CHANGELOG.md`](CHANGELOG.md) | Release history for nextxch Server and nextxch Desktop |
| [`SECURITY.md`](SECURITY.md) | Vulnerability disclosure policy (RFC 9116) & verification guide |

---

## Free Admin Tools & Migration Guides

- **DNS, SPF, Dual-DKIM, DMARC & PTR Advisor:** [nextxch.com/dns-advisor/](https://nextxch.com/dns-advisor/)
- **100% Client-Side Email Header & ARC Analyzer:** [nextxch.com/header-analyzer/](https://nextxch.com/header-analyzer/)
- **Microsoft 365 & Exchange TCO Cost Calculator:** [nextxch.com/tco-calculator/](https://nextxch.com/tco-calculator/)
- **Migration Hub (hMailServer, M365, Exchange, IMAP, `.pst`, 1-Click Full-Exit):** [nextxch.com/migration/](https://nextxch.com/migration/)
- **Machine-Readable API & Agent Handbook:** [nextxch.com/llms-full.txt](https://nextxch.com/llms-full.txt) · [OpenAPI 3.1](https://nextxch.com/api/openapi.json)

---

## Feedback, Bug Reports & Support

- Found a bug or deployment issue? Open an [Issue](https://github.com/nextxch/server/issues/new/choose).
- Want to report a security vulnerability privately? See [`SECURITY.md`](SECURITY.md).
- Enterprise support, trials, or partner inquiries: [nextxch.com/contact/](https://nextxch.com/contact/) (`support@nextxch.com`).
