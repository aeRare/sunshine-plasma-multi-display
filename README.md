# Two Sunshine stream targets on one Plasma Wayland desktop

This guide describes a two-instance setup using stock Sunshine `v2026.914.233613` on Nobara Linux 44 with KDE Plasma/KWin 6.7.5 on Wayland. Both Artemis host entries were tested on a Galaxy Tab S9. See [Verification status](#verification-status) for what worked and [Troubleshooting](Troubleshooting.md) for common problems.

## What this recipe does

It runs two Sunshine instances in the same Plasma Wayland session:

- **Desktop** captures a physical connector, for example `DP-1`.
- **Tablet** captures a persistent virtual output created by `krfb-virtualmonitor`, for example `Virtual-Tablet`.

Each instance has its own configuration directory, app catalogue, credentials, pairing state, and port family. A Moonlight-compatible client keeps two host entries — two cards — and opens one stream at a time.

This is **not** display or session isolation. Both streams show the same Plasma session. Windows, focus, clipboard, notifications, and the application set are shared. The recipe lets you choose which display a stream captures; it does not create two independent desktops.

## Why two instances

In stock Sunshine, `output_name` is a per-process setting. It selects the display used by the capture backend for that whole process. Choosing an application in the client does not change the captured display, and an entry in `apps.json` is only a catalogue item launched inside the stream.

Two different outputs therefore require two Sunshine processes:

- one process with `output_name` set to the physical connector;
- one process with `output_name` set to the virtual connector;
- different base ports, because both run on the same host;
- different `XDG_CONFIG_HOME` directories, so configuration and pairing do not collide.

`krfb-virtualmonitor` supplies the additional output inside the existing KWin session. It does not start a second compositor or a second login session.

## Topology

```
One Plasma Wayland session (one user, one KWin)
|
+-- physical output, e.g. DP-1
|     +-- Sunshine "Desktop"  base port 47989  --> client card "Desktop"
|
+-- virtual output "Virtual-Tablet" (krfb-virtualmonitor)
      +-- Sunshine "Tablet"   base port 48989  --> client card "Tablet"
```

One stream at a time. Two simultaneous streams were not part of the tested path.

## Tested baseline

| Component | Version / configuration |
|---|---|
| Distribution | Nobara Linux 44 |
| Desktop | KDE Plasma 6.7.5, Wayland session |
| Compositor | KWin 6.7.5 |
| Sunshine | `v2026.914.233613`, distribution binary at `/usr/bin/sunshine`, unmodified |
| Virtual output | `krfb-virtualmonitor` from the same Plasma stack |
| Client | Artemis, with two host entries for the same host on different ports |
| Capture backend | KWin screencast (`capture = kwin`) |

KrfB's exact package version is not asserted here. Check `krfb-virtualmonitor --help` on your system and confirm that `--name` and `--resolution` are available before following the procedure. The command-line interface is the part this recipe depends on.

## Verification status

Confirmed on the reference machine:

- two Sunshine instances from separate configuration homes, each with its own app catalogue, port family, and client pairing;
- `krfb-virtualmonitor` adding a usable virtual output to the running Plasma session;
- Sunshine capturing the virtual output, and resume working for that stream;
- the Galaxy Tab S9 opening both Artemis host entries: Desktop showed the expected ultrawide workspace, and Tablet showed the virtual output with a distinctive test window;
- touch landing on the Tablet output, and the Plasma on-screen keyboard opening and closing there;
- the touch limitation described below, and the mouse workaround.

Not yet confirmed:

- draft continuity when switching between the two cards;
- autostart of the second Sunshine instance after a fresh Plasma login;
- fallback behavior across other display layouts or physical monitor disconnections;
- typing with the on-screen keyboard, audible audio on the client, and long-run stability;
- two simultaneous streams.

Phone testing and clients other than Artemis are outside the scope of this guide.

## Requirements

- A working Plasma Wayland session with local access to Konsole and System Settings. Do not attempt the whole procedure over SSH only; the virtual output and capture permission belong to the graphical session. Keep a local recovery path (physical keyboard and a display that is not being changed) in case the layout becomes hard to use.
- A working Sunshine installation already streaming one display with KWin capture. Keep that installation and its pairing. This recipe assumes the native package at `/usr/bin/sunshine`; Flatpak and AppImage paths and capture permissions are out of scope.
- Krfb installed, with `krfb-virtualmonitor` on `PATH`.
- A client that can keep two host entries for the same address on different ports. Artemis was used here. Some clients may accept only an IP address and assume the default port; those cannot select the second instance this way.
- LAN or VPN access only. No router port forwarding and no UPnP.

## Port model

Sunshine's `port` setting is the base of a family. The tested version uses these offsets:

| Offset | Port | Transport | Purpose |
|---:|---:|---|---|
| -5 | 47984 | TCP | HTTPS / GameStream |
| 0 | 47989 | TCP | HTTP / GameStream base |
| +1 | 47990 | TCP | Web UI (HTTPS) |
| +9 | 47998 | UDP | Video |
| +10 | 47999 | UDP | Control |
| +11 | 48000 | UDP | Audio |
| +21 | 48010 | TCP | RTSP |

With the default base `47989`, the family is `47984, 47989, 47990, 47998, 47999, 48000, 48010`.

With the second instance's base `48989`, the family is `48984, 48989, 48990, 48998, 48999, 49000, 49010`.

Any free base in the documented range `1029–65514` works; `48989` is only the tested example. The client endpoint uses the base port (`48989`). The web UI uses base + 1 (`https://localhost:48990`). Changing `port` moves the whole family; check that every member is free before starting the instance.

## Stage 0 — Record the working state and back it up

Run these in the local Plasma session.

```bash
echo "$XDG_SESSION_TYPE"          # expect: wayland
plasmashell --version
kwin_wayland --version
sunshine --version
krfb-virtualmonitor --help | head -40
```

Confirm that the session is Wayland, that Sunshine is the expected build, and that `krfb-virtualmonitor` offers `--name` and `--resolution`.

Record the current outputs:

```bash
kscreen-doctor --json > "$HOME/kscreen-before.json"
python3 -c 'import json,sys; d=json.load(open(sys.argv[1])); [print(o["name"], "connected="+str(o["connected"]), "enabled="+str(o["enabled"])) for o in d["outputs"]]' "$HOME/kscreen-before.json"
```

Write down the physical connector name exactly as KScreen reports it. Do not use the KScreen numeric index or a display number from another tool; the connector name is what Sunshine needs.

Make a private backup. It contains credentials and certificates, so keep it out of any repository:

```bash
install -d -m 700 "$HOME/.local/state/sunshine-multi-display-backup"
cp -a "$HOME/.config/sunshine" "$HOME/.local/state/sunshine-multi-display-backup/sunshine"
test -f "$HOME/.config/kwinoutputconfig.json" && cp -a "$HOME/.config/kwinoutputconfig.json" "$HOME/.local/state/sunshine-multi-display-backup/"
```

These paths assume the default `~/.config/sunshine`. If the primary unit sets `CONFIGURATION_DIRECTORY`, back up that effective path instead; the second profile still uses its own `XDG_CONFIG_HOME`.

If the primary Sunshine runs as a user service, record its exact unit name:

```bash
systemctl --user list-unit-files --no-pager | grep -i sunshine
```

Do not restart or disable it yet.

## Stage 1 — Pin the existing instance to the physical display

Do this **before** adding the virtual output. If the primary has no `output_name`, adding a virtual display can change what the default capture resolves to.

1. Open the primary Sunshine web UI, normally `https://localhost:47990`.
2. Record the current **Display Id** (`output_name`) and **KWin Screencast** (`capture`) values so you can restore them.
3. Set `capture = kwin` and `output_name = <physical connector>` — for example `DP-1`, copied from `kscreen-doctor`.
4. Save and apply if your version separates those actions.
5. Connect once from the existing client card and check the host log for the actual capture line, `[kwingrab] Screencasting output name`. It must name the physical connector. The Display Id field alone is not proof of what was captured.

If your primary already works and has a correct explicit `output_name`, leave the rest of its settings alone — especially encoder, audio, port, and pairing. If you must restart it, do that before opening a stream.

## Stage 2 — Create the virtual display

In a local Konsole:

```bash
krfb-virtualmonitor --name Tablet --resolution 1920x1200
```

Leave it running. It blocks; `Ctrl+C` in that terminal removes the output. The output is persistent only while that process is alive; it is not a boot-time virtual EDID. With the tested KWin backend, `--name Tablet` appears as `Virtual-Tablet` in KScreen. Use the exact output name KScreen reports for `output_name` and the remaining checks; adapt the examples if it differs. `1920x1200` is a starting mode; use a mode your client and panel handle.

In a second terminal, verify the output:

```bash
kscreen-doctor --json | python3 -c 'import json,sys; d=json.load(sys.stdin); o=[x for x in d["outputs"] if x["name"]=="Virtual-Tablet"]; print("matches:", len(o)); [print("connected="+str(x["connected"]), "enabled="+str(x["enabled"]), "mode="+str(x.get("currentModeId"))) for x in o]'
```

Require exactly one match, `connected=True`, `enabled=True`. Zero matches means the command failed or the name differs; more than one means a stale output with the same name is still present.

The intended mode is to omit `--password`; the tested setup used this mode. Check whether your Krfb version opens a VNC listener anyway:

```bash
ss -ltnu | grep ':5900 ' || echo "no listener on 5900"
```

If port 5900 is listening, stop and identify the owner. Do not expose a VNC server you did not intend to create. This recipe does not use `--password`.

Open **System Settings → Display and Monitor**:

- keep the physical output as primary;
- set the virtual output to **Extend**, not **Mirror**;
- place it to the right of the physical output, or wherever it suits the layout;
- apply, then re-read `kscreen-doctor --json` and confirm the physical outputs kept their enabled state, mode, scale, and position.

Adding a virtual output can change the existing arrangement, including re-enabling a physical output that was disabled. Fix only what changed, in the same panel. Check that panels and desktop widgets stayed on the physical display; move them back if KWin placed them on the virtual one.

Save the new state for comparison:

```bash
kscreen-doctor --json > "$HOME/kscreen-with-tablet.json"
```

## Stage 3 — Create the second Sunshine profile

Sunshine keeps its configuration, app catalogue, credentials, and pairing state under `$XDG_CONFIG_HOME/sunshine`. A separate `XDG_CONFIG_HOME` therefore gives the second instance a separate identity.

Create private directories. The plain `mkdir` calls intentionally fail if a profile already exists; inspect an existing directory instead of overwriting it.

```bash
mkdir -m 700 "$HOME/.config/sunshine-tablet"
mkdir -m 700 "$HOME/.config/sunshine-tablet/sunshine"
```

Create `$HOME/.config/sunshine-tablet/sunshine/sunshine.conf`:

```ini
sunshine_name = Tablet
capture = kwin
output_name = Virtual-Tablet
port = 48989
origin_web_ui_allowed = pc
upnp = disabled
```

Notes:

- `sunshine_name` is the visible host name. Keep it distinct from the primary, or the two client cards will be hard to tell apart.
- `output_name` is the exact KScreen connector name, not a number.
- `port = 48989` moves the whole family. Check the seven ports above are free.
- `origin_web_ui_allowed = pc` keeps the web UI local to the host. If you need to administer it from another machine on the LAN, use `lan` only behind a firewall or VPN, and restart the instance.
- Do not blindly copy encoder or audio settings from the primary profile; keep the defaults or values you have tested on this host.

Create `$HOME/.config/sunshine-tablet/sunshine/apps.json`:

```json
{
  "env": {},
  "apps": [
    {
      "name": "Tablet",
      "image-path": "desktop.png"
    }
  ]
}
```

This Sunshine version expects both root keys, `env` and `apps`. Keep `env` even when it is empty. The app name is only a catalogue label; it does not select the display. The second instance needs at least one app entry, just as the primary does. If the image cannot be resolved, the client may show a generic icon; the catalogue still loads.

Start the second instance in the foreground, with the inherited Sunshine overrides removed:

```bash
env -u CONFIGURATION_DIRECTORY -u SUNSHINE_MIGRATE_CONFIG \
  XDG_CONFIG_HOME="$HOME/.config/sunshine-tablet" \
  /usr/bin/sunshine "$HOME/.config/sunshine-tablet/sunshine/sunshine.conf"
```

Why unset those variables:

- `CONFIGURATION_DIRECTORY` takes precedence over `XDG_CONFIG_HOME` in Sunshine on Linux. If the primary service exports it, the second instance would read the wrong profile.
- `SUNSHINE_MIGRATE_CONFIG=1` can move or migrate an existing configuration. Unset it so this profile is created fresh and the primary is untouched.

On first start, open `https://localhost:48990` and complete the first-run web UI setup. Those credentials belong to this profile only. Do not reuse or publish the primary's credentials.

Check the startup output:

- the detected display list includes `Virtual-Tablet`;
- no bind error appears for any port in the `48989` family;
- the process stays in the foreground.

If it exits immediately, validate the JSON before changing capture settings:

```bash
python3 -m json.tool "$HOME/.config/sunshine-tablet/sunshine/apps.json" >/dev/null
```

A malformed catalogue or a missing root key can abort startup before capture is attempted.

## Stage 4 — Pair and verify the two cards

The client pairing flow is per instance, because the configuration directories are separate.

1. Keep the primary card as it is. Confirm it still connects and shows the physical desktop.
2. In Artemis, add a host for the second endpoint explicitly, for example `host:48989`. Do not rely on mDNS discovery for the non-default port; it may advertise only the default instance.
3. When Artemis shows a PIN, enter that PIN in the secondary web UI at `https://localhost:48990`. Pairing the primary does not pair the secondary.
4. Name the card so it matches `sunshine_name` (`Tablet`).
5. Do not copy certificates, credentials, or pairing state between the two profiles. Pair each card on its own.

Then run the functional check with one stream at a time:

1. **Desktop card.** Connect. Put a unique marker on the physical display and open an unsaved draft. End the stream without closing the application.
2. **Tablet card.** Connect. Confirm a 1920x1200 virtual desktop, distinct from the physical one. Open a second unsaved draft in a new window. Test touch and multitouch. End the stream.
3. **Desktop card again.** Reconnect. Confirm the first draft is still open, in the same place, and the tablet draft was not pulled across.
4. For each connection, read the host log and confirm `[kwingrab] Screencasting output name` matches the expected connector. The configured `Display Id`, a `[pipewire] Streaming display` label, or the client resolution alone can preserve the requested name even when another output was captured.
5. **Touch check.** On the Tablet card, tap the center and four corners of the virtual screen; a marked window on the physical Desktop display must not react. On the Desktop card, use a mouse or trackpad attached to the client. Touch is not expected to be independently mapped there; see the limitation below.

Stop the Tablet stream **before** stopping `krfb-virtualmonitor`. Removing the output while a stream is open can make the backend fall back to another display.

## Known limitations

### Not display isolation

Both instances capture the same compositor session. A window can be moved between outputs, focus is shared, and the clipboard is shared. `output_name` chooses the capture source at stream setup; it is not a security boundary.

### The startup check is not strict capture pinning

The optional preflight used in the reference setup checks that exactly one `Virtual-Tablet` output is connected and enabled at startup. That is a fail-fast check, not a guarantee:

- it runs before Sunshine starts, so it does not protect a later disconnect, disable, or loss;
- in one test, removing the virtual output during a stream made Sunshine switch to another display;
- the configured `output_name` and the actual `Screencasting output name` can diverge in that case.

Do not use this recipe if sending even one frame from another display would be unacceptable. Stopping the stream after noticing a switch cannot undo frames already sent.

### Touch and the shared virtual HID identity

Both Sunshine instances create a virtual touch device with the same identity (`vendor`, `product`, and `name`). KWin 6.7.5 keys its per-device output assignment by that identity, so the two devices are not two independent persistent bindings. Assigning one `eventN` node to `Virtual-Tablet` can affect the other instance's node, and a reconnect can recreate the node with a different `eventN`.

The workaround used here:

- reserve touch and multitouch for the **Tablet** card;
- use a physical mouse or trackpad connected to the client for the **Desktop** card;
- do not promise, and do not attempt to maintain, two independently durable touch mappings by editing `kcminputrc`.

A live D-Bus assignment can be useful for diagnosis, but it is not durable and does not create two settings. See [Troubleshooting](Troubleshooting.md) for the read-only checks.

### One stream at a time

The tested path opens one stream at a time. Simultaneous streams were not tested and may compete for encoder resources, audio sinks, or input devices. Do not present this recipe as supporting two concurrent streams.

### Audio, keyboard, and capture quality

Opening and closing the Plasma on-screen keyboard worked on the Galaxy Tab S9. Typing with it and audible audio on the client were not verified. Keep the settings that already work on the primary instance. Encoder choice, bitrate, HDR, and frame pacing are outside this recipe; only the capture source, port, and profile isolation are changed.

## Daily use

Order matters:

1. Start `krfb-virtualmonitor` and wait until `Virtual-Tablet` is connected and enabled.
2. Start the secondary Sunshine instance in the foreground.
3. Connect the Tablet card.
4. The primary instance can remain running; connect the Desktop card when needed.
5. End one stream before opening the other.
6. At the end of the session, stop the Tablet stream, stop the secondary Sunshine, then stop `krfb-virtualmonitor`.

**Resume:** if both processes stayed alive and you only ended the client stream, reopening the same card and using Resume should return to the same output. If `krfb-virtualmonitor` was restarted, do not use Resume to test a different output; open a new connection and verify the capture line again.

**Autostart:** this guide uses a manual start for the virtual monitor and secondary Sunshine instance. It does not ship user units or claim that the secondary instance starts after a fresh Plasma login.

## Rollback

1. End both streams.
2. Move any windows from `Virtual-Tablet` back to a physical display. Stopping the output can leave windows on a display that no longer exists.
3. Stop the secondary Sunshine with `Ctrl+C` in its own terminal. Do not use `pkill` or a broad pattern; the primary instance must keep running.
4. Stop `krfb-virtualmonitor` with `Ctrl+C` in its own terminal.
5. Confirm the virtual output is gone:

   ```bash
   kscreen-doctor --json | python3 -c 'import json,sys; d=json.load(sys.stdin); print([x["name"] for x in d["outputs"] if x["name"]=="Virtual-Tablet"])'
   ```

6. Restore the physical arrangement in System Settings if it changed. Compare against `kscreen-before.json`. If `kwinoutputconfig.json` must be restored from the backup, do it while logged out, or restore it and log out and back in; do not replace it under a live streaming session.
7. Restore the primary's previous `output_name` and `capture` values if you changed them.
8. Keep `$HOME/.config/sunshine-tablet` if you want to preserve its pairing. Remove it only when you intentionally want to discard that profile; it contains credentials and certificates.

The second profile does not modify the primary. The only change to the primary is the explicit Stage 1 pinning, which is reversible.

## Security notes

- Both instances accept input and stream the session. Protect the second port family exactly like the primary: LAN or VPN only, host firewall on, UPnP disabled, no internet forwarding.
- Pairing is trust. Anyone who can complete pairing gets control of the session. Keep the web UI on localhost; do not expose `48990`.
- `krfb-virtualmonitor` without `--password` is intended not to open a VNC listener. Verify with `ss`; if 5900 is listening, stop and investigate before continuing.
- Before sharing logs publicly, remove hostnames, addresses, usernames, pairing PINs, certificates, and any private display names. Do not attach the full profile or a raw log dump.

## Out of scope

- Per-application display switching in a single Sunshine process.
- Patched or forked Sunshine builds.
- Other remote-desktop servers or desktop-sharing stacks.
- Headless sessions, a second compositor, or a second logged-in user.
- Two simultaneous streams, HDR, audio tuning, and performance benchmarking.
- Distribution-specific installers or an all-in-one setup script.

## References

- Sunshine configuration: `output_name`, `capture`, `port` — <https://docs.lizardbyte.dev/projects/sunshine/latest/md_docs_2configuration.html>
- Sunshine app examples, including the `Desktop` entry — <https://github.com/SunshineStream/Sunshine/blob/master/docs/app_examples.md>
- Sunshine troubleshooting, including KDE native touch mapping and capture fallback — <https://github.com/SunshineStream/Sunshine/blob/master/docs/troubleshooting.md>
- Sunshine release `v2026.914.233613` — <https://github.com/SunshineStream/Sunshine/releases/tag/v2026.914.233613>
- Krfb source and issue tracker — <https://invent.kde.org/network/krfb>
- Local command reference: `krfb-virtualmonitor --help` on the target system.

## AI assistance

Large language models helped draft and edit this guide. The hands-on tests
described in the verification section were performed by the repository maintainer.

## License

This guide is licensed under [CC BY 4.0](LICENCE). It does not distribute or license Sunshine itself.
