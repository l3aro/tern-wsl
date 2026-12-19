# tern-wsl

A WSL bridge for Tern: open **real `wsl.exe` panes** from Tern and carry Tern's pane context into WSL.

## Installation

```sh
tern plugin install github.com/zhenyu-cpu/tern-wsl
# or for development:
tern plugin link C:\Users\admin\Default-Workspace\tern-wsl
tern plugin list
```

Only Tern on Windows is supported (WSL exists only on Windows). On non-Windows platforms, no commands, routes or spawn filter are registered; the dashboard block still opens and shows "Windows only".

## Commands

| Command | Action |
|---|---|
| `WSL: New tab…` | Pick a distribution and open a WSL pane in a new tab |
| `WSL: Split right…` | Pick a distribution and split a WSL pane to the right of the focused pane |
| `WSL: Set default distribution…` | Remember the default distribution for later WSL panes |
| `WSL: Refresh distributions` | Re-read `wsl -l -v` |
| `WSL: Copy focused path as…` | Copy the current directory as a Linux or Windows path |
| `WSL: Open native WSL pane here` | From a pane where you entered WSL by hand, open a real WSL pane |

## WSL Dashboard

`WSL: Open dashboard` opens block `wsl.distros`:

| Key / action | Action |
|---|---|
| `j` / `k`, arrow keys | Move selection |
| `Enter`, click a row | Open a WSL tab in the selected distribution |
| `d` | Set the selected distribution as the plugin default |
| `s`, then `s` again | Stop the distribution after two-step confirmation |
| `r` | Refresh the list |
| `q` / `Escape` | Close the block (cancels a pending confirmation first) |

The dashboard uses the custom link `tern-wsl://open/<base64url>` to ask the window half to open a tab, since a block's host half cannot manipulate window layout directly.

## Entering WSL from Another Shell

When you run `wsl` manually in a PowerShell/cmd pane, Tern does not treat it as a native WSL pane. The plugin:

- merges `WSLENV` into every shell pane at startup, so WSL entered manually still sees `TERN_PANE`, `TERN_PANE_SOCKET`, `TERN_EXE` and the other variables;
- recognizes the `wsl` command and suggests opening a real WSL pane with `WSL: Open native WSL pane here`.

This does not turn an existing child process into a native WSL pane, and it does not replicate Tern's native WSL shell integration; outside Tern, the plugin does not load at all.

## How It Works

- **Host half** listens for `spawn`: the window half puts a one-shot `pending` request in `tern.kv`, and the filter rewrites the next shell spawn to `%SystemRoot%\System32\wsl.exe` with `-d <distribution>` and `--cd <current directory>`.
  This makes Tern inject shell integration inside the distribution just like for a native WSL shell.
- When the user already set `shell` to `wsl.exe`, the filter only fills in the missing `-d` / `--cd`.
- The filter merges `TERN_PANE`, `TERN_PANE_SOCKET`, `TERN_WINDOW_KEY`, `TERN_EXE`, `TERN_BLOB_DIR` into `WSLENV`, so the Windows `tern` program inside WSL can still locate the current pane.
- The distribution list comes from `wsl.exe -l -v`. Its output is UTF-16LE; `lib/wsl.luau` handles decoding and parsing.
- **Routes** (window half): `tern.route.open` / `tern.route.link` map Linux paths and `file://` links inside WSL to `\\wsl.localhost\<distribution>\...` or drive paths. They only apply on a local host and when the focused pane belongs to WSL; normal Windows paths are left alone.
  - `tern-wsl://open/<base64url>` only accepts names already present in the current distribution list; other links are rejected and trigger a refresh.
- Opening a WSL pane records the distribution for that pane; 3 seconds after startup it reads that distribution's `/etc/wsl.conf` and caches `[automount] root` and `enabled` for path conversion and routing.
- `WSL: Refresh distributions` uses `wsl -l --running -q` to find running distributions and refresh their mount configuration, independent of the language of `wsl -l -v`'s state column.
- **Chrome**: WSL tab titles and the status bar show the distribution; the status bar segment is clickable and opens the dashboard.

## Options

There is no settings page yet; options live in `kv.json` in the plugin data directory (`tern.kv`):

| Key | Default | Description |
|---|---|---|
| `options.defaultDistro` | WSL default distribution | Written by `WSL: Set default distribution…` |
| `options.autoForward` | `true` | Whether to merge `WSLENV` |
| `options.forward` | See `host.luau` | Custom `WSLENV` entries to forward (array of strings; an empty array forwards nothing) |
| `options.forwardInAllShells` | `true` | Whether to set `WSLENV` in all shell panes, not just WSL panes |

## Known Limitations

- If a distribution's `/etc/wsl.conf` has not been cached yet, path conversion assumes WSL's default `/mnt`. Open a WSL pane for that distribution once, or run `WSL: Refresh distributions` while it is running, to cache it.
- A pure Linux path (`/home/...`) carries no distribution information; copying it as a Windows path uses the default distribution.
- The handoff for opening a WSL pane relies on `tern.kv`; the request records the target pane's launch directory and only consumes the next spawn in that directory. A concurrent spawn in the same directory within the 5-second window is still a theoretical narrow race.
- Dark/light themes and more inline block actions can still be improved.

## Structure

```text
plugin.toml
host.luau        spawn filter, distribution refresh, dashboard block definition
window.luau      palette commands, routes, handoff requests
lib/wsl.luau     wsl.exe discovery, UTF-16LE decoding, -l -v parsing
lib/state.luau   kv keys, options, pending sequence
lib/path.luau    pure Windows <-> WSL path conversion
lib/dashboard.luau  WSL dashboard block
```

## Development

```sh
tern plugin link .
tern plugin types .   # generate tern.d.luau for luau-lsp
tern plugin reload
```

`tern.d.luau` is generated and already in `.gitignore`.

## License

MIT, see [LICENSE](LICENSE).
