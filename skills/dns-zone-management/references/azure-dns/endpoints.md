# Endpoints — Azure DNS Zone Management

Literal wiring for the operations in `procedure.md`. All calls target `https://management.azure.com` with an
Azure Resource Manager bearer token and the required query parameter `api-version=2018-05-01`. `{zoneName}` is
the zone name without a terminating dot.

Source: Azure DNS REST API specification (2018-05-01), retrieved 2026-12-08.

Zone path:
`/subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.Network/dnsZones/{zoneName}`

## Zones - Create Or Update

`PUT {zone path}?api-version=2018-05-01`

Optional headers: `If-Match: <etag>` (omit to always overwrite; supply the last-seen etag to avoid overwriting
concurrent changes) and `If-None-Match: *` (create only; blocks updating an existing zone; other values are
ignored). Body: a zone resource with `location` and `properties`. Assumption, unverified: `location` takes
`global`.

Does not modify records in the zone. Response: the zone, including `etag`.

## Zones - Get

`GET {zone path}?api-version=2018-05-01`

Returns the zone's properties but not its record sets. Properties of interest (read-only): `nameServers`,
`zoneType` (`Public` or `Private`, default `Public`), `numberOfRecordSets`, `maxNumberOfRecordSets`,
`maxNumberOfRecordsPerRecordSet`. Private zones also carry `registrationVirtualNetworks` and
`resolutionVirtualNetworks`.

## Zones - List By Resource Group

`GET /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.Network/dnsZones?api-version=2018-05-01&$top={n}`

## Zones - List

`GET /subscriptions/{subscriptionId}/providers/Microsoft.Network/dnszones?api-version=2018-05-01&$top={n}`

`$top` defaults to 100 when omitted.

## Zones - Update

`PATCH {zone path}?api-version=2018-05-01`

Optional header `If-Match: <etag>`. Body: `{ "tags": { "<key>": "<value>" } }` — tags are the only updatable
field. Does not modify records.

## Zones - Delete

`DELETE {zone path}?api-version=2018-05-01`

Optional header `If-Match: <etag>` (omit to always delete). Documented warning: all records in the zone are
deleted and the operation cannot be undone. Documented outcomes: deleted, accepted as a long-running operation,
or deleted with no content.

## Listing record sets of a zone

Record-set listing under a zone (all types, or filtered by name suffix) belongs to `dns-record-management`.

## Errors

Failures return a cloud error body with `error.code` and `error.message`. No specific codes are enumerated; report them verbatim.
