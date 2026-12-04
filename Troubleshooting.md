# Troubleshooting

This file covers the two-instance layout in the [setup guide](README.md). It assumes:

- stock Sunshine `v2026.914.233613` (or a close build) with `capture = kwin`;
- KDE Plasma/KWin 6.7.5 on Wayland;
- one physical instance ("Desktop") and one virtual instance ("Tablet");
- one stream open at a time.

It does not cover a patched Sunshine build, another capture backend, or a second compositor.

## Read the right evidence first

A successful start is not proof of the captured display. A connected client, a configured `Display Id`, and a stream that shows a desktop are three different facts.

For the secondary instance running in the foreground, the terminal output is the log. For the primary service:

```bash
systemctl --user list-unit-files --no-pager | grep -i sunshine
```

Copy the exact unit name from that list. Run the next block and enter that name when prompted:

```bash
IFS= read -r -p 'Sunshine unit: ' unit && [ -n "$unit" ] &&
  journalctl --user -u "$unit" -b --no-pager
```

For each connection, find the block from `CLIENT CONNECTED` to the first effective capture, then look for:

```text
[kwingrab] Screencasting output name
```

That line names the display the KWin backend actually captured. Treat it as authoritative.

Do not treat these as proof of the source:

- the `output_name` value in the configuration;
- the `Display Id` field in the web UI;
- a `[pipewire] Streaming display` label during encoder probes;
- the resolution shown by the client;
- the fact that the expected desktop is visible (both outputs can show the same session).

Encoder probes may iterate over several outputs. Do not attribute their changes to the connected client.

When sharing a log, include only the relevant block. Remove hostnames, addresses, usernames, PINs, tokens, and certificate material. `ps` arguments can contain a VNC password if someone passed `--password` to `krfb-virtualmonitor`; redact it.

## Quick symptom map

| Symptom | Most likely cause | Go to |
|---|---|---|
| Second instance exits with a bind error | Port family already in use, or wrong `port` | [Port collisions](#1-port-collisions) |
| Both cards show the same desktop | Second process is reading the primary profile, or both capture the same connector | [Same desktop on both cards](#2-both-cards-show-the-same-desktop) |
| Video appears on an unexpected display | `output_name` mismatch, output absent, or backend fallback | [Wrong display or fallback](#3-wrong-display-or-fallback) |
| Video is correct, touch lands on the other screen | Shared virtual HID identity between the two instances | [Touch on the wrong screen](#4-touch-on-the-wrong-screen) |
| Virtual output missing, or two outputs with the same name | `krfb-virtualmonitor` not running, or a stale instance | [Virtual output missing or duplicated](#5-virtual-output-missing-or-duplicated) |
| Nothing on port 5900 | Expected when `--password` is omitted | [VNC listener expectations](#6-vnc-listener-expectations) |
| Web UI unreachable on 48990 | Wrong port, local-only policy, firewall, certificate warning | [Secondary web UI](#7-secondary-web-ui-unreachable) |
| Resume fails after restarting the virtual monitor | Output was recreated; resume no longer matches | [Resume after recreation](#8-resume-fails-after-recreation) |
| Pairing prompt repeats or cards are indistinguishable | Separate identity per profile; duplicate names | [Pairing and host cards](#9-pairing-and-host-cards) |
| Apps list is empty | Malformed `apps.json` or missing root key | [App catalogue](#10-app-catalogue-problems) |

## 1. Port collisions

Sunshine's base port expands to a family. For base `48989`:

```text
TCP: 48984, 48989, 48990, 49010
UDP: 48998, 48999, 49000
```

Check all of them, plus the primary family and the VNC port:

```bash
for p in 47984 47989 47990 47998 47999 48000 48010 \
         48984 48989 48990 48998 48999 49000 49010 5900; do
  ss -H -lntu "sport = :$p" | sed "s/^/$p /"
done
```

No output for a port means nothing is listening on it. If a port is occupied, identify the owner before stopping anything:

```bash
ss -H -lntup | grep -E ':(48984|48989|48990|48998|48999|49000|49010)\b'
```

Typical causes:

- the second instance still has `port = 47989`, so it tries to bind the primary family;
- an earlier secondary process is still alive;
- another service owns one member of the family, even though the base looks free;
- the web UI is expected on `48989`, but it is actually on `48990`.

Do not change the primary's port to make room. Fix the secondary's `port`, stop only the stale secondary, and re-check. A bind failure in the secondary must not be worked around by stopping the primary.

## 2. Both cards show the same desktop

First check which profile each process is using. Basic process list:

```bash
ps -C sunshine -o pid=,args=
```

Pick the Sunshine process from that list. Run this block and enter its numeric PID to inspect only the relevant environment keys:

```bash
(
  IFS= read -r -p 'Sunshine PID: ' pid || exit 1
  [[ $pid =~ ^[1-9][0-9]*$ ]] || { printf '%s\n' 'Enter a numeric PID.' >&2; exit 1; }
  set -o pipefail
  tr '\0' '\n' < "/proc/$pid/environ" |
    grep -E '^(XDG_CONFIG_HOME|CONFIGURATION_DIRECTORY|SUNSHINE_MIGRATE_CONFIG)='
)
```

Then compare the effective settings without printing credentials:

```bash
grep -E '^(sunshine_name|capture|output_name|port)[[:space:]]*=' \
  "$HOME/.config/sunshine/sunshine.conf" \
  "$HOME/.config/sunshine-tablet/sunshine/sunshine.conf"
```

Common causes:

- **`CONFIGURATION_DIRECTORY` is set.** It takes precedence over `XDG_CONFIG_HOME` in Sunshine on Linux. The secondary then reads the primary's profile, including its `output_name`.
- **`SUNSHINE_MIGRATE_CONFIG=1` was inherited.** It can move or migrate an existing configuration into the new location. Start the secondary with `-u` for both variables.
- **Both profiles name the same connector.** Two processes with the same `output_name` capture the same display. Check for a typo in the virtual name, and confirm the exact name with `kscreen-doctor --json`.
- **The second card points to the primary port.** Verify the client endpoint is `host:48989`, not `host:47989`.
- **The same `sunshine_name` on both.** This does not change capture, but it makes cards ambiguous and can cause the client to reuse the wrong entry.

Start the secondary exactly as shown in the README:

```bash
env -u CONFIGURATION_DIRECTORY -u SUNSHINE_MIGRATE_CONFIG \
  XDG_CONFIG_HOME="$HOME/.config/sunshine-tablet" \
  /usr/bin/sunshine "$HOME/.config/sunshine-tablet/sunshine/sunshine.conf"
```

Then confirm in the startup log that the process is using the second profile. Restart only the secondary. If both cards still show the same desktop, disconnect both and test one at a time; a client that silently reconnects to the other host entry can mimic a capture problem.

## 3. Wrong display or fallback

Symptom: the stream works, but it shows a display other than the expected one, often after the virtual output was stopped, the physical monitor was unplugged, or the session changed.

Checks:

```bash
kscreen-doctor --json | python3 -c 'import json,sys; d=json.load(sys.stdin); [print(o["name"], "connected="+str(o["connected"]), "enabled="+str(o["enabled"])) for o in d["outputs"]]'
```

- Is the requested connector present exactly once, connected and enabled?
- Does the log's `[kwingrab] Screencasting output name` match it?
- Did the display arrangement change when the output was added or removed?
- Did the client resume an old session rather than open a new one?

The startup preflight only checks availability **before** Sunshine starts. It is not strict capture pinning. In this build, the KWin backend falls back to the first available output when the requested name is not found at capture setup; a mid-stream loss can lead to a new capture setup and the same fallback. The `output_name` setting can remain unchanged while the actual capture changes. There is no stock setting in this recipe that guarantees zero frames from another display after a loss.

Action:

1. Stop the affected stream.
2. Restore the output (`krfb-virtualmonitor` or the physical connector) and verify it with `kscreen-doctor --json`.
3. Restart only the affected Sunshine instance so capture is set up again against the restored output.
4. Connect a new client stream and confirm `Screencasting output name`.
5. If the content is sensitive, do not rely on `output_name` as a boundary. Stop streaming when the expected output is gone.

Do not "fix" this by disabling all physical outputs or by making the virtual output primary. That changes the local session and can break the primary card, the panel layout, and the rollback path.

## 4. Touch on the wrong screen

Symptom: the Tablet stream shows the virtual desktop, but taps land on the physical display (or the reverse). Moving the mouse works; native touch does not.

This is expected with two instances in the tested KWin version. Each Sunshine instance creates a virtual touch device with the same `vendor`, `product`, and `name`. KWin keys per-device output assignment by that identity, so the two `eventN` nodes are not two independent durable settings. Reconnecting can also recreate a node under a different `eventN`.

Read-only inspection, with a client connected and without touching the screen:

```bash
gdbus call --session --dest org.kde.KWin \
  --object-path /org/kde/KWin/InputDevice \
  --method org.kde.KWin.InputDeviceManager.ListTouch
```

For each returned `eventN`:

```bash
gdbus call --session --dest org.kde.KWin \
  --object-path /org/kde/KWin/InputDevice/eventN \
  --method org.freedesktop.DBus.Properties.Get \
  org.kde.KWin.InputDevice name

gdbus call --session --dest org.kde.KWin \
  --object-path /org/kde/KWin/InputDevice/eventN \
  --method org.freedesktop.DBus.Properties.Get \
  org.kde.KWin.InputDevice outputName

gdbus call --session --dest org.kde.KWin \
  --object-path /org/kde/KWin/InputDevice/eventN \
  --method org.freedesktop.DBus.Properties.Get \
  org.kde.KWin.InputDevice vendor
```

Repeat for `product`. Replace `eventN` with the node just returned; do not reuse a number after the device was recreated.

What the values mean:

- `outputName` empty means there is no explicit assignment. It does **not** prove where the touch will land.
- Identical `name`, `vendor`, and `product` across both profiles means KWin sees one configuration group. Two separate `eventN` assignments are not durable independent settings, even if they look separate in a live session.
- A missing `eventN` after a reconnect invalidates the probe; it does not prove touch is absent.

The supported workaround:

- reserve touch and multitouch for the **Tablet** card;
- use a physical mouse or trackpad connected to the client for the **Desktop** card;
- keep the client in its normal multitouch mode for the Tablet card; do not switch the Desktop card to a touch mode expecting a second mapping.

Do not write two entries into `kcminputrc` and expect them to survive reconnects. A live D-Bus `Set` on `outputName` can be used to diagnose one active stream, but it affects the shared identity and is not a fix. The acceptance check is functional: on the Tablet card, tap the center and four corners; no tap may activate the marked content on the Desktop display. Then switch to the Desktop card and confirm the physical mouse still works.

If touch on the Tablet card also lands on the wrong display, treat that as a separate single-instance mapping problem. Stop the other stream, re-enumerate `ListTouch`, and verify the intended output is active before changing anything.

## 5. Virtual output missing or duplicated

Check process and output separately:

```bash
ps -ww -u "$(id -un)" -o pid=,ppid=,tty=,args= | grep '[k]rfb-virtualmonitor'
```

If `--password` is present in the arguments, redact it before sharing.

```bash
kscreen-doctor --json | python3 -c 'import json,sys; d=json.load(sys.stdin); [print(o["name"], "connected="+str(o["connected"]), "enabled="+str(o["enabled"])) for o in d["outputs"] if o["name"]=="Virtual-Tablet"]'
```

- **No process, no output:** the command exited or was closed. Start it again in a local terminal.
- **Process alive, no output:** check the terminal for an error; the name may differ, or KWin did not accept the output.
- **Two outputs with the same name:** a stale virtual monitor is still alive. Stop the stale one by PID, preferably with `Ctrl+C` in its own terminal. Do not use `pkill` by binary name.
- **Output exists but is disabled:** enable it in System Settings, not by guessing a KScreen index.

Before starting a new virtual monitor, require that the exact name is absent. KWin can accept two outputs with the same name, and `systemctl --user is-active` will not detect that collision.

Removing or adding the virtual output can change the physical layout, including re-enabling a disabled monitor or moving panels. Re-check all outputs and the panel after every change.

## 6. VNC listener expectations

The intended mode is `krfb-virtualmonitor` without `--password`. In the reference setup that is the mode that was used. Confirm on your Krfb version that no VNC listener appears:

```bash
ss -ltnu | grep ':5900 ' || echo "no listener on 5900"
```

If 5900 is listening:

- check whether `--password` was passed;
- check for another Krfb desktop-sharing instance;
- stop the virtual monitor before investigating further.

Do not add `--password` just to "make it work". That turns the helper into a VNC server and adds a separate security surface. If you intentionally need VNC, secure it as its own service; it is not part of this recipe.

## 7. Secondary web UI unreachable

The secondary web UI is on base + 1, not on the base port:

```text
https://localhost:48990
```

Checks:

```bash
ss -H -lntup | grep -E ':(48989|48990)\b'
```

- `48989` is the client/GameStream endpoint.
- `48990` is the web UI.
- `origin_web_ui_allowed = pc` restricts the web UI to the local host. Access from another machine will fail until you change it to `lan` and restart — only behind a firewall or VPN.
- A self-signed certificate warning is expected for local HTTPS. Do not disable TLS verification globally to silence it.

If the process is running but neither port listens, read its terminal output. A bind failure or an early exit is a process problem, not a browser problem.

## 8. Resume fails after recreation

Resume expects the previous application session and its capture setup. If `krfb-virtualmonitor` was stopped and restarted, the output was recreated; the old resume may fail, show another display, or start a new capture against a different connector.

Action:

1. End the entry; do not keep retrying Resume.
2. Restore the virtual output and verify it is connected and enabled.
3. Start a **new** connection to the Tablet card.
4. Confirm `Screencasting output name`.
5. Only use Resume when both the Sunshine instance and the virtual monitor stayed alive.

If you need to test a different mode or resolution, keep the same output alive and change the mode; do not recreate the virtual monitor just to test a setting.

## 9. Pairing and host cards

Each `XDG_CONFIG_HOME` is a separate Sunshine identity with its own credentials and pairing state. Pairing the primary does not pair the secondary.

- Enter the PIN shown by Artemis into the correct web UI: `48990` for the Tablet instance, `47990` for the primary.
- Give the instances distinct `sunshine_name` values before pairing, or the cards will be hard to distinguish.
- If a card keeps prompting, remove the stale host entry in the client and pair again. Do not delete the host's certificates as a first step.
- Do not copy `credentials/`, certificates, or pairing state between profiles and expect a working pair. If you intentionally migrate a whole profile, copy it while the instance is stopped and test the existing card; a copied profile is not proof that pairing works from the new process.
- Do not post PINs, certificates, or pairing state in a bug report.

## 10. App catalogue problems

The second instance needs a valid `apps.json` next to its `sunshine.conf`. This Sunshine version reads both root keys `env` and `apps`; a missing key can abort startup before capture.

Validate:

```bash
python3 -m json.tool "$HOME/.config/sunshine-tablet/sunshine/apps.json" >/dev/null
python3 -c 'import json,sys; d=json.load(open(sys.argv[1])); print(sorted(d)); assert isinstance(d.get("env"), dict); assert isinstance(d.get("apps"), list)' \
  "$HOME/.config/sunshine-tablet/sunshine/apps.json"
```

Minimal shape:

```json
{
  "env": {},
  "apps": [
    { "name": "Tablet", "image-path": "desktop.png" }
  ]
}
```

If the catalogue is valid but the client shows no apps, check that the client is connected to the intended instance. The app list is per instance; an empty or different catalogue on the other port is not a capture failure.

Selecting an app does not change `output_name`. Do not add an app-level setting expecting it to switch displays in stock Sunshine.

## Clean restart runbook

Use this when the state is unclear. It stops only the secondary path.

1. End the Tablet stream in the client.
2. Move any windows from `Virtual-Tablet` to a physical display.
3. `Ctrl+C` in the secondary Sunshine terminal.
4. `Ctrl+C` in the `krfb-virtualmonitor` terminal.
5. Confirm no `Virtual-Tablet` output remains:

   ```bash
   kscreen-doctor --json | python3 -c 'import json,sys; d=json.load(sys.stdin); print([o["name"] for o in d["outputs"] if o["name"]=="Virtual-Tablet"])'
   ```

6. Confirm the secondary ports are free (see [Port collisions](#1-port-collisions)).
7. Start `krfb-virtualmonitor`, verify exactly one connected and enabled `Virtual-Tablet`, and fix the layout if it changed.
8. Start the secondary Sunshine in the foreground with the isolated environment.
9. Connect a new Tablet stream and confirm `[kwingrab] Screencasting output name`.
10. If it still fails, stop and collect the secondary terminal log from `CLIENT CONNECTED` onward; do not restart the primary or remove its pairing.

If the problem survives a clean restart and a new client connection, the remaining variables are the Sunshine build, the KWin version, and the Krfb version. Record those before trying a different capture backend or a different server; this recipe does not cover those variants.
