# Google Cloud DNS — Zone Management Procedure

Create, read, update, and delete public managed zones in Cloud DNS and delegate a domain to them. Assumes an
authenticated OAuth2 identity holding DNS zone permissions on the project (for example the DNS Administrator
role) and the Cloud DNS API enabled on the project; provisioning those is out of scope. Record sets inside a zone
are in `dns-record-management`.

Source: Google Cloud DNS documentation (creating, modifying, and deleting zones; quickstart) and the Cloud DNS
API v1 discovery document, retrieved 2026-12-08.

## Common Sequences

1. **Host a new domain:** create a public zone → read it back and note its assigned name servers → set them at
   the registrar → verify delegation.
2. **Change a zone's settings:** read the zone → update its description or DNSSEC state.
3. **Remove a zone:** export its records → confirm with the operator → empty the zone down to its NS and SOA
   record sets → delete the zone.

## Operational procedure

### 1. Create a public zone

Provide a zone name (1–63 characters, starting with a letter, ending with a letter or digit, lowercase letters,
digits, and dashes only; unique within the project), the DNS name suffix of a domain you control (for example
`example.com.`), an optional description, and visibility `public`. Each zone belongs to one project. Cloud DNS
automatically creates the zone's NS and SOA records and selects its name servers. Do not rename the NS record or
change the name server list Cloud DNS selected. Success returns the zone with its output-only `nameServers`.

### 2. Read a zone

Get a zone by name or ID, or list a project's zones. Visibility distinguishes public zones, queryable from the
internet, from private zones, visible only to chosen VPC networks.

### 3. Update a zone

For a public zone, only the description and the DNSSEC configuration can change; labels can also be edited. DNSSEC
state is one of off, on, or transfer. **Before turning DNSSEC off on a zone that stays in use, deactivate DNSSEC
at the registrar first** (confirm with the operator), otherwise validating resolvers can fail to resolve names in
the zone. The update call returns an operation.

### 4. Delegate the domain

A new zone does not serve the domain until the registrar points at its name servers. Read the zone's assigned
name servers and set them as the domain's name servers at the registrar. Registrar mechanics and verification
steps are not described in the zone documentation used (unverified): consult the registrar's guidance, then
confirm with an ordinary lookup of the domain's NS and SOA records.

### 5. Delete a zone

**This is a hard-to-reverse action needing explicit operator confirmation before submission.** A deleted zone's
records are permanently removed and cannot be recovered; the documentation recommends exporting the zone's
records first. The documented command-line procedure first removes every record except the apex SOA and NS
record sets (for example by importing an empty file with replace-all-existing), then deletes the zone; treat
"zone holds only NS and SOA" as a precondition. State the zone, project, and record-set count in the confirmation.
Confirm completion with a not-found read.

### 6. Handle errors

An authorization failure means the identity lacks zone permission; an operator must grant it. Specific error
strings and quotas for zones per project and records per zone are not documented: report the
returned error verbatim as FAILED and handle by condition.

## Patterns

- **Visibility is not an updatable field.** The documented public-zone update surface covers description,
  labels, and DNSSEC only.
- **Name servers are output.** They are chosen by Cloud DNS, not supplied by the caller.
- **Empty first, then delete.** The documented teardown always clears records before the delete call.

## Known limitations

- Private, forwarding, peering, reverse-lookup, Service Directory, and cross-project binding zones are not
  covered, nor are server policies, response policies, or DNSSEC key management.
- Subdomain delegation from a Cloud DNS parent to a child zone elsewhere is not documented.
- Quotas for zones and records are not documented.

## Tools

Every operation maps to the Cloud DNS API v1 — see `endpoints.md`.

| Operation | Description | Category |
|---|---|---|
| Create Managed Zone | Create a public zone | Zone Write |
| Get Managed Zone | Read one zone | Zone Read |
| List Managed Zones | Enumerate a project's zones | Zone Read |
| Patch Managed Zone | Update description, labels, or DNSSEC state | Zone Write |
| Delete Managed Zone | Delete a zone and its records | Zone Delete |

## Verification checklist

- [ ] The zone name and DNS suffix satisfy the documented format
- [ ] The assigned name servers were read back and set at the registrar
- [ ] DNSSEC was deactivated at the registrar before being turned off on a live zone
- [ ] The operator confirmed any delete, and the zone held only NS and SOA records first
- [ ] A delete was confirmed by a not-found read
