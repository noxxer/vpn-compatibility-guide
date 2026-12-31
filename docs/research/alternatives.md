# Alternatives: Tailscale next to a second VPN on macOS

[Compare features](landscape.md#features) · [Browse field reports](../compatibility.md) · [Contribute a case](../../CONTRIBUTING.md)

Checked 2026-12-30. Repository facts (license, last push, stars) come from the GitHub API that day; behaviour comes from each project's README, docs or source. **No third-party code was run**, so "claims" means exactly that.

## Verdict

The closest match by mechanism is **[tsunderlay](https://github.com/Nagato-Yuzuru/tsunderlay)**. It uses route-based binding to carry Tailscale through a full-tunnel VPN. By VPN brand, **[tailnet-awg-kit](https://github.com/Muryginds/tailnet-awg-kit)** looks closer, but it sends selected traffic outside the tunnel. Those are different privacy choices.

In [our AmneziaWG trials](../experiment-log.md) the two half-defaults pointed directly to the tunnel interface. The Tailscale setting alone restored coordination without a gateway route or another daemon. We did not test either third-party project. [Start with the symptoms](../triage.md) before choosing an approach.

## Direct solutions

| Project | Targets | Mechanism | Root | Rollback | Network change | Main limits | License / last push / stars |
|---|---|---|---|---|---|---|---|
| [tsunderlay](https://github.com/Nagato-Yuzuru/tsunderlay) v0.1.1 | Full-tunnel VPN with `0/1` + `128/1`; tested by its author with OpenVPN | Setting in the Tailscale app plus a host route to the VPN gateway; scoped control route for embedded clients | Daemon; `check` is read-only | Uninstall removes daemon and routes | Re-adds routes within about a second | States that a VPN with a PF kill switch is unsupported; IPv4 only; not notarized | MIT / 2026-12-26 / 5 |
| [TailBridge](https://github.com/domvox/tailbridge-macos) | Mullvad app | Same Tailscale setting, plus PF rules for the tailnet interface and a resolver file; transport goes through Mullvad | Helper | Disable action; lifecycle "not fully tested" | Removes its rules when they no longer match | Source only, tested on one Mac | Apache-2.0 / 2026-11-01 / 0 |
| [tailnet-awg-kit](https://github.com/Muryginds/tailnet-awg-kit) v1.4.0 | **AmneziaVPN / AmneziaWG**, Tailscale Standalone | Host routes to DERP IPv4 via the physical gateway; control and log ranges excluded in the VPN app; optional hosts entry | Daemon only; `verify` runs without sudo | Journal of owned routes, uninstall, dry-run | Watches two system files, plus every 5 min; repairs stale source addresses | Author reports relays work only with **Kill Switch off**; IPv4 relays only; tested on one macOS version | MIT / 2026-12-26 / 0 |
| [tailnet-keeper](https://github.com/andredezzy/tailnet-keeper) | Mullvad app (+ OrbStack) | Unscoped routes to control, logs and DERP, plus its own PF child anchor | LaunchDaemon | Transactional journal, verified restore | SystemConfiguration changes, plus every 5 min | macOS 26+; Mullvad-specific; exposes transport outside the VPN | MIT / 2026-09-17 / 1 |
| [mullscale](https://github.com/wiztek-llc/mullscale) v1.0.1 | Mullvad app | PF pass on Tailscale's `utun`; relaunches Tailscale so its transport goes **inside** Mullvad; resolver file | Firewall daemon | Uninstall command | Watcher | Mostly relayed peers; needs Mullvad's default DNS | MIT / 2026-12-15 / 5 |
| [mullvad-tailscale-macos](https://github.com/tobomobo/mullvad-tailscale-macos) | Mullvad app with lockdown mode | Narrow PF exception on the current Tailscale `utun` | Yes | Not checked | Watcher | Mullvad only; default DNS required | Unlicense / 2026-09-11 / 16 |
| [vpn-dns-doctor](https://github.com/swissgrammie/vpn-dns-doctor) v0.1.0 | NordVPN | **Diagnoses first**, four verdicts; then one host route and a PF exception | Helper; full firewall check needs sudo | Snapshot and undo | Helper reapplies on reconnect | Built around one DNS case; no commits since its release day | MIT / 2026-10-08 / 0 |
| [vpnlane](https://github.com/nyashkn/vpnlane) v0.5.0 | NordVPN, replacing its app | Own WireGuard tunnel with tailnet bypass routes | Helper | `down` | `watch` must be running | Pre-alpha by its own label; no IPv6 tunnel | MIT / 2026-10-31 / 0 |
| [tailscale-route-fix](https://github.com/Argona7/tailscale-route-fix) | Happ, AmneziaVPN, Outline, OpenVPN | Static host route per peer; **turns IPv6 off** on physical services | Daemon | Uninstaller | Route events, plus every 60 s | Addresses peer routes, not DERP or control capture; broad IPv6 side effect | MIT / 2026-05-15 / 2 |
| [tailroute-cli](https://github.com/shrwnsan/tailroute-cli) ([site](https://tailroute.app/)) | Any default-route VPN | Turns MagicDNS off, offers a local SOCKS5 proxy | Daemon | Uninstall restores MagicDNS | Route watcher, plus 60 s check | Alpha; site reports direct peer traffic blocked with Mullvad and NordVPN; no IPv6 | Apache-2.0 CLI, proprietary menu app / 2026-12-30 / 0 |

Also seen, not examined in depth: [tailscale-mullvad-macos](https://github.com/RKursatV/tailscale-mullvad-macos) (MIT), [Iguanamous](https://github.com/nicholaspsmith/Iguanamous) (MPL-2.0).

## Different approach

| Approach | Example | Trade-off |
|---|---|---|
| Replace both clients | [JosTheDude/tailguard](https://github.com/JosTheDude/tailguard) v0.4.0 (MIT, 113 stars, created 2026-12-26): one app for WireGuard, Tailscale and corporate VPNs. [unbraid](https://github.com/Quiet-Crafts/unbraid-mac) (GPL-3.0, 59 stars): per-app exits, built on sing-box | Avoids the conflict by design, but you quit the official Tailscale app and hand over VPN profiles. tailguard is Apple silicon only and not notarized. We found no AmneziaWG claim in either README section we read |
| General split tunnelling | [VPN Bypass](https://github.com/GeiserX/VPN-Bypass) v6.7.6 (GPL-3.0, 145 stars) | Mature route engine; leaves Tailscale's own range alone and warns when a kill switch defeats routes. Not a Tailscale transport diagnosis |
| Status only | [vpnglance](https://github.com/asadtariq96/vpnglance) (MIT) | Detects AmneziaWG and IPv6 leaks from the menu bar; does not test Tailscale coordination or relays |
| Obfuscate Tailscale itself | [tailscale-awg-installer](https://github.com/LiuTangLei/tailscale-awg-installer) (BSD-3-Clause, 301 stars) | Unofficial Tailscale fork. Solves blocking, not coexistence with a second VPN |
| Userspace Tailscale | [Official docs](https://tailscale.com/docs/concepts/userspace-networking), [corporate VPN write-up](https://github.com/ziqiangyzq-cyber/tailscale-vpn-coexistence) | No kernel interface, but applications need a SOCKS5 or HTTP proxy |
| Exit node or gateway elsewhere | [tailscale-vpn-gateway](https://github.com/ryanlim/tailscale-vpn-gateway) (GPL-3.0, 86 stars); [Mullvad exit nodes](https://tailscale.com/docs/features/exit-nodes/mullvad-exit-nodes) | One VPN on the Mac, so no local conflict; needs another machine or a paid add-on |

Homebrew: the public formula and cask indexes contained no coexistence tool matching "Tailscale" or "split tunnel". Some projects above use their own taps.

## What vendors say

- **Tailscale** [does not support](https://tailscale.com/docs/reference/interoperability) smooth coexistence in general and lists Mullvad, WARP, Proton VPN, WireGuard and Clash-family apps among possible conflicts. The [other-VPNs FAQ](https://tailscale.com/docs/reference/faq/other-vpns) suggests userspace mode or split tunnelling. The [ports FAQ](https://tailscale.com/docs/reference/faq/firewall-ports) documents control and log ranges and warns that DERP servers change.
- **AmneziaVPN** documents [IPv4 address split tunnelling on macOS](https://docs.amnezia.org/documentation/instructions/vpn-split-tunneling/), not per-app.
- **Cloudflare WARP** supports [address and domain exclusions](https://developers.cloudflare.com/cloudflare-one/team-and-resources/devices/cloudflare-one-client/configure/route-traffic/split-tunnels/).
- We could not verify current macOS split-tunnelling options for Mullvad, Proton VPN or NordVPN from their documentation. Do not infer platform support from the third-party projects above.

## Mechanism evidence

1. Tailscale 1.106.7 normally [binds its sockets to the default physical interface](https://github.com/tailscale/tailscale/blob/v1.106.7/net/netns/netns_darwin.go) on macOS. A bound socket cannot use a VPN's `0/1` and `128/1` routes on another interface, while ordinary HTTPS can. This explains "the browser works, Tailscale does not".
2. A Tailscale contributor [confirmed the binding](https://github.com/tailscale/tailscale/issues/21198) in the network extension and named an unsupported node attribute that should disable it. A tester then reported no effect. It is a lead, not a fix.
3. The same pattern is reported with [OpenVPN](https://github.com/tailscale/tailscale/issues/21383) (`0/1` + `128/1`, `network is unreachable`, start order matters), [WARP](https://github.com/tailscale/tailscale/issues/5631), and [Mullvad](https://github.com/tailscale/tailscale/issues/21118). `tailnet-keeper` states the opposite about binding, so the behaviour may differ by version or variant. Test it, do not assume it.
4. Firewalls are a separate cause. [NordVPN](https://github.com/tailscale/tailscale/issues/21248) was reported to drop new TCP connections with intact routes, and [Tailscale's own route can disappear](https://github.com/tailscale/tailscale/issues/21898) after a link change.

### AmneziaVPN 5.1.1.10, from source

- In "all except listed" mode, listed addresses become [excluded addresses](https://github.com/amnezia-vpn/amnezia-client/blob/5.1.1.10/client/mozilla/localsocketcontroller.cpp#L238-L247). The daemon gives each a [route through the physical gateway](https://github.com/amnezia-vpn/amnezia-client/blob/5.1.1.10/client/daemon/daemon.cpp#L134-L137) **and** adds it to the [Kill Switch allow table](https://github.com/amnezia-vpn/amnezia-client/blob/5.1.1.10/client/platforms/macos/daemon/wireguardutilsmacos.cpp#L186-L193).
- A route added by an outside tool is not in that table. That fits `tailnet-awg-kit`'s report that relays fail with Kill Switch on. **Inference to test:** listing the relays in AmneziaVPN itself may work with Kill Switch on.
- "Default server does not support split tunneling" is a [local text check](https://github.com/amnezia-vpn/amnezia-client/blob/5.1.1.10/client/ui/controllers/serversUiController.cpp#L230-L238) of `AllowedIPs`, not a server capability. A [missing space](https://github.com/amnezia-vpn/amnezia-client/issues/2206) can trigger it.
- Caution: [#3314](https://github.com/amnezia-vpn/amnezia-client/issues/3314) (open) reports exclusions ignored for AmneziaWG on macOS in 5.0.3.0. That report used the opposite, "only listed" mode.

## Search limits

Reddit was not accessible to our tools, so no Reddit claim is made here. Hacker News search returned one relevant item, the [mullscale launch](https://news.ycombinator.com/item?id=50844934) (1 point). GitHub search is not exhaustive, and several projects are weeks old.
