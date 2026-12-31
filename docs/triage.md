# Check Tailscale on macOS without restarting it

Start by checking whether the Mac has a Tailscale address. Then check whether the coordination server is still sending updates. A device on the same LAN may still answer even if the server is unreachable. Restarting Tailscale could cut off that connection.

The three commands below read local state. They use Tailscale Standalone and Python 3, with no `sudo` or packet capture. Keep raw output private. If a command fails or a field is missing, record the result as unknown.

[Guide](../README.md) · [Tested workaround](standalone-trial.md) · [Experiment log](experiment-log.md)

## Check the backend

Confirm the installed [macOS variant](https://tailscale.com/docs/concepts/macos-variants) first. If Tailscale is intentionally off, leave it off. This command prints selected fields, not device names, IPs or the full health text.

```sh
/Applications/Tailscale.app/Contents/MacOS/Tailscale status --json | python3 -I -c '
import json, sys
s = json.load(sys.stdin)
me = s.get("Self") or {}
health = str(s.get("Health") or []).lower()
print("backend:", s.get("BackendState"), "online:", me.get("Online"))
print("has address:", bool(me.get("TailscaleIPs")) if "TailscaleIPs" in me else "unknown")
print("health matches:", [x for x in ("fetch control key", "no dns fallback candidates", "not-in-map-poll", "out of sync") if x in health])'
```

- **`NoState`, no address, repeated `fetch control key` errors:** initial contact failed. A brief `NoState` during startup is not enough. Do not reuse old peer addresses. `no DNS fallback candidates` can mean the [fallback servers](https://github.com/tailscale/tailscale/blob/v1.106.7/net/dnsfallback/dnsfallback.go) were unreachable, not that the system resolver failed. Check the stream and route shape below.
- **`Running`, `Online=false`, an existing address:** check for a stale map. A LAN peer can still answer. Do not restart just to see what happens: that may discard the only working path.
- **`NeedsLogin`, `NeedsMachineAuth`, or no response from the app:** investigate the indicated local or authorization state first. This guide does not establish a routing fault there.

## Check the map stream

Run twice about a minute apart. If inconclusive, observe for at least 150 seconds. Compare only within the same extension process; if the PID changes or counters reset, start a new baseline. Do not publish the PID.

```sh
/bin/ps -axo pid=,comm= | awk '/\/io\.tailscale\.ipn\.macsys\.network-extension$/ {print "extension PID:", $1}'
/Applications/Tailscale.app/Contents/MacOS/Tailscale debug metrics |
  grep -E '^controlclient_map_(requests_active|response_map|response_message) '
```

| Observation | Interpretation | Next step |
|---|---|---|
| Repeated control-key errors, no active request, zero maps and messages since launch | Bootstrap failed | Check interface selection below |
| Previously received a map, now no active request, messages stalled and `Online=false` | Likely out of sync | Preserve working sessions; investigate the control path |
| Active request, at least one full map, messages increasing | Coordination is responding; keepalives count | Check the failing peer, name or service rather than changing the binding |
| Missing metrics, a single quiet sample or conflicting signals | Inconclusive | Record what is missing and recheck; do not apply a fix |

## Check interface selection

This prints interface names only, not gateways. Both half-defaults must be unscoped, up and point directly to the **same** VPN interface to match our case. An `utun` name alone does not identify a VPN.

```sh
/usr/sbin/netstat -rn -f inet | awk '
  ($1 == "default" || $1 == "0/1" || $1 == "128.0/1") && $3 ~ /U/ && $3 !~ /I/ {
    print $1, $4, ($2 == $4 ? "direct" : "via gateway")
  }'
```

In our case the physical `default` remained while `0/1` and `128.0/1` both pointed to the AmneziaWG tunnel. Ordinary HTTPS worked. The extension logged `network is unreachable` or `no route to host`. These observations together suggest an interface-selection conflict; a routing table alone cannot prove it.

If the failure and topology both match, review [the Standalone workaround and rollback](standalone-trial.md). Otherwise compare [other approaches](research/alternatives.md). Never infer permission to bypass a VPN, disable its protections or edit DNS.

## If coordination works

- **Only names fail:** compare a fresh connection by IP and by name to the same owner-approved service. Investigate MagicDNS separately.
- **Only a nearby device works:** choose a device you own on another network. With permission, run `tailscale ping` against its current Tailscale address. A reply marked `via DERP` shows that the ping used a relay. A direct reply leaves the relay path untested. Then open a new connection to the service you actually need. A ping alone cannot tell you whether that service is listening.
- **`UDP=false` or zero measured regions:** a relay over TCP may still work. A relay TCP handshake is not evidence that a peer packet traversed it. A separate CLI process may even [fetch its own public relay map](https://github.com/tailscale/tailscale/blob/v1.106.7/cmd/tailscale/cli/netcheck.go#L124-L139).

## Handoff for a person or an agent

Report facts before recommendations. A diagnosis is not authorization to act. Ask separately before any restart, capture, privileged change or transfer of diagnostic data. Use this compact format; leave untested fields explicit.

```text
Platform / versions / client variant:
Symptom and startup order:
Backend / has address / control-key error:
Same process? Duration / active request / full maps / message delta:
Route shape: physical default? both halves on same VPN?
Peer path / off-LAN service / DNS / IPv6 / roaming: not tested
Most likely failing layer / evidence against it:
Next safe check / what would change the diagnosis:
```
