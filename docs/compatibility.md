# VPN compatibility index

[Home](../README.md) · [Case template](../cases/TEMPLATE.md) · [How to contribute](../CONTRIBUTING.md)

## Cases by platform and symptom

Each row links to a field report, not a general verdict about two products. **Evidence** describes who checked the claim. **Outcome** describes how much of the stated goal worked. An unsuccessful test can be strong evidence.

| Platform | Clients and symptom | Outcome | Evidence | Observed |
|---|---|---|---|---|
| macOS 15.7.7 | [Tailscale Standalone 1.106.7 + AmneziaWG: Connected but no network map](../cases/macos/tailscale-amneziawg-route-binding.md) | Partial: coordination restored, off-LAN service untested | Observed | 2026-12-31 |

## Scope of the Tailscale and AmneziaWG tests

Only one combination has first-hand evidence from the original investigation. A version match is not permission to change a machine.

| macOS / Tailscale | Other VPN | Coordination with route binding | Peer and service | Limits |
|---|---|---|---|---|
| 15.7.7 Apple silicon / Standalone 1.106.7 | AmneziaVPN 5.1.1 (10), AmneziaWG, direct IPv4 half-defaults | Observed in E4, E6 and E7; two reversals | One nearby peer answered directly; off-LAN service not tested | No exit node; active Kill Switch state not established; no roaming or leak audit |
| App Store or Homebrew | AmneziaWG | Not tested | Not tested | Different extension or daemon lifecycle; don't copy the Standalone path |
| Other versions or VPN families | Any | Not tested here | Not tested here | See [third-party reports](research/alternatives.md), not a support promise |

## What the evidence means

- **Observed:** measured directly, tied to a version, a scope and a test. A failed trial is evidence about that setup, not proof that an approach can never work.
- **Source:** behavior in linked source code. Packaged apps, active filters and other versions may differ.
- **Reported:** a vendor, project or contributor describes a result. We have not reproduced it.
- **Hypothesis:** an explanation with alternatives still open. The interface-binding explanation fits the route probes and reversals; the exact socket path was not instrumented.
- **Unknown / not tested:** missing or inconclusive evidence / no test attempted. Neither is a pass or a failure.

## Why the default route can mislead

A VPN can install two routes that together cover IPv4. For destinations without a more specific route, `0/1` covers the lower half and `128.0/1` the upper half. Each is more specific than the physical default (`/0`). A lookup constrained to the physical interface can have a different answer from an ordinary lookup.

```text
Same public destination, same Mac, different socket constraints

Ordinary lookup          -> more specific /1 -> VPN interface
Physical-interface bind  -> restricted lookup -> ENETUNREACH in our probe
Route-based selection    -> look up destination first -> coordination recovered
```

This explains why the browser test was a poor proxy. It does not show that every Tailscale connection used the VPN. Routes to private tailnet addresses and MagicDNS also do not decide how to reach public control or relay servers. See [the Darwin implementation](https://github.com/tailscale/tailscale/blob/v1.106.7/net/netns/netns_darwin.go) and [the other-VPNs FAQ](https://tailscale.com/docs/reference/faq/other-vpns).

## Synthetic examples

[The fixture set](../tests/fixtures/scenarios.json) is illustrative, not telemetry. `layers` contains stipulated observations, `raw` is an optional partial example, and `expected` is an interpretation for that scenario. Do not infer failed relays from empty latency measurements. `client: pass` means the local API answered; it does not imply successful authentication. `healthy` refers only to the tested paths, and `no_known_blocker` does not predict successful roaming. These examples do not implement a classifier.
