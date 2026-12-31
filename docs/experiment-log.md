# What we tried on one Mac

[Diagnosis](triage.md) · [Workaround](standalone-trial.md) · [Scope](compatibility.md)

**Test environment:** macOS 15.7.7 on Apple silicon, Tailscale 1.106.7 Standalone, AmneziaVPN 5.1.1 (10) with AmneziaWG, no Tailscale exit node. Observed 30–31 December 2026. All numbers are snapshots, not expected constants. Server-side work occurred during the investigation; its effect was not isolated. These are repeated observations on one machine, not independent replications across networks.

## Results at a glance

| Test | Intervention | Result |
|---|---|---|
| E0 | None; already running | Nearby peer reachable, coordination stale |
| E1 | 11 scoped host routes | Local route error became a timeout; no recovery |
| E3, E5 | Change binding in `netcheck` only | Region measurements returned, extension still failed |
| E4 | Bind by route in the extension | Fresh map by 7 s; failure returned after rollback |
| E6 | Plain restart, then later a restart with the setting | Plain restart failed; fresh map by 8 s with the setting; failure returned after rollback |
| E7 | Repeat with the setting and observe for 150 s | Fresh map by 7 s; stream stayed active, setting retained |

## E0 · A working LAN peer hid lost coordination

The backend was `Running` but `Self.Online` was false. There was no active map request and the message counter did not move for 30 seconds. One of two peers answered directly on the same LAN. `netcheck` reported no measured regions and `UDP=false`.

A local UDP socket route lookup without sending a datagram succeeded unbound and when bound to the VPN. Binding to the physical interface returned `ENETUNREACH` in three of three attempts. A destination that already had a narrow route through the physical interface worked in three of three local lookups. The extension logged `network is unreachable` and `no route to host`. These lookups test route selection, not packet delivery or firewall policy.

## E1 · Fixing the route lookup was insufficient

We temporarily added scoped IPv4 host routes to eight control and three home-region relay addresses. With a physical-interface bind, all eleven TCP 443 attempts changed from immediate `ENETUNREACH` to timeout. Sampled unbound routes still used the VPN. We stopped and independently verified removal of the test routes. E2, a broader unscoped variant, was not run.

A filter or the access network could explain the timeouts. We did not inspect the active filter rules or establish the Kill Switch state. This is a negative result, not a recommendation to add routes or weaken protection.

## E3 and E5 · CLI comparison and cold start

On the second day we started Tailscale with AmneziaWG already active. The service said Connected, but the backend remained in `NoState` for over nine minutes. There was no local address, no peer map, no active map request and no regions in the extension's DERP map. The client could not fetch the control key. Logs showed route errors during [DNS fallback](https://github.com/tailscale/tailscale/blob/v1.106.7/net/dnsfallback/dnsfallback.go#L130-L161).

System resolution worked. An ordinary process established verified IPv4 TLS to control and a sampled relay, both with normal routing and an explicit VPN-interface bind. A separate CLI control handshake succeeded. None of these tested the extension's own connection.

We alternated default CLI binding (A) and route binding in a **child process only** (B). Both days produced the same sequence:

| `netcheck` | A1 | B1 | A2 | B2 |
|---|---:|---:|---:|---:|
| Regions with latency | 0 | 27 | 0 | 27 |
| UDP reported | false | false | false | false |

In E5 the process IDs, split routes, defaults and resolver snapshot were stable at sampling points. The CLI used a [fallback public map](https://github.com/tailscale/tailscale/blob/v1.106.7/cmd/tailscale/cli/netcheck.go#L124-L139); the installed client remained in `NoState`. The CLI can [measure latency by more than one transport](https://github.com/tailscale/tailscale/blob/v1.106.7/net/netcheck/netcheck.go). These results do not prove a relay session.

## E4 · First successful extension trial

An initial attempt to restart the active extension did not change its PID. It was stopped before adding the setting and is **not** counted as a test of the flag. In subsequent trials we checked for a new extension process, not just a Connected service.

After E5, a controlled restart with `TS_BIND_TO_INTERFACE_BY_ROUTE=true` produced an address, two peers, a fresh map, `Running`, `Online=true` and no warnings by seven seconds. Across 150 seconds the stream counter rose from 1 to 4, with one full map. An eligible peer answered directly over LAN. The DERP connection gauge ranged from 1 to 2, but the receive counter did not grow.

Our original test required evidence of actual relay data to retain the change. That condition was not met. After removing the setting and restarting, a later check found `NoState` and the same control-key error. The LAN path had not exercised the relay.

## E6 · A restart control and limited header capture

A plain restart without the setting produced a new process but no map in 40 seconds. Two early capture attempts failed at teardown. We discarded those traces; the first attempt's client status samples were still usable. The final run verified clean capture exits, matching record counts, zero kernel drops and no hit on the 2,000-record cap per file.

We sampled **ongoing retries** without the flag and **startup** with it, for about 41 seconds each. These are different windows; do not compare packet rates. The capture matched only unfragmented IPv4 without IP options, local interface addresses and TCP 443 or UDP 3478 involving eight current control or 93 DERP addresses. It was not process-specific. No peer probes were sent.

| Observation | A: retries | B: startup with setting |
|---|---|---|
| Extension | `NoState`, no map | `Running` by 8 s, one full map, two stream messages |
| Extension log | Control-key failure and route errors | No matching errors; home relay selected |
| Matching packets on physical interface | 0 | 0 |
| Matching packets inside AmneziaWG | 0 | 1,913 TCP 443 records, all to/from DERP-listed addresses |
| DERP connections / received relay data counter at end | 0 / 0 | 1 / 0 |

B contained 83 distinct TCP handshakes with 37 relay addresses, verified using SYN, SYN-ACK and ACK sequence numbers. No packets matched the selected control addresses or UDP 3478. This does **not** identify the control socket's path, establish a UDP block or demonstrate relayed peer data. Original IP lengths reached 1,380 bytes; no MTU change was tested. The filter cannot establish absence of leaks. No packet files are published.

After rollback, the service was Connected but the backend returned to `NoState`, with no map messages and the original errors. The sampled VPN routes were unchanged.

## E7 · Keep only after sustained coordination

For this trial the predeclared retention criterion was **coordination only**. A new process received a fresh map by seven seconds. Over 150 seconds all samples showed an active request, `Running`, `Online=true` and no health warnings. Stream messages rose from 1 to 4, then 5 in an independent check. The setting was retained; no persistent monitor was installed.

The resolver address set gained MagicDNS, with no removals or other additions. The MagicDNS route used a separate tunnel; a sampled ordinary IPv4 route still used AmneziaWG. A subsequent same-owner ping returned over LAN, with no DERP receive counter increase. A new off-LAN service connection, relayed peer data, roaming and DNS/IPv6 containment remain unverified.
