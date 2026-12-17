# nextxch configuration as code (GitOps)

The whole server configuration as YAML files in Git: review changes as a plan in a pull request, apply them on merge.

| File | Purpose |
|---|---|
| `nextxch/mail.yaml` | Example configuration (domains, accounts, a shared mailbox, a list, a share, the smart host) |
| `github-actions.yml` | Workflow: validate and plan on pull request (plan as comment), apply on merge to `main` |
| `gitlab-ci.yml` | The same for GitLab CI: plan as merge request note, apply on the default branch |

Full guide: https://nextxch.com/docs/config-as-code/ (German: https://nextxch.com/de/docs/config-as-code/).
JSON Schema for editors: https://nextxch.com/schemas/nextxch-config-v1.schema.json (also served by every server at `/api/v1/config/schema`).

## Start

```bash
export NEXTXCH_URL=https://mail.example.com
export NEXTXCH_API_KEY=smk_...          # integration key with config.read / config.write
nextxch-cli config export --split nextxch/
git add nextxch && git commit -m "nextxch: initial export"
nextxch-cli config plan -f nextxch/     # exit 0: the files match the server
```

## Rules

- Secrets are never exported and never written into files. Reference them as `secretRef: {env: NAME}` or `secretRef: {file: path}`;
  `nextxch-cli` resolves them on the CI runner. The server itself only reads `NEXTXCH_SECRET_*` variables and files below `<data>/secrets/`.
- `plan` exits 0 (no changes), 2 (changes) or 1 (error). `apply` validates everything first and rolls back what it already did if a step fails.
- Deletes happen only with `--prune`, and only in the areas the `Manifest` document names (or the kinds present in the files).
  The last server administrator and domains that still have mailboxes are protected unless `--force`.
- Keys: create two tenant integration keys as server administrator (Admin > API & Integrations): one with `config.read` for plans,
  one with `config.write` for the apply job, restricted to the CI runner IPs if possible. Keys a tenant administrator creates
  work on that tenant only (domains, accounts, lists, shares, GAL and resource rules, webhooks of the tenant).
- Secrets inside lists work the same way: `hooks[].authHeaderValue` / `hooks[].hmacSecret` (MtaFilters) and `targets[].secret`
  (OpsAlerts) take a `secretRef`. `TlsSettings.acme` is applied at runtime without a restart.
- Configuration as a file is a Business feature (like API v1); the JSON Schema stays public.
