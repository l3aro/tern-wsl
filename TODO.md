# TODO — Windows review (`d95a093`)

## Backlog

## Ready

## In Progress

## Review

## Done
- [x] Remove pane distro entries on pane close
  `lib/state.luau` adds `State.clear_pane_distro(pane)` and `window.luau` calls it from `pane_closed`.
  Verified in an isolated controlled window: closing a WSL tab removes its `pane_distro` kv entry.
- [x] Keep default for `options.forwardInAllShells`
  Decision: stays `true`, so `TERN_*` survives entering WSL from PowerShell/cmd; README already documents this default.
- [x] Set up the Windows test environment
  `tern plugin link .` → `tern plugin list --json`: plugin `wsl` version `0.3.0`, status `ready`, JIT `true`.
- [x] Load `host.luau` in an isolated Tern daemon
  `TERN_CONFIG_DIR` / `TERN_DAEMON_SOCKET` temp: plugin `status: ready`, JIT enabled.
- [x] Run Luau assertions inside Tern
  `Wsl.parse_names`, `Wsl.parse_list`, `Wsl.parse_wsl_conf`, `State.options().forward`, `pending` cwd matching, `set_distros` / `distros`, `pane_distro` cleanup, and `Path` helpers: all pass.
- [x] Load `window.luau` with headless `tern shot`
  Isolated `STENCIL_LOG_DIR`: exit 0, no window entry load error.
- [x] `options.forward` works
  Isolated daemon spawns: `options.forward = {"FOO/u","BAR/p"}` gave `WSLENV=FOO/u:BAR/p`; invalid entries filtered; `{}` left `WSLENV` unset; default forwarded `TERN_PANE/u:TERN_PANE_SOCKET/u:TERN_WINDOW_KEY/u:TERN_EXE/p:TERN_BLOB_DIR/p`.
- [x] `pending` is scoped to launch cwd
  Isolated daemon spawns: different cwd was not rewritten and kept pending; matching cwd (case and trailing slash normalized) rewrote to `wsl.exe -d NoSuchDistroXYZ --cd ...` and cleared pending; `clear_pending(seq)` tested in assertions.
- [x] Unknown `tern-wsl://open/...` links are rejected
  Controlled window: unknown link showed "Unknown WSL distribution" toast, opened no tab/pane, and `State.refresh()` repopulated the cleared distro cache; known link and dashboard row click opened a `wsl.exe` tab; dashboard `r` updated the cached list via `State.set_distros()`.
- [x] Spawn filter returns the spec when rewritten
  Isolated daemon with `autoForward = false`: pending still rewrote the spawn to `wsl.exe` with `-d`/`--cd`.
- [x] Mount refresh is locale-independent
  Controlled window: `WSL: Refresh distributions` did not start a stopped distro and cached no mount; with Fedora running it cached `/etc/wsl.conf` (`/mnt`, enabled) through `wsl -l --running -q`. Tested on en-US Windows with simulated Chinese `parse_list` state; no non-English Windows available.
- [x] General UI smoke test
  Controlled window: dashboard `j/k`, `Enter`/row click, `d`, `s` twice, `r`, `q`, `Esc` (including confirm cancel); `Copy focused path as…` produced `/mnt/c/Windows` and `C:\Windows`; WSL tab title, status segment, mount cache, and tab-close cleanup all verified.
