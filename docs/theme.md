# Theme: Dracula

Used everywhere. Ghostty's built-in `Dracula` theme; palette: https://draculatheme.com/contribute#color-palette

| Name | Hex | Used for |
|---|---|---|
| background | `#282a36` | Background, fzf background, tmux window boxes, text on the prompt's branch block |
| dark | `#21222c` | tmux status bar |
| current line | `#44475a` | Prompt folder block, Claude Code prompt background (Ghostty's black), fzf selected line, tmux borders, messages and selection |
| comment | `#6272a4` | Prompt time, tmux machine name (over SSH), fzf header |
| foreground | `#f8f8f2` | Main text |
| red | `#ff5555` | Errors, git status markers, removed lines |
| orange | `#ffb86c` | tmux current window, fzf info |
| yellow | `#ffcb6b` | tmux prefix waiting. Taken from Dracula+: warmer than Dracula's lemon `#f1fa8c`. Set in Ghostty (colours 3 and 11) and Neovim. |
| green | `#50fa7b` | Prompt `❯` (success), added lines, fzf prompt |
| cyan | `#8be9fd` | Only where tools' own Dracula themes use it |
| purple | `#bd93f9` | Prompt branch block and command time, tmux session name, fzf matches |
| pink | `#ff79c6` | fzf pointer |

## Font

Ghostty's built-in **JetBrains Mono**, with ligatures turned off (`font-feature = -calt`, `-liga`, `-dlig`) so `!=` and `=>` stay as typed. Icons come from Ghostty's built-in symbols, so nothing extra is installed.

## Where it's set

| Tool | How | File |
|---|---|---|
| Ghostty | Built-in `Dracula` theme, with black set to `#44475a` and yellow to `#ffcb6b` | [`dot_config/ghostty/config`](../dot_config/ghostty/config) |
| starship | `palette = "dracula"` | [`dot_config/starship.toml`](../dot_config/starship.toml) |
| fzf | `FZF_DEFAULT_OPTS` colours | [`dot_zshrc`](../dot_zshrc) |
| delta | Code colours follow the terminal (`syntax-theme = ansi`). Added lines: green `#50fa7b` on `#2c3f3d` (changed words bold on `#305444`). Removed lines: red `#ff5555` on `#3e2e39` (changed words bold on `#53333c`). Backgrounds are bg tinted with green or red. | [`dot_gitconfig.tmpl`](../dot_gitconfig.tmpl) |
| tmux | Status bar, borders and messages set directly. Session name is purple, or yellow while `Ctrl-b` is waiting; current window is orange. | [`dot_config/tmux/tmux.conf`](../dot_config/tmux/tmux.conf) |
| Neovim | `dracula.nvim` plugin, yellow set to `#ffcb6b` | [`nvim/lua/plugins/colorscheme.lua`](../nvim/lua/plugins/colorscheme.lua) |
| Claude Code | dark-ansi (terminal colours), messages on `ansi:black` (`#44475a`) | [`dot_claude/themes/dark-ansi.json`](../dot_claude/themes/dark-ansi.json) |
| `ls`, `grep`, zsh plugins | Follow the terminal's colours automatically | |

Neovim uses the dracula plugin. Claude Code uses dark-ansi, which takes its colours from the terminal; see [claude.md](claude-code.md).
