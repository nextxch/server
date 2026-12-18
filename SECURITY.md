# Security Policy

## Supported Versions

Security fixes are backported and shipped immediately for the latest release line of **nextxch Server** and **nextxch Desktop**.

| Component | Supported Version |
| :--- | :--- |
| nextxch Server | `1.6.x` (latest: `1.6.9`) |
| nextxch Desktop | `1.2.x` (latest: `1.2.23`) |
| nextxch-litewebmail | `1.0.x` (latest: `1.0.2`) |

## Reporting a Vulnerability

**Please do not report security vulnerabilities through public GitHub issues.**

Report vulnerabilities privately to **iqmeta GmbH**:

- **Email:** `security@nextxch.com` (fallback: `support@nextxch.com`)
- **RFC 9116 Policy:** `https://nextxch.com/.well-known/security.txt`
- **Web Form & Disclosure Policy:** `https://nextxch.com/legal/vulnerability-disclosure/`

### Response Targets

- **Acknowledgement & triage:** within 24 hours
- **Critical hotfix target:** within 48 hours of confirmed reproduction
- **Coordinated disclosure:** agreed jointly with the reporter once patched builds are available

## Verifying Official Artifacts

### Docker Images (Sigstore Cosign)

```bash
cosign verify \
  --key security/cosign.pub \
  docker.io/nextxch/server:1.6.9
```

### Release Archives & Installers (SHA-256 + Cosign)

- Server checksums: `https://nextxch.com/downloads/SHA256SUMS.txt` (+ `.sig`)
- Desktop checksums & Ed25519 manifest: `https://nextxch.com/downloads/desktop/SHA256SUMS.txt`, `latest.json`, `latest.json.sig`
- Windows binaries (`.exe`, `.msi`): Authenticode signed via Azure Trusted Signing (`CN=iqmeta GmbH`)
- macOS `.dmg` releases: Apple Developer ID Application signed & notarized (`iqmeta GmbH`)
