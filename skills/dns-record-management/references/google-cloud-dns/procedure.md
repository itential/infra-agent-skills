# Google Cloud DNS — Record Set Management Procedure

Create, read, update, and delete resource record sets in an existing Cloud DNS managed zone, singly or as an
atomic batch. Covers standard record sets in a zone that already exists; zone creation and deletion are in
`dns-zone-management`. Assumes the caller holds an authenticated OAuth2 identity with DNS write permission on
the project (the project-wide `cloud-platform` scope or the narrower Cloud DNS read-write scope).

Source: Google Cloud DNS documentation (managing records, managing zones, quickstart) and the Cloud DNS API v1
discovery document, retrieved 2026-12-08.

Vocabulary: Cloud DNS operates on a **resource record set** — all values sharing one name and type — not on a
single record. Names are written fully qualified with a trailing dot.

## Common Sequences

1. **Point a hostname at an address:** confirm the zone exists and the name+type is free → add the record set
   (name, type, TTL, values) → confirm the result.
2. **Change the values of an existing record set:** read it first → apply a partial update, or submit a batch
   that deletes the old set and adds the new one → confirm the result.
3. **Make several record changes as one unit:** build a single batch of deletions and additions → submit it →
   wait for the batch to report done.
4. **Retire a hostname:** confirm with the operator → delete the record set → confirm it is gone.

## Operational procedure

### 1. Confirm the target and check conflicts

Identify the project, the managed zone (by name or numeric ID), the fully qualified record name, and the type.
The name must end in the zone's DNS suffix. Before any write:

- A name holding a CNAME cannot hold any other type, and a name holding another type cannot gain a CNAME. Two
  different types otherwise coexist under one name as separate record sets.
- To add a second type to a name that already has a record, add a new record set. Editing the existing set and
  changing its type replaces the original record.
- The apex NS and SOA record sets are created with the zone and cannot be deleted through the API; they go away
  only when the zone is deleted. The documentation also warns against renaming the zone's NS record or altering
  the name server list Cloud DNS assigned.

### 2. Read record sets

List a zone's record sets (optionally filtered by name or type, paginated) or get one by name and type. Reads
change nothing.

### 3. Add a record set

**Confirm with the operator when the name already resolves in production.** Supply name, type, TTL in seconds,
and the list of values. Success returns the created record set. Behavior when the name+type already exists is not
documented (unverified); read first and use step 4 to change an existing set.

### 4. Update an existing record set

Two documented routes:

- **Partial update:** change only TTL and/or values of one record set, identified by name and type. The
  documentation states that when calling the API directly (not through the CLI) the update must name the fields
  being changed in an update mask.
- **Replace through a batch:** submit one change that deletes the old record set (exactly as currently stored)
  and adds the new one. Use this when the whole set is being replaced or when the change must be atomic with
  other edits.

**Confirm with the operator before changing a record set that already resolves in production.** State the zone,
name, type, and old and new values.

### 5. Apply an atomic batch

A change holds a list of deletions and a list of additions applied together: all succeed or none does, so the
zone is never left half-modified. Assumption, unverified: each deletion must reproduce the stored record set exactly, so read
the current set first. Submit the change, then read it
back; its status is `pending` until the zone has applied it and `done` afterward. The batch reports whether the
zone is currently serving. The caller needs the baseline change-create permission plus whichever additional
permissions the specific additions and deletions require.

### 6. Delete a record set

**This is a hard-to-reverse action needing explicit operator confirmation before submission.** Deleted record
sets are permanently removed and cannot be recovered; the documentation recommends exporting the zone's record
sets first. State the zone, name, and type being removed. The apex NS and SOA sets cannot be deleted (step 1).

### 7. Confirm the result

- **Add / update:** read the record set back and compare TTL and values with what was submitted; for a batch,
  confirm the change status is `done`.
- **Delete:** a read of that name and type returns not-found.
- Resolver caches keep old answers until the previous TTL expires, so a query through a recursive resolver can
  lag the zone; the documentation says propagation depends on the TTL values involved.

### 8. Handle errors

- An authorization failure means the identity lacks DNS write permission on the project; an operator must grant
  it. Do not retry with the same token.
- Exact error strings and quota figures for record operations are not documented: report the
  returned error verbatim as FAILED and handle by condition (authorization, conflict, not-found), not by string
  matching.

## Patterns

- **Batch beats edit-in-place for replacements.** Deleting and re-adding inside one change leaves no window where
  the name has no record.
- **Zone files use relative names.** When importing a BIND-format file, a name without a trailing dot is read as
  relative to the zone's DNS name, which duplicates the suffix; append the dot to fully qualified names. An at
  sign is taken literally, so the apex needs its full domain name.
- **Import does not touch NS records by default.** Replacing the apex NS set through import requires an explicit
  option, and the new set must match both the name servers Cloud DNS assigned and the delegation held at the
  parent.

## Known limitations

- Weighted and geolocation routing policies on record sets, DNSSEC key operations, private-zone behaviors
  (forwarding, peering, response policies), and import/export are not covered.
- A record's TTL minimum and the zone and batch size quotas are not documented; consult
  platform-specific guidance before relying on a value.
- Every delete and every change to a live name is hard to reverse. Cloud DNS keeps no undo; reversal needs the
  prior values captured beforehand.

## Tools

Every operation maps to the Cloud DNS API v1 — see `endpoints.md`.

| Operation | Description | Category |
|---|---|---|
| List Record Sets | Enumerate a zone's record sets, optionally filtered | Record Read |
| Get Record Set | Read one record set by name and type | Record Read |
| Create Record Set | Add a record set | Record Write |
| Patch Record Set | Partially update TTL and values | Record Write |
| Create Change | Apply additions and deletions atomically | Record Write |
| Get Change | Read a change and its pending/done status | Record Read |
| Delete Record Set | Remove a record set (not the apex NS/SOA) | Record Delete |

## Verification checklist

- [ ] CNAME exclusivity and apex NS/SOA restrictions were checked before submitting
- [ ] The operator confirmed any delete, and any change to a name that already resolves in production
- [ ] Names were fully qualified with a trailing dot
- [ ] For a batch: the deletions were built from a fresh read and the change reached `done`
- [ ] The result was confirmed by reading back (add/update) or by a not-found read (delete)
