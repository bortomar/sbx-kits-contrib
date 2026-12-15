# xkb-display

Workaround for the sbx display (`--display`) only sending a **US keymap** to
apps, whatever layout the host uses. Wayland clients can't override the keymap
their compositor sends, so this kit puts a nested compositor in between:

```
host desktop
 └─ sbx display  /run/display/wayland-0      (US keymap)
     └─ sway     /tmp/xkb-display/wayland    (own keymap, e.g. cz,us)
         └─ your GUI apps
```

sway gets raw key codes from the sbx display and applies its own layout. Because
the nested compositor has its own clipboard, the kit also syncs it with the host
through sbx's clipboard helpers.

**Temporary.** Once sbx forwards the host keymap, drop this kit; app kits that
follow the contract below fall back to the sbx display on their own.

## Usage

```console
$ sbx create --name my-app --display \
    --kit ./desktop-base \
    --kit ./xkb-display \
    --kit ./my-app-kit \
    claude
```

`desktop-base` is optional, but recommended. It provides the UTF-8 locale that
dead keys (`ú`, `ů`, `ď`, …) need, and the sbx host session that the clipboard
sync uses.

## Contract for app kits

Source `~/.local/bin/xkb-display-env.sh` in the launcher, after anything else that sets `WAYLAND_DISPLAY`:

```sh
[ -r /home/agent/.local/bin/sbx-desktop-env.sh ] && . /home/agent/.local/bin/sbx-desktop-env.sh
export WAYLAND_DISPLAY=/run/display/wayland-0
[ -r /home/agent/.local/bin/xkb-display-env.sh ] && . /home/agent/.local/bin/xkb-display-env.sh
exec dbus-run-session my-app --ozone-platform=wayland
```

It waits up to `XKB_DISPLAY_WAIT` seconds (default 15) for sway, then sets
`WAYLAND_DISPLAY=/tmp/xkb-display/wayland`. If sway doesn't come up, or the kit is
disabled, `WAYLAND_DISPLAY` is left as it was.

Kits that hard-code `/run/display/wayland-0` (like the stock `vscode` kit) bypass
xkb-display until they adopt this contract.

## Configuration

`~/.config/xkb-display.conf` (created with defaults at first start, your edits are kept; `xkb-display config` prints the path):

| Variable | Default | Meaning |
|---|---|---|
| `XKB_DISPLAY_LAYOUT` | `cz,us` | xkb layouts, comma-separated. Empty disables the compositor |
| `XKB_DISPLAY_OPTIONS` | `grp:alt_shift_toggle` | xkb options (layout switching etc.) |
| `XKB_DISPLAY_CLIPBOARD_IN` | `0` | `1` = also sync host → sandbox (see Security) |

Apply changes with `xkb-display restart`. **This closes the apps running on the
compositor**; start them again afterwards.

## Using it

- All apps share **one host window** (titled `wlroots`), as tabs. The tab bar
  only appears once a second app is open.
- `Ctrl+Alt+PageUp` / `Ctrl+Alt+PageDown`: previous / next app.
- `Alt+Shift`: switch layout (with the default options).
- `xkb-display status | restart | log [lines] | config`
- `xkb-display msg <sway command>`: run a command on the running sway, e.g.
  `xkb-display msg hide_edge_borders --i3 none`

Log: `/tmp/xkb-display.log` (compositor and clipboard sync).

## Clipboard

- **Sandbox → host** (always on): `wl-paste --watch` on the nested compositor
  sends every text selection to sbx's `wl-copy`. Text only.
- **Host → sandbox** (opt-in): polls sbx's `wl-paste` every second and pushes
  changes into the nested compositor. Also needs on the host:
  `sbx settings set clipboard.textPaste true`.

sbx's helpers need `SBX_HOST_SESSION_ID`. The kit reads it from
`/tmp/sbx-host-session-id`, which `desktop-base` keeps up to date. Without
`desktop-base`, sync only works if sbx passes the session to startup commands.

## Security

- sway runs in the sandbox as uid 1000, with no extra privileges. Towards the
  host it is an ordinary Wayland client of the sbx display, like the apps were
  before. GPU is not used (`WLR_RENDERER=pixman`).
- Host → sandbox sync copies **everything** you copy on the host into the
  sandbox, passwords included. That's why it is off by default.

## Validate

```console
$ ./scripts/test-kit.sh --validate-only xkb-display
```

Inside a sandbox created with `--display`:

```console
$ xkb-display status
$ sudo apt-get install -y libxkbcommon-tools
$ WAYLAND_DISPLAY=/tmp/xkb-display/wayland xkbcli interactive-wayland
```

Typing in the `xkbcli` window should report `layout [ Czech ]` (or your layout).