# desktop-base

Shared plumbing for GUI apps that run on the sbx display (`--display`). It fixes
three things every Chromium/Electron app kit otherwise has to solve on its own:

| Problem | Symptom | Fix |
|---|---|---|
| Chromium/Electron trust only the NSS db (`~/.pki/nssdb`), not the system CA store, so they reject the sbx TLS proxy | `handshake failed ... net_error -202` | The sbx proxy CA is imported into the NSS db on every start |
| Startup commands don't get `SBX_HOST_SESSION_ID`, which sbx's host helpers need | Host clipboard / host browser fail with `HTTP 500`, `xdg-open` only prints `Open this URL in your browser` | Interactive shells record the session id, wrappers re-read it on every call |
| Minimal images have no UTF-8 locale | Dead keys (`ú`, `ů`, `ď`, …) do nothing | Generates the configured locales and sets `LC_CTYPE` |

It installs nothing app-specific and starts no app.

## Usage

```console
$ sbx create --name my-app --display \
    --kit ./desktop-base \
    --kit ./my-app-kit \
    claude
```

Locales are set at the top of the install script (`DESKTOP_LOCALES`, default
`cs_CZ.UTF-8`). The first one becomes `LC_CTYPE`; `LANG` stays `C.UTF-8` so app
UIs stay in English.

## Contract for app kits

Launch the app through `sbx-desktop-run` (or source `~/.local/bin/sbx-desktop-env.sh`):

```sh
exec /home/agent/.local/bin/sbx-desktop-run dbus-run-session my-app --ozone-platform=wayland
```

That gives the app:

- `SBX_HOST_SESSION_ID` from `/tmp/sbx-host-session-id`, if not already set
- `~/.local/share/sbx-desktop/bin` first in `PATH`, with session-aware wrappers for
  `xdg-open`, `wl-copy`, `wl-paste`, `xclip`, `xsel`, `pbcopy`. Each wrapper
  re-reads the session file and runs sbx's helper from `/usr/local/bin`
- `LANG=C.UTF-8` (if unset) and `LC_CTYPE` set to the first generated locale

Kits that work without `desktop-base` should check for it:

```sh
[ -r /home/agent/.local/bin/sbx-desktop-env.sh ] && . /home/agent/.local/bin/sbx-desktop-env.sh
```

| Path | Purpose |
|---|---|
| `~/.local/bin/sbx-desktop-env.sh` | Sourceable environment (POSIX sh) |
| `~/.local/bin/sbx-desktop-run` | `sbx-desktop-env.sh` + `exec "$@"` |
| `~/.local/bin/sbx-host-helper` | Wrapper behind the helper symlinks |
| `~/.local/bin/sbx-desktop-startup` | Wrapper symlinks, CA import, session file; run at every start |
| `~/.local/share/sbx-desktop/bin/` | Symlinks `xdg-open`, `wl-copy`, … → `sbx-host-helper` (created at startup) |
| `/etc/sbx-desktop-locales` | Locales that were generated successfully (written at install) |
| `/tmp/sbx-host-session-id` | Current sbx host session (mode `600`) |

## Why everything is under `/home/agent`

With kit files in `/opt` and `/etc`, `sbx create` failed with
`kit_apply_failed` (no further detail). Kits that only put files into the
agent's home, like `vscode`, apply fine. So all kit files go to
`~/.local/bin`, and anything else is created by the install step (as root) or
at startup (as the agent).

## Startup order

sbx applies kits in **alphabetical order**, not in `--kit` order. The startup
step of `desktop-base` runs in the foreground; app kits whose names sort before
`desktop-base` start before it. `sbx-desktop-env.sh` copes with that: wrappers
are only put in `PATH` once they exist, and the CA import only matters for
connections made after it.

## How the session id gets there

1. Startup: if sbx passes `SBX_HOST_SESSION_ID` to startup commands, it is
   written to the session file right away.
2. Otherwise, every interactive bash/zsh in the sandbox writes its own session id
   there (hook in `/etc/bash.bashrc` and `/etc/zsh/zshrc`).

So an app started at boot may have no session until you open a sandbox shell
once. No restart is needed afterwards: the wrappers read the file on every call.

## Validate

```console
$ ./scripts/test-kit.sh --validate-only desktop-base
```

Inside a sandbox:

```console
$ certutil -d sql:$HOME/.pki/nssdb -L | grep sbx-proxy-ca
$ echo hello | sbx-desktop-run wl-copy        # then paste on the host
$ sbx-desktop-run xdg-open https://example.com # opens in the host browser
```

## Limitations

- Only the NSS db of uid 1000 is updated. Firefox keeps its own per-profile NSS
  db and is not covered.
- If you are attached to the sandbox from more than one host session, the last
  shell you opened wins.

## Upstream

These are workarounds for gaps in the experimental `--display` support. Once sbx
passes `SBX_HOST_SESSION_ID` to startup commands and puts its proxy CA into the
NSS db itself, this kit is only needed for the locales.