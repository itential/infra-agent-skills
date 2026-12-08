# Endpoints — Google Cloud DNS Record Set Management

Literal wiring for the operations named in `procedure.md`. All calls target `https://dns.googleapis.com` on the
v1 surface with JSON bodies and an OAuth2 bearer token. Accepted scopes: `https://www.googleapis.com/auth/cloud-platform`
or `https://www.googleapis.com/auth/ndev.clouddns.readwrite`. `{managedZone}` accepts the zone name or its numeric
ID. Record names are fully qualified with a trailing dot.

Source: Cloud DNS API v1 discovery document and Cloud DNS documentation, retrieved 2026-12-08.

## List Record Sets

`GET /dns/v1/projects/{project}/managedZones/{managedZone}/rrsets`

Optional query filters (name, type) and paging parameters exist on this method; their exact names are not
documented here. Response: `ResourceRecordSetsListResponse`, with a next-page token when more remain.

## Get Record Set

`GET /dns/v1/projects/{project}/managedZones/{managedZone}/rrsets/{name}/{type}`

Response: `ResourceRecordSet`.

## Create Record Set

`POST /dns/v1/projects/{project}/managedZones/{managedZone}/rrsets`

```
{
  "name": "test.example.com.",
  "type": "A",
  "ttl": 300,
  "rrdatas": ["198.51.100.5"]
}
```

Response: the created `ResourceRecordSet`. `ResourceRecordSet` also carries `kind`, `routingPolicy`, and
`signatureRrdatas`; routing policies are not covered by the procedure.

## Patch Record Set

`PATCH /dns/v1/projects/{project}/managedZones/{managedZone}/rrsets/{name}/{type}`

```
{
  "ttl": 300,
  "rrdatas": ["198.51.100.5"],
  "update_mask": { "paths": ["rrset.ttl", "rrset.rrdatas"] }
}
```

The documentation states the update mask is required when the API is called directly. Response: the updated
`ResourceRecordSet`.

## Create Change (atomic batch)

`POST /dns/v1/projects/{project}/managedZones/{managedZone}/changes`

Optional query parameter `clientOperationId` (client-chosen, must be unique among operations).

```
{
  "deletions": [ { "name": "test.example.com.", "type": "A", "ttl": 300, "rrdatas": ["198.51.100.5"] } ],
  "additions": [ { "name": "test.example.com.", "type": "A", "ttl": 300, "rrdatas": ["198.51.100.9"] } ]
}
```

Response: `Change` with `id`, `kind` (`dns#change`), `additions`, `deletions`, `isServing`, and `status`
(`pending` or `done`). The method's required permission is the change-create permission on the project, plus
extra checks that depend on the contents of the payload.

## Get Change

`GET /dns/v1/projects/{project}/managedZones/{managedZone}/changes/{changeId}`

Response: `Change`; poll until `status` is `done`.

## Delete Record Set

`DELETE /dns/v1/projects/{project}/managedZones/{managedZone}/rrsets/{name}/{type}`

Response: `ResourceRecordSetsDeleteResponse` (empty body shape). The apex NS and SOA record sets cannot be
deleted through this call.

## Errors

Non-success responses follow the Google API JSON error convention. Specific error strings and quota values for
record operations are not documented; handle by condition (authorization, conflict,
not-found).
