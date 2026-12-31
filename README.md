# VPN Compatibility Guide

[Русская версия](README.ru.md) · [Tested configurations](docs/compatibility.md) · [Contribute a case](#contribute-a-case)

## Using Tailscale with another VPN on macOS

You can use Tailscale to reach a home server and a second VPN to browse the web. Tailscale itself also needs internet access. It contacts a coordination server to fetch a network map: a list of devices, their addresses and other connection details.

When the second VPN changes the routes on your Mac, websites may still load even if Tailscale loses contact with the server. macOS can show `Connected` while Tailscale reports `Out of sync`. Local devices may still respond at addresses from the old map.

**If you rely on Tailscale to reach this Mac, restarting it could lock you out.** [Check sync first](#check-sync-without-sudo). If the device list is empty after startup, [check the client state](docs/triage.md#check-the-backend).

## How two VPNs share traffic

Start with where you want ordinary web traffic to go. That determines which routes you should expect on the Mac.

| Goal | VPN setup | Possible conflict |
|---|---|---|
| Reach your devices through Tailscale and browse through another VPN | No Tailscale exit node. The second VPN handles internet traffic. | Tailscale may still list devices but lose access to its coordination server or DERP relays. |
| Use each VPN for specific networks | Each tunnel handles selected addresses or subnets. Other traffic follows the usual route. | Both VPNs may claim the same address range or handle DNS for the same domain. |
| Browse through another device on your Tailscale network | You select a Tailscale [exit node](https://tailscale.com/docs/features/exit-nodes). | If the second VPN also takes over internet traffic, both clients try to route the same connections. [The usual split-tunnel workaround doesn't apply](https://tailscale.com/docs/reference/faq/other-vpns). |

A home server's Tailscale IPv4 address is in `100.64.0.0/10`. The coordination server and DERP relays use public addresses. **Excluding `100.64.0.0/10` from the second VPN doesn't change the route to those public servers.**

### Where to find Tailscale server addresses

- [Coordination, login and logging servers: names, address ranges and ports](https://tailscale.com/docs/reference/faq/firewall-ports). Start here for `fetch control key` errors.
- [Live list of default public DERP relays (JSON)](https://controlplane.tailscale.com/derpmap/default). Under `Regions`, pick a region and look in `Nodes` for `HostName`, `IPv4` and `IPv6`. [Your tailnet’s relay map](https://tailscale.com/docs/reference/derp-servers) may differ.

Addresses change. Opening the DERP map in a browser only checks whether the browser can download the list, not whether the Tailscale client can use the relays.

## How VPN clients differ

| Client or mode | How it routes traffic | What to check on the Mac |
|---|---|---|
| [AmneziaVPN with AmneziaWG](https://docs.amnezia.org/documentation/instructions/vpn-split-tunneling/) | On the test Mac, `0/1` and `128.0/1` directed IPv4 traffic into the VPN while the physical default route remained. | Do both routes point to the same tunnel? Amnezia documents IPv4 address exclusions on macOS, not per-app exclusions. |
| [OpenVPN with `redirect-gateway def1`](https://openvpn.net/community-docs/community-articles/openvpn-2-6-manual/) | `def1` also splits IPv4 into two halves and preserves the original default route. | Do the routes point directly to the tunnel or through a gateway? The same prefixes don't guarantee the same fix. |
| [WireGuard](https://www.wireguard.com/#cryptokey-routing) | Once a packet enters the tunnel, `AllowedIPs` determines which WireGuard peer gets it. | Check which routes the client installed in macOS. The protocol name alone won't tell you. |
| [Cloudflare One Client (WARP)](https://developers.cloudflare.com/cloudflare-one/team-and-resources/devices/cloudflare-one-client/configure/route-traffic/split-tunnels/) | Include mode tunnels selected IPs and domains. Exclude mode tunnels everything except those selected. DNS follows separate policies. | If a connection works by IP but not by name, check which resolver handles the name. |
| Mullvad and NordVPN | The authors of [TailBridge](https://github.com/domvox/tailbridge-macos) for Mullvad and [vpn-dns-doctor](https://github.com/swissgrammie/vpn-dns-doctor) for NordVPN describe different packet filter and DNS conflicts. | Check access by IP, by name and to the coordination server separately. These are project reports, not claims about every version of either VPN. |

Only Tailscale Standalone with AmneziaWG was tested here, on one Mac. [Versions and scope](docs/compatibility.md).

## When Tailscale stops working with another VPN

| Symptom | First check |
|---|---|
| `Running` and `Out of sync`, but a local device answers | [Check for new messages from the server](docs/triage.md#check-the-map-stream). An old map may be enough for the local connection. |
| `NoState` persists after startup, the Mac has no Tailscale address, and `fetch control key` keeps appearing | [Check whether the client got its first map](docs/triage.md#check-the-backend). Unreachable fallback servers can also cause `no DNS fallback candidates`. |
| Websites load, but the extension logs `network is unreachable` or `no route to host` | [Compare routes](docs/triage.md#check-interface-selection). The browser and the Tailscale extension may use different interfaces. |
| `netcheck` reports `UDP=false` or no region latencies | [Check a device on another network](docs/triage.md#if-coordination-works). A DERP relay can carry traffic over TCP if a direct connection fails. |
| A service works by IP address but not by name | [Check MagicDNS](docs/triage.md#if-coordination-works). Compare two new connections to the same service. |

## Check sync without `sudo`

For Tailscale Standalone, run these commands twice in Terminal, about a minute apart. Compare the counters only if the extension's process ID (`PID`) stays the same.

```sh
/bin/ps -axo pid=,comm= | awk '/\/io\.tailscale\.ipn\.macsys\.network-extension$/ {print "PID:", $1}'
/Applications/Tailscale.app/Contents/MacOS/Tailscale debug metrics |
  grep -E '^controlclient_map_(requests_active|response_map|response_message) '
```

In [one trial](docs/experiment-log.md), `response_message` rose from 1 to 4 over 150 seconds. Both `requests_active` and `response_map` stayed at 1. The client received a full network map and kept getting messages from the server. The server doesn't need to resend the entire map with every keepalive.

If the count hasn't changed after a minute, extend the observation to 150 seconds in total. A missing line means the value is unknown. [Check client state and routes without restarting](docs/triage.md).

## What worked with AmneziaWG

On a Mac running macOS 15.7.7, Tailscale Standalone 1.106.7 and AmneziaVPN 5.1.1 (10), ordinary HTTPS worked through the VPN. When a test socket was bound to the physical interface, macOS returned `ENETUNREACH` in all three attempts.

With `TS_BIND_TO_INTERFACE_BY_ROUTE=true`, Tailscale [chooses an interface based on the route to each server](https://github.com/tailscale/tailscale/blob/v1.106.7/net/netns/netns_darwin.go#L112-L115). The setting went into the network extension's environment file. Setting it only in Terminal affects the command you launch there, leaving the running extension unchanged.

| Test on the same Mac | Result |
|---|---|
| Restart without the setting | Still `NoState` after 40 seconds |
| Three starts with the setting | A fresh map arrived after 7, 8 and 7 seconds, respectively |
| Two reversals with a restart | `NoState` returned both times |

[When to use the setting, how to verify it and how to undo it](docs/standalone-trial.md). The App Store and Homebrew builds were not tested.

Sync recovered without MTU changes, manual routes or VPN exclusions. The device tested answered directly over the LAN. The trials didn't establish whether peer data crossed a relay, whether a service on another network was reachable or whether connections survived a Wi-Fi change. DNS and IPv6 leaks remain untested.

## Choosing a fix

If sync works and you can reach a service only by IP, start with DNS. If the device's Tailscale IP also fails, check whether the second VPN has taken over the route to that address. Neither symptom alone calls for changing how Tailscale connects to its coordination server.

If Tailscale can't reach its own servers, decide whether those connections may go outside the second VPN. A direct connection can expose your network's public IP address to destination servers. In a [test with 11 scoped host routes](docs/experiment-log.md#e1--fixing-the-route-lookup-was-insufficient), `ENETUNREACH` changed to a timeout. The routes didn't restore connectivity.

## How existing projects solve the problem

Tools for the same VPN can make opposite routing decisions. For example, `mullscale` keeps Tailscale connections inside Mullvad, while `tailnet-keeper` sends selected connections outside it. This comparison reflects project documentation and source as of December 30, 2026. The third-party tools were not run.

| Project | Setup | What it changes | Trade-off or limit |
|---|---|---|---|
| [tsunderlay](https://github.com/Nagato-Yuzuru/tsunderlay) | Two `/1` routes, including OpenVPN | Selects the interface by route and adds a VPN gateway route in the OpenVPN example | The app path stays inside the VPN. The author does not support PF-based kill switches. |
| [tailnet-awg-kit](https://github.com/Muryginds/tailnet-awg-kit) | AmneziaWG | Routes DERP over the physical gateway and uses exclusions in AmneziaVPN | Selected traffic leaves the VPN. The author reports that relays failed with Kill Switch on. |
| [TailBridge](https://github.com/domvox/tailbridge-macos) | Mullvad | Combines route-based binding, macOS packet filter (PF) rules and DNS configuration | Keeps traffic inside Mullvad. The author tested one Mac. |
| [mullscale](https://github.com/wiztek-llc/mullscale) | Mullvad | Restarts Tailscale and configures PF and DNS for the tailnet | Assumes Mullvad's default DNS. |
| [tailnet-keeper](https://github.com/andredezzy/tailnet-keeper) | Mullvad | Adds direct routes to control and DERP servers and modifies PF | These connections bypass the VPN. |
| [mullvad-tailscale-macos](https://github.com/tobomobo/mullvad-tailscale-macos) | Mullvad Lockdown mode | Adds a narrow PF exception for the Tailscale interface | Does not address outbound interface selection separately. |
| [vpn-dns-doctor](https://github.com/swissgrammie/vpn-dns-doctor) | NordVPN and MagicDNS | Checks DNS and can add a host route and a PF exception | Targets name resolution, not a missing network map. |
| [vpnlane](https://github.com/nyashkn/vpnlane) | NordVPN | Replaces the NordVPN app with a WireGuard tunnel and separate tailnet routes | Changes the VPN client. No IPv6 tunnel. |
| [tailscale-route-fix](https://github.com/Argona7/tailscale-route-fix) | Happ, AmneziaVPN, Outline, OpenVPN | Adds routes to individual peers | Disables IPv6 on physical interfaces. Peer routes are not DERP routes. |
| [tailroute-cli](https://github.com/shrwnsan/tailroute-cli) | VPNs that take over the default route | Disables MagicDNS and offers a local SOCKS5 proxy | Each application must use the proxy. |
| [VPN Bypass](https://github.com/GeiserX/VPN-Bypass) | Multiple VPNs | Routes selected destinations outside the VPN | Does not diagnose Tailscale coordination. |

[Feature matrix: privileges, kill switches, network changes and diagnostics](docs/research/landscape.md#features) · [Seven approaches](docs/research/landscape.md) · [Versions, licenses and rollback options](docs/research/alternatives.md)

## Contribute a case

If you figured out why two VPNs interfere, [send a pull request](CONTRIBUTING.md). A workaround that failed or became unnecessary after an update is worth documenting too. You don't need to repeat a disruptive experiment to contribute.

Copy the [case template](cases/TEMPLATE.md) and see the [AmneziaWG example](cases/macos/tailscale-amneziawg-route-binding.md). Describe the symptom, how you checked it, what changed and the outcome. Link the case from the [compatibility table](docs/compatibility.md). If you only have an observation, open an issue using **Compatibility report**. [What to keep private](SECURITY.md).

[What to send support](docs/triage.md#handoff-for-a-person-or-an-agent) · [Agent instructions](AGENTS.md) · [Synthetic test cases](tests/fixtures/scenarios.json)
