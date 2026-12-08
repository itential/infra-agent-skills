# Azure DNS — Zone Management Procedure

Create, read, update, and delete public DNS zones in Azure DNS and delegate a domain to them. Assumes an
authenticated Azure Resource Manager client with DNS zone write permission on the target subscription and
resource group; provisioning that identity is out of scope. Record sets inside a zone are in
`dns-record-management`.

Source: Azure DNS REST API specification (api-version 2018-05-01 stable line), the Azure DNS overview, and
Microsoft's tutorial for hosting a domain in Azure DNS, retrieved 2026-12-08.

## Common Sequences

1. **Host a new domain:** create the zone → read it back and note the four assigned name servers → set those
   name servers at the registrar → verify delegation.
2. **Inspect a zone:** get the zone → read its record-set count and limits → list record sets through
   `dns-record-management`.
3. **Remove a zone:** capture or export its records → confirm with the operator → delete the zone.

## Operational procedure

### 1. Create a zone

Provide the subscription, resource group, and zone name (written without a terminating dot). Creation does not
touch records beyond the defaults. **Send the create-only condition by default** (see `endpoints.md`): without it,
creating a name that already exists overwrites that zone, so confirm with the operator before omitting it. To
avoid overwriting a concurrent change instead, send the last-seen etag. Azure DNS assigns four name servers from a
pool at creation and automatically creates the zone's authoritative NS record set and its SOA record set. Success
returns the zone, including its assigned name servers and limits.

Assumption, unverified: the zone resource takes a location, and zones are global so the
value does not affect service; confirm the accepted value against the target environment.

### 2. Read a zone

Get the zone by name. The response carries the zone's properties but not its record sets: assigned name
servers, zone type (public or private), current record-set count, and the read-only ceilings for record sets per
zone and records per record set. List zones within one resource group or across a subscription; listing returns
up to 100 zones unless a smaller page size is requested.

### 3. Update a zone

The documented update changes tags only. Zone name, type, and name servers cannot be modified through it. An
update accepts the etag condition to avoid overwriting concurrent changes.

### 4. Delegate the domain

Delegation is a change made at the registrar, outside Azure. Requirements and checks:

- **Source of values:** read the zone's assigned name servers; they differ per zone.
- **What to set:** all four servers as the domain's NS records, regardless of the domain's top-level domain.
- **Name format:** each name ends with a period; some registrars add it automatically, so check which applies.
- **Not supported:** name servers that live inside the delegated zone itself (vanity name servers).
- **Verification:** an ordinary SOA lookup of the domain, without naming an Azure server. Allow at least ten
  minutes after the registrar change before treating a failure as real, since propagation takes time.

### 5. Delete a zone

**This is a hard-to-reverse action needing explicit operator confirmation before submission.** Deleting a zone
deletes every record in it, and the operation cannot be undone. No requirement to empty the zone first is
documented. State the zone, resource group, and record-set count in the confirmation. Delete is asynchronous: a
completed delete, an accepted long-running delete, and a no-content response are all documented outcomes; for an
accepted one, poll until the zone reads as not-found. An etag condition prevents deleting a concurrently
modified zone.

### 6. Handle errors

Failures return a cloud error with a code and message. No specific codes are documented:
report the returned error verbatim as FAILED, and handle by condition (authorization, conflict, not-found).

## Patterns

- **Create-only is explicit.** Without the create-only condition, creating an existing zone overwrites it.
- **Record-set limits are readable.** The zone reports its own record-set and per-set record ceilings; check
  headroom before bulk record work instead of assuming a fixed number.
- **The tutorial's SOA example is illustrative.** The sample output (refresh 3600, retry 300, expire 604800,
  default TTL 300) shows defaults seen in one example, not a guaranteed contract.

## Known limitations

- Covers public zones. Private zones (linked virtual networks, auto-registration) are not covered.
- Child-zone creation inside an existing Azure-hosted parent is not covered.
- DNSSEC signing configuration on the zone is not covered.
- Editing the zone's SOA fields is a record-set operation: see `dns-record-management`.
- Zone deletion cannot be undone; no recovery mechanism is described.

## Tools

Every operation maps to the Azure Resource Manager DNS API — see `endpoints.md`.

| Operation | Description | Category |
|---|---|---|
| Zones - Create Or Update | Create a zone (create-only supported) | Zone Write |
| Zones - Get | Read a zone's properties | Zone Read |
| Zones - List By Resource Group | Enumerate zones in a resource group | Zone Read |
| Zones - List | Enumerate zones in a subscription | Zone Read |
| Zones - Update | Change a zone's tags | Zone Write |
| Zones - Delete | Delete a zone and all its records | Zone Delete |

## Verification checklist

- [ ] The zone name was given without a terminating dot
- [ ] The assigned name servers were read back and all four were set at the registrar, with trailing periods
- [ ] Delegation was verified by an ordinary SOA lookup after the documented wait
- [ ] The operator confirmed any delete, knowing all records go with the zone
- [ ] A delete was confirmed complete by a not-found read
