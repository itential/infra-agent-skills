# Google Cloud Secret Manager — Secret Retrieval Procedure

Reads a secret's current value, writes a new value as a new immutable version, and manages secret-version
states (enable/disable/destroy) on Google Cloud Secret Manager. Assumes the caller already holds an
authenticated OAuth2 identity whose IAM permissions cover the target secret; provisioning that identity or
its grant is out of scope here. Workloads running on Compute Engine or Google Kubernetes Engine must carry
the `cloud-platform` OAuth scope to reach this API.

Source: Google's own Secret Manager documentation — creating and accessing secrets, adding a secret
version, accessing a secret version, destroying a secret version, assigning version aliases, choosing a
replication policy, access control with IAM, and quotas and limits — plus the Secret Manager API v1
discovery document, retrieved 2026-12-07.

## Common Sequences

- **Read the current value:** access the `latest` version (or a pinned version number) — one call, no
  write.
- **Rotate a value:** add a new version, confirm the response reports state `ENABLED`, then disable the
  replaced version as the documented reversible safety step before any destroy.
- **Retire a value permanently:** disable first and observe consumers, then destroy — destroy is terminal
  by default, unless the secret carries a delayed-destroy TTL (step 6).

## Operational procedure

### 1. Resolve the secret resource and confirm access

A secret is addressed by project plus secret ID; every value operation hangs off that resource. Secret
names allow uppercase and lowercase letters, numerals, hyphens, and underscores, up to 255 characters
(constraints as stated on the console's creation page). If the secret resource does not exist yet, create
it — the create call also fixes the secret's replication policy (automatic or user-managed), and that
policy cannot be changed afterward. The permissions that matter here: creating a secret resource needs
`secretmanager.secrets.create` (Secret Manager Admin or Editor role); reading a value needs
`secretmanager.versions.access` (Secret Manager Secret Accessor is the least-privilege read role); writing
values needs `secretmanager.versions.add` (Secret Version Adder); the state operations need
`secretmanager.versions.enable`/`disable`/`destroy` (Secret Version Manager or Admin). IAM is granted on
secrets, never on individual versions — apply it at the lowest level of the hierarchy that works (a single
secret for a single-secret need).

### 2. Read a secret's value

Access the version to read: a numeric version ID, an assigned alias, or the built-in `latest` alias. The
response carries the payload base64-encoded; decode it where the value is consumed. The decoded value must
never be written into a log, transcript, ticket, or status message. Consistency caveat, documented: adding
a version and then immediately accessing it by its numeric version ID is a strongly consistent operation,
but that guarantee explicitly does not extend to reads through aliases or `latest` — a consumer reading
`latest` right after a rotation can still serve the previous value until propagation converges (other
operations are eventually consistent, typically minutes but sometimes hours).

### 3. Write or rotate a secret's value

**Confirm with the operator before adding a version to a secret whose current value is in active use.**
Secret data is immutable, so there is no in-place update: every write creates a brand-new, sequentially
numbered version (IDs start at 1 and increment), and every consumer doing an unversioned or `latest` read
resolves to the new value once propagation converges. The replaced version stays readable by its own
version ID until it is disabled or destroyed.

The write takes the payload base64-encoded; an optional CRC32C checksum may be supplied, and the service
generates and stores one if omitted. On the CLI, prefer feeding the value from a file over passing it as a
command-line argument — the documentation itself warns that a plaintext argument appears in the process
list and in shell history.

### 4. Read version metadata (not values)

List a secret's versions (newest first, paginated) or get one version's metadata: state, creation time,
etag, and destroy-timing fields. Metadata reads never return the payload — that is exclusively the access
operation's job.

### 5. Change a version's state: disable and enable

**Confirm with the operator before disabling a version.** A disabled version cannot be accessed, but its
contents still exist and the version can be re-enabled to restore access; disabled versions are billed
just like enabled ones. State changes take time to propagate through the system. The documentation's own
recommended retirement path is disable-first-then-observe: disable, watch the application's behavior, and
re-enable if something breaks — the reversible alternative to destroying.

### 6. Destroy a version (terminal by default — check the delayed-destroy setting first)

**This is a hard-to-reverse action needing explicit operator confirmation before submission.** Destroying
a version discards its contents; the state documentation says a destroyed version cannot be changed to
another state, and its data cannot be accessed or restored afterward. One documented exception to treat
as immediate: if the secret itself carries a delayed-destroy TTL (a secret-level setting outside this
skill's scope), a destroy call moves the version to the disabled state instead, and destruction happens
after the TTL expires. Check that setting before reporting a destroy as final.

### 7. Assign a version alias

**Confirm with the operator before moving an alias that live consumers read**, since it changes which version their reads resolve to.

Aliases give a version a stable, human-meaningful name; assign one by patching the secret with a
version-alias update mapping alias names to versions. Alias names must start with a letter, be at most 63
characters long, and contain only letters, numerals, hyphens, or underscores; `latest` and `new` are
reserved as alias names (case-insensitive). The quotas page lists an alias content limit of 50.

### 8. Handle documented errors and limits

- An authorization failure means the calling identity lacks an IAM permission on the secret — it needs an
  operator to grant the missing role, not a retry with the same token. The destroy page documents IAM
  changes as consistent within seconds; the access page describes IAM propagation as eventually
  consistent. Treat a just-granted role as effective after a short propagation wait rather than
  instantaneously.
- Quota and rate limits are soft-enforced per the quotas page: global secrets get 2 requests/second and
  120/minute per secret for add-version and secret-update operations, and 1 request/second and
  60/minute per version for enable/disable/destroy; project-wide, 90,000 access requests/minute against
  600 read and 600 write requests/minute. Regional secrets carry higher per-region limits. Soft
  enforcement means the service may keep serving beyond these limits while its backend can handle the
  load; back off on repeated failures rather than driving the rate higher.
- Exact error strings for these conditions are not documented — handle by condition
  (authorization, quota, not-found), not by literal string matching.

## Patterns

- **Every write is a new, immutable version — there is no in-place update of a value.** "Rotation" on this
  platform means adding a version; the replaced version remains addressable by its numeric ID until it is
  disabled or destroyed.
- **`latest` is a convenience, not a consistency guarantee.** The documented strong-consistency behavior
  covers add-then-access-by-version-number and explicitly excludes alias and `latest` reads; pin the
  version number when a sequence depends on reading back exactly what was written.
- **Replication is synchronous.** A create or update makes the data available across all configured
  replicas immediately; with a user-managed policy spanning multiple regions, the operation fails if any
  region is down, so data stays consistent rather than partially written. Automatic replication (the
  default) is Google-managed across regions and counts as a single location for billing.
- **Least-privilege roles map cleanly onto this procedure:** Secret Accessor reads values only, Secret
  Version Adder adds versions, Secret Version Manager owns the full version lifecycle, Admin covers
  everything including the secret resource itself.
- **Encryption-configuration changes are not retroactive** — an update to a secret's encryption settings
  applies only to versions added afterwards, per the API's own field documentation.

## Known limitations

- Does not cover secret-resource deletion, secret listing/patching, secret lifecycle metadata (TTL,
  expiration, rotation policy, labels, encryption configuration, notifications), managed rotation
  (the secret-level rotation operations), or the backups surface — the API exposes all of them; they
  are platform configuration or lifecycle operations, not value retrieval. A delete of the secret resource
  should be treated as fully destructive; its exact cascade semantics are not documented.
- Does not cover the location-scoped regional secret surface, which the API also exposes with its own
  rate limits; this procedure documents the project-scoped surface.
- Payload size limit is 64 KiB per secret version (quotas page content limit).
- Parameter Manager is a separate API surface with its own limits — not covered here.
- The delayed-destroy behavior of step 6 depends on a secret-level delayed-destroy setting this
  skill does not manage; confirm it before treating any destroy as immediate.

## Tools

Every operation maps to the Secret Manager API v1 — see `endpoints.md` for literal request/response
shape. The Google Cloud CLI is an equivalent transport for the same operations, not a separate tool.

| Operation | Description | Category |
|---|---|---|
| Create Secret | Create the secret resource; fixes its replication policy | Secret Write |
| Access Secret Version | Read one version's payload (numeric ID, alias, or `latest`) | Secret Read |
| List Secret Versions | Enumerate version metadata, newest first, paginated | Secret Read |
| Get Secret Version | One version's metadata and state | Secret Read |
| Add Secret Version | Create a new immutable version — the write/rotation operation | Secret Write |
| Disable Secret Version | Make a version inaccessible; contents retained, re-enableable | Secret Write |
| Enable Secret Version | Restore access to a disabled version | Secret Write |
| Destroy Secret Version | Discard a version's contents — terminal by default | Secret Delete |
| Update Secret (version aliases) | Map an alias name to a version | Secret Write |

## Verification checklist

- [ ] The target project, secret ID, and version addressing (numeric ID, alias, or `latest`) were made
      explicit before reading
- [ ] Any add-version against a secret with active consumers was confirmed with the operator,
      understanding it creates a new version rather than editing in place
- [ ] Disable and destroy were confirmed with the operator, and the secret's delayed-destroy setting was
      checked before treating a destroy as final
- [ ] The retrieved value was never written into a log, report, or status message
- [ ] Outcome reported using the platform's own state vocabulary (`ENABLED` / `DISABLED` / `DESTROYED`)
