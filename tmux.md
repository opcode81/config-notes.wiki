> Default prefix: `Ctrl+b`

## Sessions

| Command | Action |
|---|---|
| `tmux new -s name` | Create a named session |
| `tmux ls` | List sessions |
| `tmux attach -t name` | Attach to a session |
| `Ctrl+b d` | Detach from session |

## Windows

| Keys | Action |
|---|---|
| `Ctrl+b c` | Create a new window |
| `Ctrl+b n` | Next window |
| `Ctrl+b p` | Previous window |
| `Ctrl+b 0–9` | Switch to window by number |
| `Ctrl+b w` | Show window list |
| `Ctrl+b ,` | Rename current window |
| `Ctrl+b &` | Close current window |

## Panes

| Keys | Action |
|---|---|
| `Ctrl+b %` | Split pane vertically |
| `Ctrl+b "` | Split pane horizontally |
| `Ctrl+b ←/→/↑/↓` | Move between panes |
| `Ctrl+b o` | Move to next pane |
| `Ctrl+b z` | Toggle pane zoom |
| `Ctrl+b x` | Close current pane |
| `Ctrl+b q` | Show pane numbers |
| `Ctrl+b {` | Move pane left |
| `Ctrl+b }` | Move pane right |

## Resize Panes

| Keys | Action |
|---|---|
| `Ctrl+b Ctrl+←` | Resize left |
| `Ctrl+b Ctrl+→` | Resize right |
| `Ctrl+b Ctrl+↑` | Resize up |
| `Ctrl+b Ctrl+↓` | Resize down |

## Copy Mode

| Keys | Action |
|---|---|
| `Ctrl+b [` | Enter copy mode |
| Arrow keys / `Page Up` | Scroll |
| `q` | Exit copy mode |
| `Ctrl+b ]` | Paste copied text |

## Other

| Keys | Action |
|---|---|
| `Ctrl+b ?` | Show all key bindings |
| `Ctrl+b :` | Open tmux command prompt |
| `Ctrl+b t` | Show clock |