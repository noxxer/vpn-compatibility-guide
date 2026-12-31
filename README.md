# Tailscale VPN Playbook

[Русская версия](README.ru.md) · [Diagnose](docs/triage.md) · [Workaround](docs/standalone-trial.md) · [Compare solutions](docs/research/alternatives.md) · [Evidence](docs/experiment-log.md)

**macOS says Connected. Your browser works. A nearby Tailscale device even answers. Is your network map still updating?**

In our case it wasn't. We also saw a different failure after a cold start: Tailscale couldn't fetch the control server's public key and had no map at all. The two failures need different first steps.

This is an independent field guide for running Tailscale alongside a second VPN on macOS. No installer, background service or repository checkout required.

## Start with the symptom

| What you see | Check first | What it does *not* tell you |
|---|---|---|
| `Connected` but `NoState`, no address, `fetch control key` | [Did initial contact fail?](docs/triage.md#check-the-backend) | That you need to log in again or replace DNS |
| `Running` but `Out of sync`, even though a LAN ping works | [Is the map stream alive?](docs/triage.md#check-the-map-stream) | That a new connection will work after changing networks |
| HTTPS works but the extension logs `network is unreachable` | [Which interface can each process use?](docs/triage.md#check-interface-selection) | That the VPN server is blocking Tailscale |
| `UDP=false`, no measured DERP regions, or only names fail | [Separate relay, peer, service and DNS tests](docs/triage.md#if-coordination-works) | That all relays are down |

## What worked with AmneziaWG

On **one Mac** with macOS 15.7.7, Tailscale Standalone 1.106.7 and AmneziaVPN 5.1.1 (10), AmneziaWG handled both halves of IPv4 while the default route still pointed to the physical interface. Ordinary traffic could use the VPN, but a socket restricted to the physical interface could fail locally.

The internal setting `TS_BIND_TO_INTERFACE_BY_ROUTE=true` tells Tailscale to [look up the route to the destination](https://github.com/tailscale/tailscale/blob/v1.106.7/net/netns/netns_darwin.go#L112-L115). We applied it to the **Standalone extension**, not just the shell. No extra daemon, host routes, MTU changes or VPN exclusions were needed for this workaround.

| Test | Result on this setup |
|---|---|
| Restart Tailscale without the setting | Still `NoState` after 40 seconds |
| Restart with the setting, three trials | Fresh network map observed after **7, 8 and 7 seconds** |
| Remove the setting and restart, twice | `NoState` returned both times |

**Restored: coordination.** Not established: peer data over a relay, a new off-LAN service connection, DNS/IPv6 containment or roaming. This is not a general compatibility claim. If a local peer still works, a restart can cost you that connection.

[Check whether the workaround fits, how to verify it and how to undo it →](docs/standalone-trial.md)

## Choose the right approach

Do you want Tailscale to travel **through** the VPN, or are you willing to send selected traffic **outside** it? Those are different privacy decisions, even if the symptoms look identical.

- [Seven approaches and their trade-offs](docs/research/landscape.md) · [Project comparison and upstream sources](docs/research/alternatives.md)
- [Compatibility and evidence levels](docs/compatibility.md) · [Experiments, failed attempts and limitations](docs/experiment-log.md)
- [Redacted support handoff](docs/triage.md#handoff-for-a-person-or-an-agent) · [Agent guidance](AGENTS.md) · [Synthetic cases](tests/fixtures/scenarios.json)

[Contribute a case or correction](CONTRIBUTING.md) · [Protect sensitive data](SECURITY.md)
