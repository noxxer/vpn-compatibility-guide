# Bind Tailscale by destination route

[Diagnose first](triage.md) · [Results and limitations](experiment-log.md) · [Back to the guide](../README.md)

**Scope:** personal Mac, Tailscale **Standalone 1.106.7**, AmneziaWG. This is an internal setting, not a supported compatibility switch. We tested the setting with a controlled extension restart. The manual steps below explain how to reproduce the change without installing a helper; they are not an automated rollback system.

## Is this the same problem?

Proceed only if **all** of these match:

- The Standalone service is connected, but the backend repeatedly reports `NoState`, no local address and `fetch control key` errors. No map has arrived since launch.
- Both unscoped IPv4 half-defaults (`0/1` and `128.0/1`) point directly at the same second-VPN interface. The physical default remains. [Check without root](triage.md).
- The network is yours to change. You have local access, permission to restart Tailscale, a safe window and an independent way back in.

**Stop** if the client is healthy, a working SSH or remote session depends on it, the device is managed, the build differs, or the file below already exists. With a stale map, a restart can remove your last working LAN connection. Do not change firewall, DNS, MTU, Kill Switch or VPN exclusions to make this test pass.

## Why a terminal export is not enough

The Standalone extension and the `netcheck` command are different processes. This optional comparison contacts Tailscale infrastructure and can display public IPs. Keep its output private.

```sh
TS=/Applications/Tailscale.app/Contents/MacOS/Tailscale
env -u TS_BIND_TO_INTERFACE_BY_ROUTE "$TS" netcheck
TS_BIND_TO_INTERFACE_BY_ROUTE=true "$TS" netcheck
```

In our case the second process measured 27 regions instead of zero. It did **not** restore the extension. A difference is a clue, not a prerequisite or a relay test.

## Enable on Standalone

1. Record the [extension PID and map counters](triage.md#check-the-map-stream) locally. Keep the second VPN connected. Disconnect **only Tailscale** in its app for the maintenance window.
2. The [Standalone environment file](https://github.com/tailscale/tailscale/blob/v1.106.7/envknob/envknob.go) is shown below. In Terminal, the following macOS commands create it **only if absent** in the existing directory. The one-line file persists across launches. Review the command first. If it reports an error, stop; do not overwrite or read an existing configuration.

```sh
file=/private/var/root/Library/Containers/io.tailscale.ipn.macsys.network-extension/Data/tailscaled-env.txt
sudo /bin/sh -c '
  set -euC
  umask 077
  if [ -e "$1" ] || [ -L "$1" ]; then
    printf "%s\n" "File already exists; no change." >&2
    exit 1
  fi
  printf "%s\n" "TS_BIND_TO_INTERFACE_BY_ROUTE=true" > "$1"
  /usr/bin/stat -f "Created file ID: %d:%i" "$1"
' sh "$file"
```

3. Save the file ID **locally** for rollback. Reconnect Tailscale from the app. Repeat the PID check. A menu toggle alone may reuse the old process. If the PID did not change, the result is inconclusive. Do not force-kill the extension or restart the whole machine to complete the test. Undo the file change if you cannot arrange a clean restart.

The App Store and Homebrew builds use different paths and lifecycles. Do not copy this command to them.

## Verify

Use the [read-only checks](triage.md) on the **new** process. Allow time for startup, then sample over at least 150 seconds:

- `Running`, `Online=true`, a local Tailscale address, no continuing bootstrap errors.
- At least one full map, an active request and an increasing `controlclient_map_response_message` counter within the same process. Keepalives count as messages.
- The second VPN's routes still match your baseline. Check DNS and IPv6 separately. Tailscale may add MagicDNS when it reconnects.

Test a new connection to your own off-LAN device and service separately. `netcheck`, a successful LAN ping or a DERP connection count is not evidence that peer data traversed a relay. If recovery fails or network policy changes unexpectedly, undo the change.

## Undo

Only for a file **you created with the manual procedure above**. Do not use this on a pre-existing, managed or tool-owned file. In a safe maintenance window, disconnect only Tailscale. Set `created_id` to the exact file ID you recorded. This check refuses a changed identity, extra hard links, a symlink or contents other than the one expected line. Do not remove the file if any check fails.

```sh
file=/private/var/root/Library/Containers/io.tailscale.ipn.macsys.network-extension/Data/tailscaled-env.txt
created_id='REPLACE_WITH_RECORDED_FILE_ID'
sudo /bin/sh -c '
  set -eu
  [ -f "$1" ] && [ ! -L "$1" ] &&
    [ "$(/usr/bin/stat -f "%d:%i:%l:%u" "$1")" = "$2:1:0" ] &&
    printf "%s\n" "TS_BIND_TO_INTERFACE_BY_ROUTE=true" | /usr/bin/cmp -s - "$1" || {
      printf "%s\n" "Ownership or content mismatch; no change." >&2
      exit 1
    }
  /bin/rm -i "$1"
' sh "$file" "$created_id"
```

Confirm removal only for that file. Reconnect Tailscale and verify the PID changed again. If it did not, the running process may still use the old setting. A successful rollback restores the original configuration, not necessarily a working connection: the original failure returned twice in our tests.
