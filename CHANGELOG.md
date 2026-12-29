# Changelog

Complete verifiable release archive, checksums, and trust details live at [nextxch.com/trust/](https://nextxch.com/trust/).

## [1.9.0] - 2026-12-29

Synchronized release for **nextxch Server v1.9.0** and **nextxch Desktop v1.9.0** (all 7 platform artifacts: Windows setup, DE/EN MSI, portable, macOS ARM64/Intel DMGs, and Raspberry Pi 5 / Linux ARM64 `.deb`) delivering sovereign GDPR / Section 201 StGB meeting recording in `nextxch Meet`, local OpenAI-compatible Whisper STT transcription with speaker correlation, automated AI meeting minutes with Zero-Retention media deletion and 1-click CalDAV tasks, Hybrid-PQC alias enrollment, `YamlDotNet 18.1.2`, full cross-DB migration cycle & browser layout quality gates, and Desktop UX polish.

### nextxch Server v1.9.0
- **Sovereign Meeting Recording in `nextxch Meet` (GDPR & Section 201 StGB):** Fail-closed Admin policy (`AllowRecording` off by default, `AllowVideoRecording`, `RecordingRetentionDays`, `MaxRecordingMegabytes`, `AutoDeleteMediaAfterProtocol`, optional `LiveKitEgressEnabled`). Zero-container host recording in WebRTC P2P mesh (`AudioContext` mix + optional Canvas compositor + `MediaRecorder` + crash-safe chunk upload with magic-byte/quota checks and Desktop host token fallback `X-Nextxch-Meet-Token`), persistent REC banner, mandatory participant consent dialog including lobby guests (`MeetHub.AcknowledgeRecordingConsent`), audit trail in `SecurityAuditLogService`, and `/Meetings/Aufnahmen/` FileStorage retention sweep.
- **Local Whisper STT Transcription & Speaker Correlation:** OpenAI-compatible `POST /v1/audio/transcriptions` connector supporting local `whisper.cpp` / `faster-whisper-server` or EU endpoints with `LocalOnlyStrict`, DNS-pinned SSRF `ConnectCallback`, Admin test endpoint (`POST /api/admin/meetings/stt/test`), and automatic speaker correlation from the meeting timeline stored as `.vtt` under `/Meetings/Transkripte/`.
- **Automated AI Meeting Minutes & Zero-Retention:** `WebmailAiAssistantService.CompleteMeetingProtocolAsync` + `AiPromptGuard` produce structured minutes (summary, topics, decisions, action items, open questions) stored under `/Meetings/Protokolle/` (immediately searchable in Mailbox AI RAG), with 1-click CalDAV VTODO task creation, 1-click email summary delivery, and optional Zero-Retention immediate deletion of raw audio/video.
- **Security, Migrations & Pre-Rollout Quality Gates:** `POST /api/auth/device/enroll` accepts authenticated login aliases, alias domains, and UPNs without relaxing proof-of-possession; `YamlDotNet` upgraded to `18.1.2` (zero `NU1903`); legacy SQLite column migrations hardened and verified via `DatabaseMigrationCyclePreRolloutTests` (Up -> Rollback -> Up across SQLite, PostgreSQL 18 & SQL Server 2022), automated browser geometry checks, isolated Live-DB probe deploy, and Ed25519-signed 2h release attestations.

### nextxch Desktop v1.9.0
- **Recordings & AI Meeting Minutes Modal:** Built-in Recordings & AI Minutes modal directly inside Team Chat (`meetRecordings.ts`) with full Webmail parity, 1-click CalDAV tasks, and 1-click email summary sharing.
- **Right-Anchored Table Quick-Actions:** Table-view hover quick-actions now anchor cleanly to the right edge (`col-act-anchor`) so the Subject column is never obscured, omit duplicate Star when the flag column is visible, and honor empty `hoverActions: []`.
- **Accurate Per-Account RSS Unread Badge:** `total_unread_rss()` joins `accounts` with `enabled = 1` (ignoring paused/deleted accounts), background sync refreshes all enabled `nextxch` accounts, the dropdown annotates per-account unread counts, and the RSS view auto-selects the account owning feeds when the active account has none.

## [1.8.4] - 2026-12-22

Synchronized release for **nextxch Server v1.8.4** and **nextxch Desktop v1.8.4** (all 7 platform artifacts: Windows setup, DE/EN MSI, portable, macOS ARM64/Intel DMGs, and Raspberry Pi 5 / Linux ARM64 `.deb`) delivering hardened MailEnable and large-mailbox IMAP migration without false-positive skips, ephemeral room-scoped chat attachments and fullscreen modal in `nextxch Meet`, 60+ full-ecosystem audit fixes backed by 100% live endpoint coverage, and native macOS AVFoundation camera/microphone pre-authorization, full-screen maximize, and UI/sync hardening on Desktop.

### nextxch Server v1.8.4
- **MailEnable / Large-Mailbox IMAP Migration Hardening:** Fixed false-positive skips on large and re-run migrations: `MigrationDeduplicator` ignores broken, placeholder, and non-RFC `Message-ID`s, requires matching `From` + `Subject` + date proximity on Tier-2 `Message-ID` matches, enforces 1-to-1 multiset consumption on resume, and tracks active-run duplicates via SHA-256 only. `MailMigrationService` fetches folders > 5,000 messages in 2,000-message `FETCH start:end (UID)` chunks, raises the IMAP line cap to 4 MB, performs up to 100 automatic session reconnects with backoff, and reports detailed skip/warning breakdowns.
- **`nextxch Meet` Chat Images, PDFs, Links & Fullscreen Modal:** Ephemeral room-scoped chat attachments (`POST/GET /api/public/meet/{code}/attachments`, 10 MB cap, magic-byte validated PNG/JPEG/GIF/WebP + PDF, inline image preview + lightbox, drag & drop / `Ctrl+V` paste, strict SVG/HTML/executable rejection, immediate cleanup on `EndRoom`), clickable `https://`/`http://`/`www.` links, crisp 5-finger raised-hand icon, compact embedded pre-join layout + fullscreen modal toggle (`team-chat.js?v=20`, `SHELL_CACHE v241`, `meet-page.css?v=4`, `meet-page.js?v=8`), and macOS media fallback + retry guidance.
- **Full-Ecosystem Pre-Rollout Audit & 100% Live Endpoint Coverage:** 60+ API, frontend, security, and storage hardening fixes (including Hybrid-PQC `X-Nextxch-Device-Proof` URL-encoding parity, Webmail/Admin/ESP/Forms/Calendar/Protect/BackupMX contract fixes, and aligned Live-Demo mocks) backed by 100% live `EndpointDataSource` coverage, 4-layer frontend contract guards, Playwright browser E2E, and live Desktop-vs-Server roundtrip E2E.

### nextxch Desktop v1.8.4
- **Universal Undo/Redo (`Ctrl+Z`/`Cmd+Z` & `Ctrl+Y`/`Cmd+Shift+Z`), Copy/Cut/Paste & `Ctrl`/`Option`+Drag Copy:** App-wide undo/redo stack across Mail, Calendar, Files, Tasks Kanban, Notes, Contacts, and Team Inbox; preserved native editor undo in Compose (HTML & plain-text), Team Chat, Notes, Mail Merge, and Signature Editor; real message copy via `copy_message_to_folder` (JMAP `Email/import`, IMAP `UID COPY`, local DB) for `Ctrl`/`Option`+Drag and `Ctrl+C`/`X`/`V`; fixed PST folder drop (`dropEffect='copy'`); internal Files/Kanban/Calendar/Chip drag-and-drop with copy mode; `Ctrl+V` screenshot/file paste in Team Chat and Cloud Files; native macOS Edit menu (`nx:menu-edit`) and cross-platform OS file clipboard (Windows, macOS `NSPasteboard`, Linux `wl-copy`/`xclip`).
- **macOS Native Camera/Microphone & Full-Screen Maximize Fixes:** Native `AVFoundation` (`AVCaptureDevice`) camera/microphone pre-authorization before opening `WKWebView` meeting windows with host media status guidance, plus native AppKit `windowWillUseStandardFrame:defaultFrame:` so maximizing/zooming fills the full screen (`visibleFrame`).
- **UI Contrast, Sidebar Scroll Isolation & Reader Reset:** High-contrast quick-filter pills (`Sent`, `Drafts`, `Archive`) on green and dark wallpapers, isolated folder-tree scrolling (`grid-template-rows: minmax(0, 1fr)` + `overscroll-behavior: contain`) without scrolling the whole window, and automatic reader pane reset when switching mailboxes or folders.
- **Sync, Hybrid-PQC, Calendar & Files Hardening:** Hybrid-PQC `X-Nextxch-Device-Proof` percent-encoding parity, `db.rs` `labels_json` upsert preservation, recurring events > 365 days, remote CID inline images, WOPI first-visit re-render, and Forms field-type parity.

## [1.8.3] - 2026-12-22

Synchronized hotfix release for **nextxch Server v1.8.3** and **nextxch Desktop v1.8.3** adding self-healing JMAP/IMAP/REST mail reconciliation and instant UI deletion/flag refresh on Desktop alongside Webmail `/mail/chat` deep-link/`F5` reload fixes, Team-Chat `?msg=` collision fixes, and Service Worker fallback hardening on Server, all backed by permanent automated regression guards.

### nextxch Desktop v1.8.3
- **Self-Healing JMAP Mail Reconciler:** Full resyncs after `cannotCalculateChanges` and delta syncs where authoritative `Mailbox/get` counts (`totalEmails`/`unreadEmails`) disagree with local SQLite verify affected local UIDs via lightweight metadata-only `Email/get` (`id, mailboxIds, keywords`), atomically purge deleted/orphaned ghost emails (including FTS5 & attachment blobs), heal folder moves and read/flagged drift, clear emptied folders with zero extra RPCs, and fall through cleanly when `hasMoreChanges` exceeds 10 pages (zero extra HTTP requests when folder counts already match).
- **Instant UI Refresh, IMAP & REST Fallback Pruning:** Background and manual syncs now emit `mail:updated` whenever `unread_generation` changes (deletions, moves, read/flag updates even with 0 new arrivals); IMAP sync clears emptied folders (`EXISTS 0`) and prunes deleted UIDs; REST fallback reconciles folder moves (`move_and_update_flags_by_remote_uid`) and prunes removed messages.
- **Permanent Automated Sync Guards:** Added 6 new Cargo unit and loopback HTTP/IMAP tests covering `cannotCalculateChanges` ghost-email pruning (`16/8 -> 10/2`), silent count-drift self-healing on empty `Email/changes`, folder moves/read flags/emptied folders/`hasMoreChanges` overflow/large cache windows, IMAP pruning, and REST fallback move/pruning.

### nextxch Server v1.8.3
- **Webmail `/mail/chat` Deep-Link & `F5` Reload Fix:** `WebmailShellFallback.cs` and `router.js` now route `/mail/chat` and `/mail/chat/<channelId>` identically to all other 11 webmail apps, preserving direct channel navigation and clean `F5` reloads without 404 errors.
- **Team-Chat Message Deep-Link Fix:** `/mail/chat?channel=<id>&msg=<id>` and `?app=chat&channel=...&msg=...` no longer collide with email `?msg=` handling in `app.js`, jumping directly to the target chat message.
- **Service Worker Navigation & Static Fallback Hardening (`sw.js` `v238`):** `sw.js` never resolves `undefined` inside `event.respondWith` (returning explicit HTTP 503 responses to prevent Chromium `ERR_INVALID_RESPONSE`), plus explicit network-only bypass rules for `/secureshare/`, `/unblock/`, and `/api/secureshare/`.
- **Permanent Automated Regression Guards:** Added a 5-way webmail app parity test (`index.html`, `app.js`, `router.js`, `WebmailShellFallback.cs`, `DemoEndpoints.cs`), a dynamic HTTP-200 integration test covering every `KnownViewRoutes` entry, and Playwright Chromium E2E Scenario 8 (`Server.Webmail.DeepLinksReloadAndChatE2E`) verifying real `F5` reload with an active Service Worker on `/mail/chat`, `/mail/calendar`, `/mail/files`, `/mail/rss`, and `/mail/merge` plus live Team-Chat message deep-link jump.

## [1.8.2] - 2026-12-22

Synchronized release of **nextxch Server v1.8.2** and **nextxch Desktop v1.8.2** delivering comprehensive multi-OS installer, packaging, code-signing, media-permission, and auto-updater hardening across Windows, macOS, Linux, Docker, Helm, and Raspberry Pi 5, backed by new automated platform quality gates.

### nextxch Desktop v1.8.2
- **macOS Camera/Mic Hardened Runtime Entitlements & Native Media Permissions:** Added `com.apple.security.device.camera` and `com.apple.security.device.audio-input` Hardened Runtime entitlements on macOS plus an explicit `on_permission_request` handler for camera, microphone, and screen sharing in `nextxch Meet` across macOS, Windows, and Linux.
- **Complete Windows Inner-Binary Signing & MSI Hardening:** Configured Tauri `signCommand` to Authenticode-sign the inner `nextxch-desktop.exe` packaged inside MSI/NSIS installers and `uninstall.exe` (`CN=iqmeta GmbH`), and enforced `Secure="yes"` on `INSTALLDIR`.
- **Multi-OS Auto-Updater & Homebrew Cask Hardening:** Windows Portable single-instance release & clean SQLite WAL close prior to swap; `WinVerifyTrust` CRL offline fallback; Linux `.deb` relaunch avoiding `(deleted)` `ENOENT` and hard abort on tamper exit code `97`; macOS `codesign -R=...` + `Identifier` pinning + atomic bundle swap with rollback; hardened Homebrew Cask (`uninstall quit`, `big_sur`, platform-aware `livecheck`). Zero PowerShell invocations maintained in `.exe` and `.msi`.

### nextxch Server v1.8.2
- **Self-Updater Rollback & Hardening:** Switched to `sudo bash` instead of `sudo sh`, hardened Windows `apply-update.ps1` with backup, `robocopy` verification, and automatic rollback, added macOS `launchd` dual-process guard, Unix in-place rollback plus `nextxch-cli` `0755`, cross-platform asset-swap guard in `CheckSignedRelease`, Intel Mac RID fix, download stall timeout, built-in `dotnet /app/Nextxch.Server.dll --healthcheck` (no `curl` required in containers), and `Cache-Control: no-cache` on `/api/releases/latest`.
- **Fail-Closed Installers, Packaging, Compose & Helm Hardening:** Enforced fail-closed SHA-256 and Authenticode checks in `install.sh` and `install.ps1`, fixed Docker host `nextxch-cli` wrapper and `install-macos.sh` self-copy, added `HideTarget="yes"` in `Package.wxs`, hardened `Configure-NextxchInstance.ps1` ACL/stderr handling, added `deb/postinst` JSON escaping + `postrm` + `PackagerTool` (`Pax`, `ca-certificates`/`tzdata`/`libicu78`), fixed Postgres 18 `/var/lib/postgresql` and S3 Compose mounts/env vars, wired Helm `.Chart.AppVersion`, and added permanent platform quality gates (`InstallerAndPackagingGuardTests`).

## [1.8.1] - 2026-12-21

Synchronized release of **nextxch Server v1.8.1** and **nextxch Desktop v1.8.1** introducing 1-Click Instant `nextxch Meet` with automatic Desktop Host/Member Pre-Auth, resolving all follow-up audit findings (`S-1` through `S-10` and `D-1` through `D-7`), and aligning 38 Desktop-Server API contracts permanently guarded by `DesktopApiContractTests`.

### nextxch Meet 1-Click Instant Meetings & Pre-Auth
- **1-Click Instant Meetings:** Start instant `nextxch Meet` video calls directly from Team Chat, Calendar, and the Command Palette without extra dialogs.
- **Automatic Desktop Host & Member Pre-Auth:** Authenticated `nextxch Desktop v1.8.1` hosts and tenant members automatically receive pre-authorized join tokens for native Meet windows, eliminating self-lobby waiting while enforcing exact `(host, port)` origin pinning.

### Server Audit 1.8.0 Follow-Up Hardening (`S-1` - `S-10`) & Auth
- **Meet Reconnect, Race & LiveKit Fixes (`S-1`, `S-2`, `S-3`, `S-4`, `S-10`):** Admitted lobby guests now reconnect cleanly without leaving ghost peers or leaking `MaxMeshParticipants` slots (`S-1`); post-`AddToGroupAsync` connection ownership verification closes join/eviction/kick races (`S-2`); clarified anonymous-kick behavior recommending room lock or lobby (`S-3`); `AdmitGuest` prepares ICE servers and LiveKit upgrades before mutating room/group state (`S-4`); LiveKit SFU mode keeps SignalR connected for live host moderation and lobby admission (`S-10`).
- **SQL WORM Filter, Partial DB Indexes & Query Performance (`S-5`, `S-8`):** Added native SQL `retain_until_utc IS NOT NULL` filtering backed by partial indexes across SQLite, PostgreSQL, and Microsoft SQL Server so WORM RAG fallback finds older archived emails reliably (`S-5`), plus an optional `IncludeTotal` flag on `MessageListQuery` skipping unnecessary `SELECT COUNT(*)` queries (`S-8`).
- **Admin UI Ephemeral TURN Guidance (`S-9`):** Added a bilingual DE/EN helper hint on `nmTurnUser` in Admin Chat & Meetings recommending leaving the username empty for ephemeral HMAC-SHA1 TURN REST credentials rather than static passwords. (Design decisions `S-6` fail-closed quota lease and `S-7` 500-entry kick cap remain documented by design.)
- **Hybrid-PQC Device JWT on User-Owned `/api/auth/*`:** Passwordless `nextxch Desktop` Hybrid-PQC Device JWTs (`Ed25519 + ML-DSA-65`) now work on user-owned `/api/auth/*` endpoints while preserving Step-Up Auth enforcement and Admin isolation.

### nextxch Desktop v1.8.1
- **38 Desktop-Server API Contract Fixes & `DesktopApiContractTests`:** End-to-end alignment covering WOPI MS-WOPI POST Online Office, Private Channels (`isPrivate`), Pre-Send Smart-DLP, Step-Up Auth + `X-Step-Up-Token`, Files/Move/Copy/Shares/SecureShare/WebDAV, Polls/Bookings/Forms, Team Inbox, Sweep, Server Search, Theme/Wallpaper Sync, ICS Deduplication, and Visual Rules, backed by the new permanent `DesktopApiContractTests` Pre-Rollout integration suite.
- **Desktop Rust & UI Security Hardening (`D-1` - `D-7`):** Own IP and IDN account servers are trusted natively before IP/punycode warnings (`D-1`), meeting UI copy and buttons accurately reflect native window vs. OS browser launch with dead `.catch` removed (`D-2`), URL and Pre-Auth matching enforces exact `(host, port)` equality (`D-5`), and native Meet windows block downloads (`D-7`) while opening external chat links safely in the OS browser. Zero PowerShell invocations maintained in `.exe` and `.msi`.

## [1.8.0] - 2026-12-21

Synchronized flagship release of **nextxch Server v1.8.0** and **nextxch Desktop v1.8.0** introducing the Local Mailbox AI Assistant (GDPR RAG), built-in zero-setup `nextxch Meet` video meetings, and comprehensive security and performance audit hardening across Server, Webmail, and Desktop.

### Local Mailbox AI Assistant (GDPR RAG)
- **Actor-Scoped Mailbox AI Chat (`/api/mail/ai-assistant/status`, `POST /api/mail/ai-assistant/chat`):** Interactive multi-turn AI chat directly in Webmail and `nextxch Desktop v1.8.0` retrieving strictly actor-scoped context across Mail (including PDF, ZUGFeRD 2.2/XRechnung, and Office attachments), Calendar (honoring shared calendar private/free-busy masking), Drive/Files (`RootPath` and `FileRights.Read`), and Personal Online Archive.
- **Grounded Citations & 1-Click Reply Drafts:** Returns inline clickable citations (`[1]`, `[2]`), suggested follow-up prompts, and optional 1-click reply drafts (`draftReply`) with 100% local Ollama / LM Studio / vLLM zero-cloud support, admin policy toggle (`allowMailboxChat`), and per-domain/per-account overrides.

### Built-In Zero-Setup `nextxch Meet`
- **Zero-Container WebRTC Video Meetings (`/meet/{code}`, `/hubs/meet`, `/api/mail/meet/*`):** WebRTC P2P mesh (up to 6 participants with adaptive bitrate/resolution scaling), SignalR signaling, integrated RFC 5389 UDP STUN server (port 3478), optional ephemeral HMAC-SHA1 TURN REST credentials, and seamless automatic upgrade to LiveKit SFU for larger meetings.
- **Branded Portal, External Viewer Warnings & Deep Groupware Integration:** Pre-join camera/mic preview, guest lobby with host admission, visible External Viewer warnings (stage banner, participant badges, chat composer strip), Team-Chat-grade room chat (grouped avatars, clickable links, Markdown), room lock, screen sharing, strict CSP/`Permissions-Policy` headers, and 1-click integration across Calendar events, Booking pages (`/book/`), Group Scheduling Polls, Team Chat, Instant Meetings, and `nextxch Desktop v1.8.0`.

### Security & Performance Audit Hardening
- **Mailbox AI RAG Hardening:** Pre-retrieval quota and concurrency lease (`RagUsageLease` + `_retrievalGate` `503 AI_BUSY`), paginated fallback retrieval via `ListMessagesPageAsync`, bounded WORM scans (`200/folder`, `1,000/total`), strict exclusion of S/MIME, PGP/MIME, Hybrid-PQC, and Inline-PGP encrypted emails from AI context (no auto-decrypt, no key harvesting), zero-ReDoS linear `ParseDraftReplyBlock`, newest-8 `SanitizeHistory`, extracted attachment/Drive text caching (`SetCachedAttachmentTextAsync`), bounded <= 1-year explicit-year calendar windows, and streaming blob reads without full-copy overhead.
- **nextxch Meet & Webmail Hardening:** TURN credentials never exposed publicly on `/meet/{code}` or `/info` (delivered only after authentication or host lobby admission via `LobbyAdmitted`); enforced `KickedPeerIds`/`KickedPrincipalIds` bans (`403 KICKED`) and single-session `SessionReplaced` eviction; per-user (20) and per-tenant (200) room caps, creation rate-limit (429), scheduled-room protection (`StartsAtUtc`), atomic JSON restart persistence, and periodic 10-minute cleanup; LiveKit Twirp RoomService moderation propagation (`RemoveParticipant`/`MutePublishedTrack`/`DeleteRoom`) with 15-minute join tokens and zero query-string token leakage; 60-bit CSPRNG room codes (`nxm-xxxx-xxxx-xxxx`); per-connection Hub and per-IP STUN rate limits; guest privacy redaction (zero `PrincipalId`/emails); runtime `NextxchMeet.Enabled` enforcement; single `chatHistory` delivery with incremental DOM append; and strict same-origin `/meet/` detection in Webmail Calendar and Meeting Polls.
- **Server & Cross-DB Stability Hardening:** Fixed critical SQL Server Error 8622 in `DequeueNextSmtpAsync` across SQL Server, PostgreSQL 18, and SQLite; eliminated Windows file-sharing IOExceptions in Human Gatekeeper (`ActiveSpamDefenseRuntimeService`) via atomic temp swap and shared reads; neutralized CSV formula injection in Forms exports; added single-node SignalR session revocation and strict WebAuthn 400/401 validation; and closed 11 frontend/admin/Service-Worker contract fixes.

### nextxch Desktop v1.8.0
- **Mailbox AI Assistant & `nextxch Meet` Integration:** Native right-sidebar Assistant tab with citations and 1-click compose drafts plus 1-click `nextxch Meet` links across Calendar and Team Chat.
- **Desktop Security, S/MIME & Updater Hardening:** Fixed outbound S/MIME signing to sign the SHA-256 digest instead of raw body bytes; restricted native meeting windows strictly to own account hosts and `meet.nextxch.com` (separate `office` purpose for WOPI editors); added macOS Team-ID pinning (`JSRWPKD8C9`), Windows private-staging protected Win32 DACL + `FILE_SHARE_READ` TOCTOU handle lock across SHA-256/Authenticode verification and installer launch, RAII `UpdateInstallGuard` lock release on failed installs, fail-closed `localOnly` defaults, server `draftReply.to/cc/bcc` rejection, and full lexical Rust `#[cfg(test)]` production-code scanning verifying zero PowerShell invocations in `.exe` and `.msi`.

## [1.7.1] - 2026-12-20

Maintenance, lifecycle, and migration reliability release for **nextxch Server v1.7.1** (compatible with `nextxch Desktop v1.7.0`).

### Account & Domain Lifecycle
- **Immediate Address Release & Admin Recycle Bin:** Soft-deleting an account now releases its email address immediately across all 7 delete paths, enabling immediate re-creation or reuse. A new Admin Cockpit **Deleted Accounts (Recycle Bin)** view supports one-click **Restore** (including restoring into an alternate target email address) and **GDPR Art. 17 Permanent Erase**.
- **GDPR Art. 17 Permanent Erase & WORM Safety:** Permanent erasure scrubs primary email PII, cascades cleanly across all dependent records, and preserves WORM-safe blob reference counts so legal-hold/GoBD archive blobs remain intact.
- **Startup Auto-Repair & Self-Healing Quotas:** Added startup auto-repair for legacy soft-deleted accounts and quota drift, alongside self-healing `principals.used_bytes` accounting across SQLite, PostgreSQL, and Microsoft SQL Server.
- **Domain Rename & Delete Hardening:** Fixed primary-address updates during Domain Rename, resolved the phantom Domain-Delete deadlock via proper `ArchiveMailbox` cascade cleanup, and added an alias-domain deletion guard.
- **Security & Admin Operations Hardening:** Immediately revokes Drive and Public-Folder group access rights upon group soft-delete; fixed CLI `PATCH Account` data loss and implemented real CLI `delete Domain`; added Admin self-lockout guards; added a new **"Empty Entire Mailbox (All Folders)"** action; and eliminated `[object Object]` error messages in the Admin UI across all 31 languages.

### Migration, Import & Sync Idempotency
- **3-Tier Folder-Scoped Deduplication & Concurrency Lock:** Re-running or resuming imports now uses folder-scoped 3-tier deduplication (SHA-256 content hash + normalized `Message-ID` + fallback header fingerprint) with a per-mailbox concurrency lock across IMAP, Exchange EWS, Microsoft 365, hMailServer, PST, and Account Merge.
- **MailEnable & Large-Mailbox IMAP Hardening:** Hardened the IMAP migrator with `UID SEARCH ALL` / `UID FETCH`, `EXAMINE -> SELECT` and `BODY.PEEK[] -> RFC822` fallbacks, mid-folder auto-reconnect and resume, EOF infinite-loop protection, STARTTLS support, Modified UTF-7 folder decoding, and accurate `INTERNALDATE` + trailing `FLAGS` parsing.
- **Exchange EWS, Microsoft 365, Self-Restore & RSS Sync Fixes:** Added Exchange EWS batch bisection and transient retry backoff, fixed EWS Sync pagination beyond 512 items, enabled Microsoft 365 `ImmutableId` tracking with transient retries, added automatic search re-indexing after Self-Restore, and introduced canonical URL deduplication for RSS feed entries.
- **Cross-DB Test Suite Expansion:** Added 50+ new cross-DB unit and integration tests covering SQLite, PostgreSQL, and Microsoft SQL Server.

## [1.7.0] - 2026-12-19

Synchronized release of **nextxch Server v1.7.0** and **nextxch Desktop v1.7.0**.

### Server & Webmail
- **Synced RSS / Atom / JSON Feed Reader (`/mail/rss` & `/api/mail/rss/*`):** Full server-backed feed reader with folder organization, card and compact grid views, customizable refresh intervals, ETag/If-Modified-Since background polling, website feed autodiscovery, OPML 2.0 import/export, 1-click AI article translation, and delta sync (`/api/mail/rss/sync`) with `nextxch Desktop v1.7.0`.
- **Mail Merge Studio & Datasource Hub (`/mail/merge`, `/api/mail/datasources*`, `/api/mail/merge/*`):** Connect CSV/TSV uploads, Excel (`.xlsx`) workbooks, authenticated REST/JSON APIs (with JSONPath extraction & connection tester), CardDAV Contacts, and nextxch Cloud Files; build templates with `{{Placeholder|Fallback}}`, load existing drafts, attach static or per-recipient cloud files, inspect live preview with email/duplicate/placeholder diagnostics, run test sends, and execute rate-limited campaigns with live progress, cancellation, and RFC-safe CSV delivery reports.
- **Waves 1-3 Webmail Power Suite:** Right Context Sidebar (My Day agenda/tasks + Sender Context), drag-and-drop Recipient Chips across To/CC/BCC, Multi-Signatures & Placeholder Templates, 6x6 Table Picker & Format Painter, Forward as `.eml`, 0-ms Quick Filter Bar & Pills, Favorites & Saved Search Folders, Follow-Up & Watch-for-Reply, QuickSteps, 1-Click Server Rule from Email, Global Attachment Manager, Row Hover Quick-Actions, Conditional Formatting, Reader Zoom, and standalone Calendar Popout.
- **Local & Cloud AI Pre-Send Check & 1-Click Translation (`/api/mail/ai-assistant/check` & `/translate`):** Pre-send email review in Composer (spelling, tone, missing attachment detection, corrected suggestion), 1-click reader & RSS article translation across languages, and per-domain AI provider overrides with connection testing (`/api/admin/ai-assistant/overrides/test`) and usage metrics.

### nextxch Desktop v1.7.0
- **Synchronized Version Line & Full Webmail Parity:** Aligned with `nextxch Server v1.7.0`, bringing Synced RSS Reader, Mail Merge Studio & Datasource Hub, Right Context Sidebar (My Day + Sender Context), Recipient Chips, Multi-Signatures & Templates, QuickSteps, Follow-Up & Watch-for-Reply, Conditional Formatting, Global Attachment Manager, recurring calendar `EXDATE` / series truncation (`this`, `this and following`, `all`), native Calendar popout window, and zero PowerShell calls (pure native Win32 APIs).

### Security & Performance Audit Hardening
- **Linear HTML5 Sanitizer (`SafeHtmlSanitizer`):** Replaced regex sanitization in RSS and Mail Merge HTML rendering with a linear HTML5 tokenizer and text-node encoder blocking mutation XSS (`<<x>img...`), whitespace-obfuscated `</script >`, unclosed tags, SVG/MathML/iframe/form containers, and entity-obfuscated `javascript:` / `data:image/svg+xml` URLs.
- **Iterative OPML & Bounded XLSX Parsing:** Replaced recursive OPML parsing with an iterative stack (depth cap 16, max 500 entries) preventing stack overflows; enforced XLSX shared-string cell caps (4,096 chars), total table char caps (16M), ZIP entry caps (1,000), 3-letter column ref bounds, and safe `date1904` serial handling.
- **AI & Datasource SSRF / Secret / OOM Guards:** Enforced SameOrigin secret reuse protection (switching endpoint origin never forwards stored encrypted API keys), `SocketsHttpHandler.ConnectCallback` IP filtering blocking IMDS (`169.254.169.254`), private ranges on tenant overrides, and public IPs under `LocalOnlyStrict`, bounded 2 MiB AI response streaming, and expanded `AiPromptGuard` CSS hidden-text stripping (`width:0`, `clip:rect`, `text-indent:-9999px`).
- **Inbound SpamGuard & DSN / Webhook Hardening:** Sender-, 7-day-TTL-, and 5-use-replay-bound `nxm2` `VERIFIED_OWN_DSN` tokens; weaponized DSNs with non-DSN attachments or phishing receive zero trust credit and never bypass FTRL or `ALIAS_LEAK_DETECTED`; RFC 2765 SIIT (`::ffff:0:0:0/96`) IP blocking in `WebhookService.IsPrivate`; hardened null-sender notification checks; and CSV formula injection protection on all exported reports.
- **Desktop Audit Hardening:** Deep-cloned `UiPrefs` cache isolation, 500-entry caps on follow-up/watch-for-reply maps, strict CSS color & `http(s):` URL validation without credentials, and RFC 5545 `EXDATE` (incl. `TZID` & `YYYYMMDD`) accuracy in desktop calendar reminders.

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
