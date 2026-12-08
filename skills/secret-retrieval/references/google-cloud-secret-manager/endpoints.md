# Endpoint Wiring — Google Cloud Secret Manager Secret Retrieval

Literal API calls behind each capability named in `procedure.md`. All calls target
`https://secretmanager.googleapis.com` on the API v1 surface, with JSON request/response bodies,
authenticated by an OAuth2 bearer token (`Authorization: Bearer <token>`); workloads on Compute Engine or
GKE must carry the `cloud-platform` scope. The API also exposes a location-scoped regional surface
(`v1/projects/{project}/locations/{location}/secrets/...`) with the same method shapes; the project-scoped
global paths below are the ones the quickstarts document.

Source: Secret Manager API v1 discovery document and Google's Secret Manager documentation quickstarts,
retrieved 2026-12-07.

## Create Secret

`POST /v1/projects/{project}/secrets?secretId={secret_id}`

Note the secret ID rides in the query string, not the path. Request body, `Secret`:

```
{
  "replication": {
    "automatic": {}
  }
}
```

or, for user-managed replication (the `replicas` list is required and cannot be empty):

```
{
  "replication": {
    "userManaged": {
      "replicas": [ { "location": "us-central1" } ]
    }
  }
}
```

The replication policy cannot be changed after creation. Optional `Secret` fields exist for `ttl`,
`expireTime`, `labels`, `secretType`, `rotation`, and customer-managed encryption; they are not covered by
this skill's procedure.

Response (200), `Secret` — `name` (`projects/{project}/secrets/{secret_id}`), `createTime`, and `etag`
are output-only; input fields echo back.

## Add Secret Version

`POST /v1/projects/{project}/secrets/{secret_id}:addVersion`

Request body, `AddSecretVersionRequest`:

```
{
  "payload": {
    "data": "<base64-encoded secret bytes>",
    "dataCrc32C": "<int64, optional>"
  }
}
```

If `dataCrc32C` is omitted, the service generates and stores one. Response (200), `SecretVersion`:

```
{
  "name": "projects/{project}/secrets/{secret_id}/versions/{version_id}",
  "createTime": "<timestamp>",
  "state": "ENABLED",
  "etag": "<string>",
  "clientSpecifiedPayloadChecksum": "<bool>"
}
```

Version IDs start at 1 and increment for each subsequent version of the secret.

## Access Secret Version (read the value)

`GET /v1/projects/{project}/secrets/{secret_id}/versions/{version_id}:access`

`{version_id}` is a numeric version ID, an assigned alias, or `latest`. Response (200),
`AccessSecretVersionResponse`:

```
{
  "name": "projects/{project}/secrets/{secret_id}/versions/{version_id}",
  "payload": { "data": "<base64-encoded bytes>" }
}
```

The value is base64-encoded in `payload.data`; decode at the point of use and never log the decoded value.

## List Secret Versions

`GET /v1/projects/{project}/secrets/{secret_id}/versions?page_size={n}&page_token={token}`

Response (200), `ListSecretVersionsResponse`:

```
{
  "versions": [ <SecretVersion>, ... ],
  "totalSize": "<int32>",
  "nextPageToken": "<string, present if more results exist>"
}
```

Sorted newest-first by create time; `totalSize` is 0 when a filter is set. Metadata only — no payload
field is present.

## Get Secret Version (metadata)

`GET /v1/projects/{project}/secrets/{secret_id}/versions/{version_id}`

Response (200), `SecretVersion`: `state` (enum `ENABLED` / `DISABLED` / `DESTROYED`), `createTime`,
`etag`, `destroyTime` / `scheduledDestroyTime`, `clientSpecifiedPayloadChecksum`, `replicationStatus`,
`customerManagedEncryption`. No payload.

## Disable / Enable / Destroy Secret Version

`POST /v1/projects/{project}/secrets/{secret_id}/versions/{version_id}:disable`
`POST /v1/projects/{project}/secrets/{secret_id}/versions/{version_id}:enable`
`POST /v1/projects/{project}/secrets/{secret_id}/versions/{version_id}:destroy`

Each request body carries an optional `etag`: when supplied, the request succeeds only if it matches the
currently stored version's etag (optimistic concurrency); omitted means unconditional. Response (200),
`SecretVersion` in its new state. Destroy is terminal unless the secret carries a delayed-destroy TTL
(`versionDestroyTtl`, a secret-level field) — with it set, a destroy moves the version to `DISABLED` first
and destruction happens after the TTL expires.

## Update Secret (version aliases)

`PATCH /v1/projects/{project}/secrets/{secret_id}?updateMask=version_aliases`

Request body:

```
{
  "version_aliases": { "<alias>": "<version identifier>" }
}
```

Alias names must start with a letter, be at most 63 characters, and contain only letters, numerals,
hyphens, or underscores; `latest` and `new` are reserved (case-insensitive). The schema types alias
values as int64-encoded strings (version identifiers).

## Secret-level surface not covered by this skill

The API also exposes `GET /v1/projects/{project}/secrets/{secret_id}` (get), `GET
/v1/projects/{project}/secrets` (list), `PATCH /v1/projects/{project}/secrets/{secret_id}?updateMask=...`
(patch), `DELETE /v1/projects/{project}/secrets/{secret_id}` (delete), the IAM-policy methods
(`:getIamPolicy`, `:setIamPolicy`, `:testIamPermissions`), `:rotateSecret` and
`:enableManagedRotation` on the secret resource, and a backups surface under
`/v1/projects/{project}/locations/{location}/backups`. Their semantics are not detailed here; treat a delete of the secret resource as fully destructive.

## Errors

Non-200 responses follow the Google API JSON error convention (the discovery document defines a `Status`
schema). Per-operation error strings are not documented — handle by condition:
authorization failure (missing IAM permission on the secret), quota/rate limit (soft-enforced limits
listed in the procedure's error step), or not-found.
