# Secret Retrieval — Vendor Index

One row per supported vendor. Each vendor directory holds its own `procedure.md` (the full
step-by-step) plus wire-level `endpoints.md`.

| Vendor / Platform | Directory | Scope | Notes |
|---|---|---|---|
| HashiCorp Vault | `hashicorp-vault/` | Read/write a secret in the KV v1 or KV v2 secrets engine; delete/undelete/destroy a KV v2 version | Token-based auth (`X-Vault-Token`); KV v2 is versioned and soft-delete capable, KV v1 is not |
| 1Password (Connect API) | `1password/` | Read/create/update/delete a vault item and its field values | Requires a self-hosted 1Password Connect server plus a scoped Connect access token; items hold multiple typed fields, not one bare value |
| CyberArk Conjur | `cyberark-conjur/` | Retrieve/set the value of a `variable` resource (a "secret") | Two-step auth (login for API key, then authenticate for a short-lived access token); the variable resource itself must already exist via policy before a value can be set |
| CyberArk Privilege Cloud | `cyberark-privilege-cloud/` | Retrieve/change a privileged account's credential value; trigger verify/reconcile | Session-token auth via Logon; "accounts" are the addressable unit, not bare key/value secrets; retrieval is documented as intended for human/interactive use, not high-volume automation |
| AWS Secrets Manager | `aws-secrets-manager/` | Get/put a secret value; rotate a secret; describe secret metadata | SigV4-signed calls; versioned via staging labels (`AWSCURRENT`/`AWSPENDING`/`AWSPREVIOUS`), not sequential version numbers |
| Azure Key Vault | `azure-key-vault/` | Get/set/delete/list a secret in a Key Vault instance | OAuth2 bearer token (Azure AD) scoped to `https://vault.azure.net/.default`; every Set creates a new version automatically, versions are immutable |
| Google Cloud Secret Manager | `google-cloud-secret-manager/` | Create a secret resource; read a version's value (numeric ID, alias, or `latest`); add a version (the write/rotation operation); list/get version metadata; enable/disable/destroy a version; assign version aliases | OAuth2 bearer token (GCE/GKE workloads need the `cloud-platform` scope); secret data is immutable — every write is a new sequentially-numbered version; version states ENABLED/DISABLED/DESTROYED; destroy is terminal unless the secret sets a delayed-destroy TTL (then destroy first disables); replication policy is fixed at creation; `latest`/alias reads are explicitly excluded from the strong-consistency guarantee that covers add-then-access-by-version-number; soft write rate limits (global secrets: 2 qps + 120 qpm per secret). Managed rotation, secret-level delete/patch, backups, and the regional surface are not covered |
| Delinea Secret Server | `delinea-secret-server/` | Read a secret (whole, or one field by slug) by numeric ID; overwrite a field value | Native REST API with an OAuth2 password-grant token; secrets addressed by numeric ID, values held in a slug-keyed items list. Secrets may require check-out, approval or a comment, which can block API reads (no documented bypass). Delinea Platform-mediated calls (different base path and token source), check-out calls and search are not covered. The field-level read call and domain parameter are unverified |

**Not in scope for this skill:** PKI certificate issuance/renewal (see the separate
`certificate-management` skill — HashiCorp Vault PKI and AWS Certificate Manager are covered there,
not here), and secrets-engine/vault/mount configuration (enabling a KV engine, creating a Key Vault
resource, authoring a Conjur policy that defines a variable) — this skill assumes that setup is
already done and a specific secret/path/item/account already exists to read or write.

Audit-log redaction of secret values and per-access records are not universal across these platforms; `SKILL.md` hedges both as "where a platform documents it".
