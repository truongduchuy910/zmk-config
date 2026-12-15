# tmux cheat sheet

Written for tmux 3.6 with no config file, so everything here is the stock defaults.

Almost every shortcut is the **prefix** `Ctrl+b`, released, then a key. tmux has three levels: a **session** holds **windows** (like tabs), and each window holds **panes** (splits).

## Sessions

| Keys / command | Action |
|---|---|
| `tmux new -s name` | New named session |
| `tmux ls` | List sessions |
| `tmux a -t name` | Attach to a session |
| `tmux kill-session -t name` | Kill a session |
| `prefix d` | Detach (session keeps running) |
| `prefix s` | Pick a session from a tree |
| `prefix $` | Rename session |
| `prefix (` / `)` | Previous / next session |
| `prefix L` | Last session |

## Windows

| Keys | Action |
|---|---|
| `prefix c` | New window |
| `prefix ,` | Rename window |
| `prefix n` / `p` | Next / previous window |
| `prefix 0`–`9` | Jump to window by number |
| `prefix l` | Last used window |
| `prefix w` | Pick from a tree of all windows |
| `prefix '` | Prompt for a window index |
| `prefix f` | Find a window by text |
| `prefix .` | Move window to another index |
| `prefix &` | Kill window |

## Panes

| Keys | Action |
|---|---|
| `prefix %` | Split left/right |
| `prefix "` | Split top/bottom |
| `prefix ←↑↓→` | Move to the pane in that direction |
| `prefix o` | Next pane |
| `prefix ;` | Last active pane |
| `prefix q` | Show pane numbers (press a number to jump) |
| `prefix z` | Zoom pane to full window, and back |
| `prefix x` | Kill pane |
| `prefix !` | Break pane out into its own window |
| `prefix {` / `}` | Swap pane with previous / next |
| `prefix Ctrl+o` | Rotate panes |
| `prefix Space` | Cycle through layouts |
| `prefix Alt+1`…`Alt+5` | Pick a preset layout (even-horizontal, even-vertical, main-horizontal, main-vertical, tiled) |
| `prefix Ctrl+←↑↓→` | Resize by 1 cell |
| `prefix Alt+←↑↓→` | Resize by 5 cells |
| `prefix m` | Mark a pane (`prefix M` clears the mark) |

## Scrolling and copying

| Keys | Action |
|---|---|
| `prefix [` | Enter copy mode (scroll with arrows, PgUp/PgDn) |
| `prefix PgUp` | Enter copy mode and scroll up one page |
| `Ctrl+Space` | Start selection |
| `Alt+w` | Copy selection and exit |
| `Ctrl+s` / `Ctrl+r` | Search forward / backward |
| `q` | Leave copy mode |
| `prefix ]` | Paste |
| `prefix =` | Choose a buffer to paste |

With `setw -g mode-keys vi`, copy mode uses vi keys instead: `v`/`Space` to select, `Enter` to copy, `/` and `?` to search, `hjkl` to move. tmux may already have chosen vi keys if `$EDITOR` or `$VISUAL` contains "vi".

## Other useful keys

| Keys | Action |
|---|---|
| `prefix ?` | List every key binding |
| `prefix :` | Command prompt (e.g. `swap-window -t 1`, `join-pane -t 2`) |
| `prefix t` | Big clock |
| `prefix i` | Info about the current window |
| `prefix D` | Choose a client to detach |
| `prefix Ctrl+z` | Suspend the tmux client |

## A starter config

The defaults are awkward in a few spots. These lines in `~/.tmux.conf` fix the common ones:

```tmux
set -g mouse on                 # click panes, drag borders, scroll wheel
set -g base-index 1             # windows start at 1, not 0
setw -g pane-base-index 1
set -g renumber-windows on
setw -g mode-keys vi

# splits that open in the current directory, with easier keys
bind | split-window -h -c "#{pane_current_path}"
bind - split-window -v -c "#{pane_current_path}"

# vim-style pane movement
bind h select-pane -L
bind j select-pane -D
bind k select-pane -U
bind l select-pane -R

# reload config
bind r source-file ~/.tmux.conf \; display "reloaded"
```

Note that `bind l` replaces the default "last window" binding. Many people also move the prefix to `Ctrl+a` (`set -g prefix C-a; unbind C-b; bind C-a send-prefix`).

On a ZMK keyboard, the prefix can also go on a single key or combo in the keymap with `&kp LC(B)`.
