# Tailscale + AmneziaWG on macOS: Connected but no network map

[Compatibility index](../../docs/compatibility.md) · [Full experiment log](../../docs/experiment-log.md)

**Finding:** When `NoState` persists and Tailscale cannot fetch the control key, check whether both IPv4 half-defaults point directly to the second VPN. On one Mac, selecting the interface by destination route restored coordination. A plain restart didn't.

## Setup

- Observed: 2026-12-30 to 2026-12-31. Evidence: Observed. Outcome: partial.
- macOS 15.7.7, Apple silicon. Tailscale Standalone 1.106.7, AmneziaVPN 5.1.1 (10) using AmneziaWG.
- Tailscale for private devices, no exit node. AmneziaWG for internet access. The active Kill Switch state was not established.
- AmneziaWG was already connected when Tailscale started. The physical default remained. Both `0/1` and `128.0/1` pointed directly to the same VPN interface.

## Symptom and first check

macOS reported `Connected`. The [backend and map checks](../../docs/triage.md#check-the-backend) showed `NoState`, no local address and repeated `fetch control key` errors. A working client should eventually receive its first map. Here both the full-map and stream-message counters stayed at zero. Ordinary HTTPS to the control server worked.

An earlier failure looked different: Tailscale was already running and a nearby peer still answered, but the client had lost sync. Preserve that connection if you need it. A restart can leave you without a map.

## What changed

| Condition | Observation | Duration or repetitions |
|---|---|---|
| Default binding, plain restart | No map | 40 seconds |
| `TS_BIND_TO_INTERFACE_BY_ROUTE=true` in the Standalone extension, new process | Fresh map, `Running`, `Online=true` | 7, 8 and 7 seconds to first observed map in three trials |
| Setting removed, new process | `NoState` returned | Both reversals |

In the final trial a full map arrived and the message counter rose from 1 to 4 over 150 seconds. The setting was retained for coordination only. The [change and rollback guide](../../docs/standalone-trial.md) explains the interruption risk. No MTU, firewall or VPN exclusion changes were needed for this result.

## Interpretation and limits

A test socket bound to the physical interface got `ENETUNREACH`; an unbound lookup succeeded. The reversals support an interface-selection conflict. The actual control socket was not traced, and the effect of server-side work was not isolated.

The capture showed TCP handshakes with relay addresses inside the VPN, not relayed peer data. The peer replied directly over LAN. MagicDNS appeared, but DNS and IPv6 containment, a new off-LAN service connection and roaming were not verified. A result on another build or route layout needs its own report.

## References

- [Tailscale 1.106.7: Darwin interface selection](https://github.com/tailscale/tailscale/blob/v1.106.7/net/netns/netns_darwin.go#L112-L115)
- [AmneziaVPN: split tunneling by platform](https://docs.amnezia.org/documentation/instructions/vpn-split-tunneling/)
- [What the captures measured and what they missed](../../docs/experiment-log.md#e6--a-restart-control-and-limited-header-capture)
