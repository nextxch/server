# Changelog

Complete verifiable release archive, checksums, and trust details live at [nextxch.com/trust/](https://nextxch.com/trust/).

## nextxch Server v1.6.9 (2026-12-18)

- **Outlook Calendar Suite (7 Views) & Full Desktop Parity:** Day, Work Week, Week, Next 7 Days, Month, horizontal Schedule View, and Agenda with Overlay/Side-by-Side mode, double mini-calendar, 15/30/60-min time scale, 1-click Focus Time, Daily Tasks bar, `.ics` import/export, 1-click Only filter, keyboard Delete with confirmation, and `Ctrl+Drag` event duplication.
- **Persistent Calendar Reminders & RFC 5545 Multi-VALARM:** Outlook-style reminder popup with dedicated sound, smart snooze, 1-minute meeting nudge, running-late quick note, Focus/Quiet mode, up to 5 alarms per event (Apple/CalDAV compatible), and cross-device SignalR delta sync.
- **Clean Email Snippets (JMAP & EWS):** Linear O(n) HTML scanner removes invisible preheader spacers, `<head>`/`<title>`/`<style>` blocks, unrendered template placeholders (`##...##`, `{{...}}`), and raw tracking URLs without ReDoS or LOH overhead.
- **Security & Performance Audit Hardening:** Team-Inbox write authorization on `nextremote` ticket invites, 64 KiB/timestamp bounds & compact SignalR deltas for reminder state, `DavResourceLimits`/VALARM caps/ETag oracle fix in Calendar, plus `requestAnimationFrame` drag-and-drop and O(E) day indexing in Webmail.

## nextxch Server v1.6.8 (2026-12-18)

- **Opt-In nextremote Integration:** Strictly opt-in integration with `nextremote` (completely hidden when disabled) featuring 1-click remote support invitations in Composer, Team Inbox, Calendar events, and Booking pages, clickable live ticket/session status badges in Team Inbox, signed HMAC webhook bridge into Team Inbox & Team Chat, a native ES256 PKCE SSO IdP for self-hosted nextremote Relays, and `--profile remote` in `docker/sovereign-workplace/`.
- **16 Account Batch Operations:** Expanded tenant-wide bulk management in Admin (quotas, daily send limits, forwarding, roles, enable/disable, forced password reset, MFA policies, archiving/DLP profiles, mailbox merge, and deletion) with mandatory dry-run preview, CSV result export, and full audit logging.
- **Webmail Edit as New Email (`resend`):** Re-open sent or existing messages in 1 click as a fresh editable email across reader, conversation threads, and mobile, consistent with `nextxch Desktop v1.2.23`.
- **Security & Stability Hardening:** Replaced 29 `Results.Forbid()` HTTP 500 responses with clean HTTP 403 JSON, enforced PKCE S256 for Sysop Google OAuth, and fixed the Admin API-key ghost-mail warning display.

## nextxch Desktop v1.2.23 (2026-12-17)

- **macOS Homebrew Cask:** Now installable via `brew install --cask nextxch/tap/nextxch-desktop` ([`nextxch/homebrew-tap`](https://github.com/nextxch/homebrew-tap), Apple-notarized `arm64` & `x64` DMGs).

- **Edit as New Email (`resend`):** Open any sent or existing email directly as a fresh editable message (including recipients, CC/BCC, non-inline attachments, hydrated `cid:` inline images, and original sender alias, without quote wrapping or duplicate signature).
- **Sender Display Name & RFC 5322 Quoting:** Automatically syncs the server profile display name into local accounts and properly quotes dotted display names (e.g. `company.de`) and UTF-8 umlauts in RFC 5322 `From` headers across JMAP and SMTP.
- **Signed & Notarized:** Windows x64 (Authenticode `CN=iqmeta GmbH`), macOS Apple Silicon & Intel (Apple Notarized), Linux ARM64 / Raspberry Pi 5 (`.deb`), plus Ed25519-signed in-app update manifest.

## nextxch Server v1.6.7 (2026-12-16)

- **1-Click hMailServer Migration Assistant:** Full-server and single-domain migration directly from `/admin/#/migrate` with LAN share or SHA-256 delta HTTPS push and transparent password takeover (legacy hMailServer hashes wrapped immediately in Argon2id and auto-upgraded to native `$argon2id$` on first login).
- **Account Merge & Bulk Operations:** Merge one mailbox cleanly into another (migrating mail and converting the source address into an alias) plus bulk delete and bulk forwarding in the Admin Cockpit.
- **JMAP RFC 8621 Per-Part Attachment Blobs:** Improved JMAP attachment blob addressing for external JMAP clients and `nextxch Desktop v1.2.22+`.
- **Admin Activity Columns & API-Key Mailbox Routing:** Last login / last email timestamps in account lists and optional target-mailbox assignment for API-key sender addresses.

## nextxch Server v1.6.6 (2026-12-15)

- **BSI TR-02102 Hybrid Post-Quantum Device Auth & TLS 1.3:** Passwordless device enrollment (`Ed25519 + NIST FIPS 204 ML-DSA-65`) with rotating refresh tokens, DPoP proof headers, hybrid Post-Quantum TLS 1.3 (`X25519MLKEM768`, FIPS 203), and Webmail device/session management.
- **NAT-Aware Stale-Credential Throttling:** Prevents false-positive office NAT IP bans when a single misconfigured client repeatedly retries an outdated password.

## nextxch Server v1.6.5 (2026-12-14)

- **Full Production Hardening & Webmail Polish:** Security audit wave hardening, improved Webmail performance, expanded GoBD/NIS2 evidence exports, and multi-arch signed Docker Hub releases (`linux/amd64` + `linux/arm64`).
