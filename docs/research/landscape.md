# Seven approaches to running Tailscale with another VPN

Checked 2026-12-30 from READMEs, docs and selected source. No third-party code was run. Links, licenses and activity for most projects are in [alternatives](alternatives.md).

## Seven ideas for the same problem

| Idea | Used by | What is good | What it costs |
|---|---|---|---|
| **1. Tailscale through the VPN**: bind its sockets by route | [tsunderlay](https://github.com/Nagato-Yuzuru/tsunderlay), [TailBridge](https://github.com/domvox/tailbridge-macos) | Targets the VPN path without adding physical bypasses | Internal setting; verify filter compatibility and actual traffic paths separately |
| **2. Restart Tailscale after the VPN connects** | [mullscale](https://github.com/wiztek-llc/mullscale), [tailscale-mullvad-macos](https://github.com/RKursatV/tailscale-mullvad-macos) | No hidden setting | Relies on the VPN replacing the default route. With `0/1` + `128/1` the default stays physical, so it may not help |
| **3. Tailscale around the VPN**: routes via the physical gateway | [tailnet-keeper](https://github.com/andredezzy/tailnet-keeper), [tailnet-awg-kit](https://github.com/Muryginds/tailnet-awg-kit) | Direct relay access | Exposes the network address; about 90 changing relays to track; Kill Switch must allow it. Failed in [our trial](../experiment-log.md) |
| **4. Open the firewall for the tailnet interface** | mullscale, TailBridge, tailnet-keeper, [mullvad-tailscale-macos](https://github.com/tobomobo/mullvad-tailscale-macos), [vpn-dns-doctor](https://github.com/swissgrammie/vpn-dns-doctor) | Needed when the Kill Switch drops tailnet packets | Root and firewall rules. An AmneziaVPN 5.1.1 rule template lists `utun0`–`utun30`; active rules were not verified |
| **5. Repair names** | mullscale and TailBridge (resolver file), [tailroute](https://github.com/shrwnsan/tailroute-cli) (turns MagicDNS off), vpn-dns-doctor (one host route) | Fixes a separate, common failure | Easy to damage a VPN's own DNS |
| **6. Avoid the system tunnel**: userspace Tailscale and a proxy | tailroute, [corporate VPN write-up](https://github.com/ziqiangyzq-cyber/tailscale-vpn-coexistence) | Works where packets are blocked | Each application must use the proxy |
| **7. One client instead of two** | [tailguard](https://github.com/JosTheDude/tailguard), [unbraid](https://github.com/Quiet-Crafts/unbraid-mac), [vpn-hub](https://github.com/huzibo-yyds/vpn-hub) | Removes the conflict by design | Replaces official apps; you hand over profiles and trust |

Ideas 1, 4 and 5 fix different layers and are often combined. That is why a single "repair" button misleads.

## Features

`yes` and `no` are stated by the project; `?` means we did not find it, not that it is absent.

| | tsunderlay | TailBridge | tailnet-awg-kit | tailnet-keeper | mullscale | vpn-dns-doctor | tailroute | VPN Bypass |
|---|---|---|---|---|---|---|---|---|
| VPN focus | `0/1` tunnels | Mullvad | AmneziaVPN | Mullvad | Mullvad | NordVPN | any default-route | many |
| Check without root | yes | ? | yes | no, sudo | ? | partly | status | ? |
| Shows planned change first | yes | documented | dry-run | ? | ? | yes | ? | ? |
| Works with Kill Switch on | no | designed for it | no | designed for it | designed for it | yes, for its case | proxy only | warns |
| Traffic stays in the VPN | app: yes | yes | no | no | yes | n/a | proxy | user's choice |
| Reacts to network change | about 1 s | removes its rules on mismatch | events + 5 min | events + 5 min | watcher | on reconnect | events + 60 s | yes |
| Checks more than one layer | routes, control names | several | several, by VPN | several | live end-to-end | DNS, routes, firewall | routing, DNS | routes |
| Reports lost sync separately from a working peer | ? | ? | ? | ? | ? | ? | ? | ? |
| Menu bar | no | app | no | no | no | yes | yes, proprietary | yes |

We did not find an explicit distinction between a working peer and lost synchronization in the reviewed materials. A question mark is not evidence that a feature is missing.

## Ideas worth learning from

- **tsunderlay:** pure plan from observed facts; conflicting routes are reported, never deleted; each workaround states which upstream fix retires it.
- **vpn-dns-doctor:** verdicts include "no action" and "change a setting yourself"; never replace a DNS server that does a job.
- **TailBridge:** if reality no longer matches, remove the exception and never re-enable it by itself; "not verified" is written openly.
- **tailnet-awg-kit:** detects routes that look right but keep an old source address after DHCP.
- **tailnet-keeper:** failed inspection is never read as absence.
- **mullscale:** one command ends with live tests, not with "installed".

## Is a library justified?

**Not now.** A library needs other programs that would import it. We know of none.

| Building block | Already available |
|---|---|
| Route table and events | Go [`x/net/route`](https://pkg.go.dev/golang.org/x/net/route) |
| Tailscale state | [Go client package](https://pkg.go.dev/tailscale.com/client/local) and CLI JSON |
| Repair for `0/1` tunnels | tsunderlay |
| Layered verdict: sync, relays, peer path, DNS, service, roaming risk | **Nothing reusable found** |

The useful part of the last row can be shared as [diagnostic questions](../triage.md) and [synthetic examples](../../tests/fixtures/scenarios.json) without requiring a new tool. A library would need independent consumers and cases from at least two VPN families. If the [upstream binding issue](https://github.com/tailscale/tailscale/issues/16652) is resolved, recheck affected versions before recommending the workaround.
