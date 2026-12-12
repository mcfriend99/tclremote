<p align="center">
  <img src="assets/icon.png" alt="" width="128">
</p>

# TCL Remote

A remote control for TCL smart TVs on your local network. It works with
TCL's Google TV and Android TV models, TCL Roku TVs, and older TCL smart
TVs, and finds them on the network for you.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/remote-dark.png">
    <img alt="The remote connected to a TCL Google TV" src="docs/images/remote-light.png" width="320">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/apps-dark.png">
    <img alt="The Apps panel, with the TV's volume and the app on screen" src="docs/images/apps-light.png" width="320">
  </picture>
</p>

## Download

Get the latest version from the [Releases](../../releases/latest) page.
There are two builds:

- `TCL-Remote-<version>-macOS-AppleSilicon.zip` for Macs with Apple silicon
- `TCL-Remote-<version>-macOS-Intel.zip` for Intel Macs (untested so far)

Unzip it and drag **TCL Remote** into Applications. It needs macOS 11 or
later.

The app isn't notarized, so macOS blocks it the first time you open it.
Open it once, then go to **System Settings > Privacy & Security** and
click **Open Anyway**. Alternatively, clear the quarantine flag:

```sh
xattr -dr com.apple.quarantine "/Applications/TCL Remote.app"
```

## Building it yourself

You need [Zuri](https://zuri-lang.github.io/zuri/) 0.1.2 or later. From a
checkout:

```sh
zuri restore
zuri bundle --format app
```

That writes `dist/tclremote.app`. For a single executable instead, use
`--format exe`, adding `--target` for Windows
(`x86_64-pc-windows-msvc`) or Linux (`x86_64-unknown-linux-gnu`).

The window is drawn with [zug](https://github.com/zuri-lang/zug), which
only has a macOS backend for now. The Windows and Linux executables build
and start, but they won't open a window until zug supports those
platforms.

## Supported TVs

| TV | Protocol | Setup on the TV |
| --- | --- | --- |
| Google TV, Android TV | Android TV Remote v2, TLS on ports 6466 and 6467 | Pair once by typing the code the TV shows. The pairing sheet opens on its own the first time. |
| Roku TV | Roku External Control Protocol, HTTP on port 8060 | **Settings > System > Advanced system settings > Control by mobile apps** must allow network access. |
| Older TCL smart TVs | TCL's key protocol, TCP on port 4123 | None |

Buttons a TV doesn't support, like the Assistant key on a Roku, are
disabled. Typing works on Google TV and Roku. On a Roku, the Apps panel
lists the apps installed on the TV. On Google TV it opens apps by their
links, and you can paste any other link the TV can open.

## Finding TVs

**Find TVs…** looks for TVs with mDNS and SSDP, which takes a few seconds.
If yours doesn't show up, **Scan Whole Network** checks every address in
the Mac's /24 subnet on the ports above. You can also type the TV's IP
address, which you'll find in the TV's network settings.

The first time it looks for TVs, macOS asks whether TCL Remote may find
devices on your local network. Allow it, or the app can't see your TV. If
you said no, turn it on under **System Settings > Privacy & Security >
Local Network**.

If a TV goes to sleep or drops off the network, the app tries to reconnect
every 5 seconds.

## Keyboard shortcuts

These work while the remote window is in front.

| Key | Button |
| --- | --- |
| Arrow keys | Up, down, left, right |
| Return | OK |
| Delete or Escape | Back |
| H | Home |
| Space | Play/pause |
| `+` (or `=`) and `-` | Volume up and down |
| M | Mute |
| Page Up and Page Down | Channel up and down |
| I | Info |
| `,` and `.` | Rewind and fast forward |
| 0 to 9 | Number keys |
| ⌘⇧P, ⌘⇧H, ⌘[, ⌘⇧M | Power, Home, Back, Mute |
| ⌘F | Find TVs |
| ⌘R | Reconnect |

## Saved data

Your TVs and the client certificate used for Google TV pairing are kept
in `~/Library/Application Support/TCL Remote`, in `state.json` and
`identity.json`. The certificate file is readable only by your user. Set
`TCL_REMOTE_HOME` to store them somewhere else.

Removing a TV from the app doesn't unpair it. Google TV keeps its own list
of paired remotes.

## Development

The tests don't need a TV. `tests/_fakes.zu` runs fake Google TV, Roku and
TCL servers on localhost for the protocol and session tests, and
`tests/app.test.zu` drives the window through zug's headless backend.

The app icon is drawn by `tools/icon.zu`, which writes `assets/icon.png`
and `assets/icon.icns`. Run it again after changing the drawing.

CI runs the tests and builds the app for every push to `main` and every
pull request. Pushing a tag such as `v0.2.0` publishes a release with the
Apple silicon and Intel builds. The tag has to match the version in
`project.toml`.

| Path | Contents |
| --- | --- |
| `index.zu` | Entry point |
| `app/ui/` | The window, the remote, and the pairing and Find TVs sheets |
| `app/workers.zu`, `app/session.zu` | The background worker that keeps a TV connected and sends it commands |
| `app/protocols/` | The three TV protocols: `androidtv/`, `roku.zu` and `classic.zu` |
| `app/discovery/` | mDNS, SSDP, the subnet scan and port probes |
| `app/tv/` | TV records, and the key catalogue with each protocol's key codes |
| `app/support/` | Hex, protobuf and DER encoding for the Google TV protocol |
| `app/storage.zu` | Saved TVs and the pairing certificate |
| `tests/` | Tests, with the fake TVs in `tests/_fakes.zu` |
| `assets/`, `tools/icon.zu` | The app icon and the script that draws it |
| `docs/images/` | README screenshots |

## License

MIT
