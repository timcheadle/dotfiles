# Ghostty

Config: [`dot_config/ghostty/config`](../dot_config/ghostty/config). Reload with **Cmd+Shift+,**. See every option with `ghostty +show-config --default --docs`.

| Setting | Value | Why |
|---|---|---|
| `theme` | Dracula | Built in; see [theme.md](theme.md) |
| `palette = 0` | `#44475a` | Black set to Dracula's "current line" grey, so Claude Code prompts stand out; Dracula's own black is almost the background |
| `palette = 3`, `11` | `#ffcb6b` | Dracula+'s yellow: warmer and more orange than Dracula's lemon yellow |
| Font | JetBrains Mono (built in), ligatures off | `!=` and `=>` stay as typed |
| `window-padding-x` / `-y` | 10 / 8, balanced | A little breathing room around text |
| Transparency and blur | Off (default) | Blur made the screen flicker |

## Notes

- Comments must be on their own line; `key = value  # comment` is an error.
- Some changes may only show in a new window.
- brew needs Ghostty to have **App Management** permission (System Settings → Privacy & Security) to update or adopt apps.
