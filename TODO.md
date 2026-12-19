# TODO — Windows review (`d95a093`)

## Backlog
- [ ] Remove pane distro entries on pane close
  `lib/state.luau` / `window.luau` keeps a small `pane_distro` map entry for every closed pane.
- [ ] Decide default for `options.forwardInAllShells`
  Currently `true` so `TERN_*` survives entering WSL from PowerShell/cmd; changing it to `false` needs a README update.

## Ready
- [ ] Set up the Windows test environment
  Run `tern plugin link .`, then `tern plugin list` and confirm the plugin is `ready` with version `0.3.0`.

## In Progress

## Review
- [ ] `options.forward` works
  `lib/state.luau` `State.options()` now returns `forward` (sanitizing non-string/empty entries) instead of letting `host.luau` always fall back to `FORWARD`.
  Test: set `options.forward = {"FOO/u","BAR/p"}` in `kv.json`, open a WSL pane, check `WSLENV` contains only those entries; try `{}` to confirm nothing is forwarded.
- [ ] `pending` is scoped to launch cwd
  `lib/state.luau`, `host.luau`, `window.luau` record the target pane's `cwd`; `take_pending(spec.cwd)` only consumes a spawn in the same directory (case-insensitive, `/` normalized, trailing slash ignored).
  Test: open a WSL pane (correct `wsl.exe`, `-d`, `--cd`); immediately open a normal shell in another directory and confirm it is not rewritten; confirm `pending` clears itself after 5 s.
- [ ] Unknown `tern-wsl://open/...` links are rejected
  `window.luau` / `lib/dashboard.luau` only open distros present in the cached list; unknown names toast an error and refresh; dashboard refresh updates the cache through `State.set_distros()`.
  Test: click a dashboard row (opens the tab); follow `tern-wsl://open/<base64 of a nonexistent distro>` (toast "Unknown WSL distribution", no pane); add a distro, refresh the dashboard, then click it.
- [ ] Spawn filter returns the spec when rewritten
  `host.luau` now always returns `spec` when it changed `program`/`args`/`env`, including when `autoForward = false` (Tern treats `nil` as "leave unchanged").
  Test: disable `autoForward`, open a WSL pane from the palette, confirm it still runs `wsl.exe` for the chosen distro.
- [ ] Mount refresh is locale-independent
  `lib/wsl.luau` / `lib/state.luau` use `wsl -l --running -q` (`Wsl.running`) and fall back to the old state-column heuristic only if `--running` fails.
  Test on Vietnamese/Chinese Windows: run `WSL: Refresh distributions` with a running distro, confirm `/etc/wsl.conf` is cached; confirm stopped distros are not started.
- [ ] General UI smoke test
  Dashboard keys (`j/k`, `Enter`, `d`, `s` twice, `r`, `q/Esc`), `Copy focused path as…`, tab title and status bar.

## Done
- [x] Load `host.luau` in an isolated Tern daemon
  `TERN_CONFIG_DIR` / `TERN_DAEMON_SOCKET` temp: plugin `status: ready`, JIT enabled.
- [x] Run Luau assertions inside Tern
  `Wsl.parse_names`, `Wsl.parse_list`, `State.options().forward`, `pending` cwd matching, and `set_distros` / `distros`: all pass.
- [x] Load `window.luau` with headless `tern shot`
  Isolated `STENCIL_LOG_DIR`: exit 0, no window entry load error.
