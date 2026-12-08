# Arista EOS — BGP Troubleshooting Decision Tree

Covers `session_down`, `session_flapping`, `route_missing`, and `unexpected_best_path` on Arista EOS. All checks are read-only; none of the entry points changes switch state.

Source: Arista EOS User Manual, version 4.37.0F, BGP chapter and its command reference (retrieved 2026-12-08). Commands below use the IPv4 forms; the manual lists `show ipv6 bgp` and `show bgp` counterparts for IPv6 and other address families, and this file does not detail them.

## Read-only checks this file relies on

- `show ip bgp summary [vrf <name>]` — one row per neighbor: neighbor address, BGP version, remote AS, messages received/sent, input/output queue depth, `Up/Down` (time in Established, or current status), `State`, and the `PfxRcd`/`PfxAcc` prefix counters. A neighbor flagged `m` is under maintenance.
- `show ip bgp neighbors <addr> [vrf <name>]` — per-neighbor detail: state, number of transitions to Established, last state and last event, last sent and received NOTIFICATION (code and time, with a repeat count on received ones), negotiated capabilities, message and prefix counters, inbound-drop counters by reason, local/remote TCP endpoints, TTL, and TCP socket statistics.
- `show bgp neighbors <addr> history` — up to eight recorded failures per peer, each with type (static or dynamic), remote AS, time, and event text. Only failures that occur before a session is established are recorded, and the command requires the multi-agent routing protocol model.
- `show ip bgp neighbors <addr> received-routes | routes | advertised-routes` — what the peer sent (including routes its inbound policy rejected), what was accepted, and what the switch sends to the peer.
- `show ip bgp [<prefix>] [detail]` and `show ip bgp not-installed` — the BGP table, every learned path for a prefix, and routes BGP holds but could not install.
- `show bgp debug policy inbound|outbound neighbor <addr> ipv4 unicast [vrf <name>] [route-map <name>] <prefix>` — evaluates a route map against a prefix and prints the result of every sequence and match clause.
- `show bgp instance` — instance-wide peer counts (configured, unconfigured, disabled, established).

## Arista state vocabulary

The neighbor output uses the RFC 4271 state names (Idle, Connect, Active, OpenSent, OpenConfirm, Established). Two differences from the other vendors in this skill:

- The `State` column of `show ip bgp summary` shows an abbreviated word for the Established state (`Estab` in the manual's example), and the prefix counts sit in their own `PfxRcd` and `PfxAcc` columns rather than replacing the state. Read `show ip bgp neighbors` for the unabbreviated `BGP state is ...` line.
- Arista's own description of the states differs from RFC 4271's: Idle is described as the state in which the switch refuses inbound connections and starts its own TCP attempt, and Active as a state that resets the retry timer and returns to Connect. Report the state word as shown and use the other fields as evidence; do not infer a cause from the state name alone.

## Entry point: session_down

A peer that is not in Established.

1. Run `show ip bgp summary`. A row whose `State` is Established-equivalent means the peer is up; recheck the symptom. An `m` flag means the peer is deliberately in maintenance mode — report that as the explanation.
2. Run `show ip bgp neighbors <addr>` and read the BGP state line, `Last state`, `Last event`, `Last sent notification` and `Last rcvd notification`, and the `Connect timer` and `Idle-restart timer` lines (an active idle-restart timer means the switch will retry the connection on its own after the configured interval).
3. Run `show bgp neighbors <addr> history`. The event text records why recent connection attempts failed before establishment; the manual's own example shows `Connect (No route to host)` for an unreachable peer and `bad AS number` for a remote-AS mismatch. Report the literal event text. If the command is unavailable, the switch is not using the multi-agent protocol model.
4. Map the evidence to documented conditions:
   - **Peer reaches Connect/Active repeatedly with connect failures in history** — transport to the peer is failing. The manual documents these related settings: an eBGP peer more than one hop away requires `ebgp-multihop` (not honored if the only route to the peer is the default route), a TTL-security (`ttl maximum-hops`) limit on the neighbor, a passive-mode neighbor that accepts TCP connections but never initiates them (inference: if both ends are passive, neither side initiates), and the requirement that the VRF has an IPv4 router ID or at least one IPv4 L3 interface. Compare each against the configuration rather than assuming one.
   - **History shows a bad AS number** — the remote AS configured on the neighbor differs from the AS the peer presented.
   - **Peer is IPv6 and exchanges no IPv6 routes, or an IPv4 prefix over IPv6 transport lacks a next hop** — the manual states IPv6 routes are not negotiated unless the neighbor is activated in the IPv6 address family, and that IPv4 prefixes over IPv6 peers need an IPv4 next-hop address (`local-v4-addr` or `auto-local-addr`).
   - **Dynamic peer never forms** — the listen-range peer group must cover the peer's address, and a peer filter, if referenced, must accept the peer's AS (a filter with no match statements accepts any AS).
   - **Session dropped and sits Idle after a very large update** — the manual states a neighbor that exceeds its `maximum-routes` limit has peering disabled (the manual gives 256000 routes as the system default for the limit) and that the connection becomes Idle once the limit is reached. A peering disabled this way is reset with a clear command, which changes state and is outside this skill.
   - **Last sent/received notification names a cause** (for example `Cease/administrative reset` or `Cease/peer de-configured`) — report the literal text with its timestamp; it identifies which side ended the session.
5. If none of the above fits, report the literal `show ip bgp neighbors` output and the history output. Not documented: a structured list of causes behind a peer that stays in Idle or Active without a history entry — consult platform-specific guidance.

## Entry point: session_flapping

A peer that reaches Established but does not stay there.

1. In `show ip bgp neighbors <addr>`, read `Number of transitions to established` and the `BGP state is ..., up for` duration. A count that keeps rising with a short up-time confirms flapping.
2. Read `Last sent notification` and `Last rcvd notification` together with `Last event`. A received notification with a repeat count shows how often the peer sent the same error; the time stamps show which side ended the session most recently.
3. Compare the configured and negotiated timers on the `Hold time is ..., keepalive interval is ...` and `Configured hold time ...` lines. The manual's defaults are a 60-second keepalive and a 180-second hold time, and a session closes when no message arrives within the hold time. A hold time of zero keeps the session up indefinitely.
4. Check the message statistics: a climbing notification count, or queues (`InQ depth`/`OutQ depth`, `Recv-Q`/`Send-Q`) that do not drain, are evidence to report. Read the TCP retransmission count in the socket statistics as evidence of transport trouble.
5. If the session drops right after a burst of updates, compare `PfxRcd` against the configured `maximum-routes` limit (see session_down).
6. Run `show bgp neighbors <addr> history` and note that it only records failures that occurred before a session was established, so a session that comes up and then drops will not appear there; its entries still show whether re-establishment attempts are failing.
7. If `bgp log-neighbor-changes` is enabled (the manual lists it as configurable), the log carries a message per state change; report the log lines as evidence. Not documented: a list of causes of repeated Hold Time Expired or Cease notifications — report the evidence and consult platform-specific guidance.

## Entry point: route_missing

A neighbor is Established but an expected prefix is not in the table or not in use.

1. Run `show ip bgp neighbors <addr> received-routes` and look for the prefix. By default the switch keeps routes that inbound policy filtered out, so this list includes rejected routes; if the retention was turned off for that neighbor (`no neighbor ... rib-in pre-policy retain`), rejected routes are discarded and will not show.
2. Run `show ip bgp neighbors <addr> routes` (accepted routes). In received-routes but not in routes — an inbound policy rejected it. Run `show bgp debug policy inbound neighbor <addr> ipv4 unicast <prefix>` to see which route-map sequence and match clause produced the result. When the neighbor uses additional paths, add the path identifier to the command.
3. Not in received-routes — the peer is not sending it. On an EOS peer, `show ip bgp neighbors <local-address> advertised-routes` shows what that peer sends to this switch. Also read the neighbor's `Inbound updates dropped by reason` counters in `show ip bgp neighbors`: AS-path loop detection, enforced first-AS, originator-ID match, next hop equal to a local address, and invalid next hop for single-hop eBGP each have their own counter, and a non-zero count there is evidence the update arrived and was discarded.
4. In accepted routes but not used — run `show ip bgp <prefix> detail` and read the route flags. `#` in `show ip bgp not-installed` marks a route BGP holds but did not install in the routing table; the status codes `s` (suppressed), `S` (stale) and `%` (pending BGP convergence) are also documented. Where the optional convergence feature (`update wait-for-convergence`) is enabled, route updates to the routing table and to peers are held back after a reload or BGP restart until convergence is declared (the documented default upper bound is 300 seconds); `show bgp convergence` reports the convergence state.
5. Prefix absent in an outbound direction — run `show ip bgp neighbors <addr> advertised-routes` and, for a policy question, `show bgp debug policy outbound neighbor <addr> ipv4 unicast <prefix>`. The manual notes that with an outbound route map applied, only routes that match at least one map sequence are advertised. The `bgp missing-policy` setting controls whether routes are permitted or denied by default in each direction when a policy is missing; the default is permit, and setting it to deny removes installed routes from the peer.
6. If the evidence fits none of these, report it and mark the cause as not documented — consult platform-specific guidance.

## Entry point: unexpected_best_path

A prefix has several paths and the selected one is not the expected one.

1. Run `show ip bgp <prefix> detail`. Every learned path is listed with its attributes, and each path that was not selected carries a `Not best:` line with the deciding reason. The documented reasons are: path weight, local preference, AS path length, origin, path MED, eBGP path preferred, IGP cost, AS path details, ECMP-Fast configured, router ID, originator ID, router-ID tie-break configured, cluster list length, cluster-list-length tie-break configured, peer IP address, path ID, redistributed route exists, another route from the same AS is a better BGP route, peer not ready, unusable, and unknown. Report the reason for each non-selected path as the evidence.
2. Compare against the documented knobs that change the outcome (all disabled by default unless stated): `bgp always-compare-med`, `bgp bestpath as-path ignore`, `bgp bestpath med confed`, `bgp bestpath med missing-as-worst` (a missing MED is otherwise treated as 0), `bgp bestpath tie-break router-id`, `bgp bestpath tie-break cluster-list-length`, and `bgp bestpath ecmp-fast` (enabled by default: within an ECMP group the earliest-received path stays active unless a tie-breaker applies; the `no` form makes the selection ignore arrival order). Weight is not carried between switches and defaults to 0 for BGP-learned routes and 32768 for locally originated paths.
3. Fixed points from the documentation: weight is evaluated first and the highest wins, and AS path length is the third step with the shorter path preferred. When every criterion ties, the route from the peer with the lowest address is installed.

## Explicit unknowns for this vendor (do not fill from general knowledge or another vendor)

- Not documented: the complete ordered list of best-path criteria. Only the two fixed points in step 3 of `unexpected_best_path`, the lowest-peer-address final tiebreak, and the `Not best:` reason names are documented. Do not substitute Cisco's, Junos's, or FRRouting's order.
- Not documented: the meaning of each notification code beyond the literal text the switch prints.
- Not documented: a troubleshooting narrative that lists the usual causes of an Idle or Active peer; the checks above are assembled from the individual command and feature descriptions.
- Not covered: BGP address families other than IPv4 and IPv6 unicast (EVPN, VPN, labeled-unicast, flow-spec) and graceful-restart behavior.

## Patterns

- `received-routes` shows more than `routes` by design; the gap between them is the set of routes an inbound policy rejected, and that gap is where policy-related `route_missing` cases are found.
- A clear command (hard or soft) resets sessions or re-evaluates policy; it is a remediation action and is not part of this read-only tree. Hard reset ends the session; soft reset keeps it.
- The manual advises a clear after changing weights, distribution lists, timers, or administrative distance; an observed attribute that does not match the configuration may reflect a change not yet applied (inference).

## Known limitations

- Read-only. No step clears a session, changes policy, or alters any setting.
- Output examples in the manual are IPv4 unicast; field presence can vary with address family and software version.

## Tools

| Operation | Description | Category |
|---|---|---|
| SSH or console CLI session to the switch | Run the read-only `show` checks listed above | Transport |

## Verification checklist

- [ ] The symptom category matched one of the four entry points above
- [ ] For `session_down` and `session_flapping`, both the neighbor detail output and the connection-failure history were read
- [ ] For `route_missing`, the received, accepted, and advertised route views were compared for the prefix
- [ ] For `unexpected_best_path`, the `Not best:` reason for every non-selected path was reported
- [ ] Every conclusion is paired with the literal output that supports it, and unknowns above are reported as unknowns
- [ ] No configuration or reset command was run
