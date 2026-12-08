# Endpoints — Google Cloud DNS Zone Management

Literal wiring for the operations in `procedure.md`. All calls target `https://dns.googleapis.com` on v1 with
JSON bodies and an OAuth2 bearer token (scope `https://www.googleapis.com/auth/cloud-platform` or the Cloud DNS
read-write scope). `{managedZone}` accepts the zone name or numeric ID.

Source: Cloud DNS API v1 discovery document and Cloud DNS documentation, retrieved 2026-12-08.

## Create Managed Zone

`POST /dns/v1/projects/{project}/managedZones`

```
{
  "name": "my-new-zone",
  "description": "optional description",
  "dnsName": "example.com.",
  "visibility": "public"
}
```

`name` is unique within the project (1–63 characters, begins with a letter, ends with a letter or digit,
lowercase letters, digits, dashes). Response: `ManagedZone`, whose output-only fields include `id`,
`nameServers`, and `creationTime`.

## Get Managed Zone

`GET /dns/v1/projects/{project}/managedZones/{managedZone}`

## List Managed Zones

`GET /dns/v1/projects/{project}/managedZones`

Response: `ManagedZonesListResponse`. A visibility filter exists on the command-line tool; the REST filter
parameter name is not documented here.

## Patch Managed Zone

`PATCH /dns/v1/projects/{project}/managedZones/{managedZone}`

Body: a partial `ManagedZone` (`description`, `labels`, `dnssecConfig`). Response: an `Operation` whose status
is `pending` or `done`. A full-replacement `PUT` on the same path also exists and returns an `Operation`.

## Delete Managed Zone

`DELETE /dns/v1/projects/{project}/managedZones/{managedZone}`

No request body and no response body schema. The documented procedure empties the zone down to its NS and SOA
record sets first.

## Errors

Failures follow the Google API JSON error convention. Specific strings and zone or record quotas are not
documented; handle by condition (authorization, conflict, not-found).
