# tmux cheat sheet

> Companion to the [terminal setup cheat sheet](terminal-cheatsheet.md) (prompt,
> shell, aliases, helpers). This sheet is tmux-specific.

Prefix is **`Ctrl-Space`** ⭐ (press and release, then the next key). Written
below as `C-Spc`. Your `~/.tmux.conf` in this repo adds a few conveniences
noted with ⭐. Online cheat sheets assume the default `Ctrl-b` — mentally swap.

## The core workflow: attach / detach

This is the whole reason to use tmux — a session keeps running on the machine
after you disconnect.

| Action | Command (from the shell) |
| --- | --- |
| Start/attach a session named `main` | `ta` ⭐ (alias) or `tmux new -A -s main` |
| Start a named session | `tmux new -s agent` |
| Detach (leave it running) | `C-Spc d` |
| List sessions | `tl` ⭐ or `tmux ls` |
| Attach to a session | `tmux attach -t agent` |
| Kill a session | `tmux kill-session -t agent` |

**Reconnecting over SSH:** just `ssh` in normally and run `ta` (or
`tmux attach`). Doing it from an interactive login re-points your SSH-agent
symlink, so existing panes keep working with your forwarded keys. Avoid
`ssh host -t tmux attach` — it's non-interactive and skips that refresh.

## Windows (like tabs)

| Action | Keys |
| --- | --- |
| New window | `C-Spc c` |
| Next / previous window | `C-Spc n` / `C-Spc p` |
| Jump to window N | `C-Spc 1` … `C-Spc 9` (windows start at 1 ⭐) |
| Rename current window | `C-Spc ,` or `tn <name>` ⭐ (shell helper) |
| Reset window name to auto | `tn` ⭐ (no args — re-enables `automatic-rename`) |
| Move window to slot N | `C-Spc .` ⭐ (prompts for slot; inserts & shifts others, clamps out-of-range) |
| Nudge window left / right | `C-Spc <` / `C-Spc >` or `C-Spc Shift-←` / `C-Spc Shift-→` ⭐ (repeatable ~1s) |
| Window picker (visual) | `C-Spc w` |
| Close window | `C-Spc &` (confirms) |

## Panes (splits)

Creating and disposing of panes. **Selecting, resizing, and arranging** them has
its own section next.

| Action | Keys |
| --- | --- |
| Split left/right | `C-Spc %` or `C-Spc |` ⭐ (keeps current dir) |
| Split top/bottom | `C-Spc "` or `C-Spc -` ⭐ (keeps current dir) |
| Zoom pane in/out (fullscreen toggle) | `C-Spc z` |
| Convert pane to its own window | `C-Spc !` |
| Close pane | `C-Spc x` (confirms) or type `exit` |

## Selecting, resizing & arranging panes ⭐

Everything for moving focus, changing pane size, and snapping panes into
layouts, in one place.

> **Why resize is on plain arrows, not `C-arrow` or `Option+arrow`:** tmux's
> default resize binding uses `C-arrow`, which macOS Mission Control eats before
> tmux sees it. It can't live on `Option+arrow` either — Ghostty binds
> `alt+left`/`alt+right` to `esc:b`/`esc:f` (zsh word-motion) by default. So
> resize lives on plain arrows under the prefix.

### Select — move focus between panes

| Keys | Action |
| --- | --- |
| `C-Spc ↑ ↓ ← →` | Move to the pane in that direction |
| `Option-Shift-↑ ↓ ← →` ⭐ | Same, **without** the prefix (root binding) |
| `C-Spc o` | Cycle to the next pane |
| `C-Spc q` | Flash pane numbers; press one to jump to it |

### Resize

| Keys | Action |
| --- | --- |
| `C-Spc ↑ ↓ ← →` ⭐ | Quick nudge, 5 cells/tap. **Repeatable ~1s:** after the prefix, tap any mix of arrows — reverse overshoot with the opposite arrow — without re-pressing prefix |
| `C-Spc R` ⭐ | Pane mode (below), for sustained fiddling |

### Pane mode — `C-Spc R` ⭐

For dialing in a layout hands-free. Press `C-Spc R` once, then:

| Keys (no prefix) | Action |
| --- | --- |
| `↑ ↓ ← →` | Move between panes |
| `Shift-↑ ↓ ← →` | Resize the active pane (5 cells) |
| `[` / `]` | Swap the active pane toward the front / back of the order |
| `Space` | Cycle to the next preset layout (name shown in the banner) |
| `Esc` (or any other key) | Leave pane mode |

A magenta **`PANE MODE`** banner shows in the status bar while it's active, so
you always know the arrows are captured. Move, resize, swap, and re-layout
freely; it stays until you Escape. Swapping to the **front** makes a pane the
"main" one for the `main-*` layouts.

The banner also shows the **current preset** — `⟨even-horizontal⟩`, `⟨tiled⟩`,
etc. — so you can track where you are as `Space` cycles the order
(even-horizontal → even-vertical → main-horizontal → main-vertical → tiled →
wrap). It reads `⟨custom⟩` until you've cycled at least once, or after a manual
resize breaks the preset. (tmux has no built-in "current layout name," so this
is tracked in the `@panelayout` window option.)

### Preset layouts

tmux can auto-arrange **all** panes in a window into one of five layouts. They
don't persist — a layout reflows once when applied; resizing afterward is
free-form until you re-apply one.

| Keys | Layout |
| --- | --- |
| `C-Spc Space` | Cycle to the next preset (easiest — no Option needed) |
| `C-Spc M-1` | even-horizontal (side by side) |
| `C-Spc M-2` | even-vertical (stacked) |
| `C-Spc M-3` | main-horizontal (big pane on top) |
| `C-Spc M-4` | main-vertical (big pane on left) |
| `C-Spc M-5` | **tiled** — even grid |

`M-n` needs the **left** Option (`macos-option-as-alt = left`); if it won't fire,
just cycle with `C-Spc Space`. In the two `main-*` layouts the big "main" pane is
sized by `main-pane-height`/`-width`, set to **70%** in `.tmux.conf` ⭐ — the
stock default is an absolute 24 lines / 80 cols, which makes the main pane the
*smaller* one in a large window. To make a **different** pane the main one, swap
it to the front with `C-Spc {` / `C-Spc }`, then re-apply the layout.

## Two-pane Claude workspace: `cw` ⭐

A shell helper (not a tmux binding) that opens a **new window** — leaving your
current pane untouched — split into two side-by-side panes rooted in a
directory: the left runs Claude Code via `mycc run`, the right is a plain
shell. Focus lands on the Claude pane.

| Command | What it does |
| --- | --- |
| `cw` | New window here; Claude via the dir's `mycc`-mapped account |
| `cw gateway` | …forcing the `gateway` account (overrides the mapping) |
| `cw gateway ~/src/foo` | …`gateway` account, rooted in `~/src/foo` |
| `cw ~/src/foo` | Mapped account, rooted in `~/src/foo` |

The first argument is treated as the directory when it looks like a path;
otherwise it's an account name (`mycc accounts`). Omitting it uses the
directory's `mycc map` account, so map your projects once
(`mycc map gateway ~/src/foo`) and a bare `cw` there just works — an unmapped
directory prompts and offers to remember the answer. Must be run from inside
tmux. See `source/50_tmux.sh`.

## Copy / scroll mode

| Action | Keys |
| --- | --- |
| Enter copy/scroll mode | `C-Spc [` |
| Scroll | arrows / PgUp / PgDn, or **mouse wheel** (mouse is on) |
| Start selection (emacs keys) | `Space` ⭐, move, `M-w` to copy |
| Search backward | `C-r` |
| Quit copy mode | `q` |

Copied text goes to your **Mac clipboard** via OSC 52 (thanks to
`set-clipboard on` + Ghostty). With the mouse you can also just drag to select.

> **Mouse-mode gotcha:** when tmux mouse mode is on, dragging selects into
> tmux's buffer, not the OS clipboard. To make a *native* Ghostty selection
> (e.g. to copy with ⌘C), **hold Shift while dragging**.

## Paste a Mac clipboard image (over SSH) ⭐

Not really tmux, but it lives as a tmux binding. On the headless box you can't
paste a screenshot into Claude Code the normal way — the clipboard is on your
Mac, and Claude Code (running here) can't see it. This bridges it:

| Action | Keys |
| --- | --- |
| Pull Mac clipboard image → type its path into this pane | `C-Spc i` ⭐ |

Copy/screenshot an image on the **Mac**, then press `C-Spc i` in the pane where
Claude Code is waiting. It runs `paste-image` over the reverse mac-bridge (Mac
`pngpaste` → `scp` back here), then types the saved file **path** into the
prompt. Add your question and send — Claude Code loads an image from a plain
path. Brief pause during the round-trip; if the clipboard has no image (or the
bridge is down) it types nothing and flashes a message. From a shell you can
also just run `paste-image` to get the path. See `darwin/mac-bridge/README.md`.

## Session & misc

| Action | Keys |
| --- | --- |
| Reload config | `C-Spc r` ⭐ |
| Command prompt (type any tmux command) | `C-Spc :` |
| Rename session | `C-Spc $` |
| Session picker (visual) | `C-Spc s` |
| List all key bindings | `C-Spc ?` |
| Show a big clock | `C-Spc t` |

## Persistence across reboots (resurrect + continuum) ⭐

Detach and reattach keep the session and its processes running. Resurrect and
continuum recover the tmux layout after a reboot or tmux-server restart.

| Action | Command or keys |
| --- | --- |
| Save layout now | `C-Spc C-s` |
| Restore the latest saved layout | Run `tmux-restore` from a shell outside tmux |

Continuum saves automatically every 15 minutes. Before a reboot, save manually
to capture the current layout. After the reboot, open a shell outside tmux and
run `tmux-restore`. It restores the latest snapshot into a fresh tmux server
and attaches the `main` session.

A reboot ends running processes, including agents. Restoration brings back the
layout, panes, current directories, shell history, and visible scrollback, but
you must restart any commands in the restored panes.

## Sending a literal `Ctrl-Space` to the shell

Because the prefix is `C-Spc` (which is also emacs/readline "set mark"), press
**`C-Spc C-Spc`** to send a single `Ctrl-Space` through to the program
underneath. Same reason `Space` (not `C-Spc`) starts a selection in copy mode:
the prefix always wins over copy-mode bindings.

## Handy from-the-shell commands

```sh
tmux ls                      # list sessions
tmux new -s NAME             # create a session
tmux attach -t NAME          # attach
tmux kill-session -t NAME    # kill one session
tmux kill-server             # kill everything
tmux source-file ~/.tmux.conf   # reload config outside tmux
```

## Learn more

- `man tmux` — the authoritative reference (long but searchable).
- `C-Spc ?` inside tmux — live list of every current binding.
- Official wiki: https://github.com/tmux/tmux/wiki
