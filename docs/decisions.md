# Decisions

Why things are the way they are. Details of each setup live in the other docs.

## Overall approach

| Decision | Why |
|---|---|
| **chezmoi + Homebrew**, no Nix | Both Macs are set up the same way. The work Mac (Jamf) only allows 5-minute admin windows, and nix-darwin needs admin on every change. chezmoi needs no admin; brew handles apps and tools. |
| **Mac first**, Linux (kubetops) later | The Mac is the daily machine. Configs are plain files so they can be reused on Linux. |
| **Repo is shared stuff only** | Work and personal Macs are nearly identical. Work-specific things go in local files the repo never touches (`~/.zshrc.local`, `~/.gitconfig.local`, `~/.Brewfile.local`), which keeps a public repo safe. |
| **No work/personal switch** | One setup for every Mac keeps the repo simple. Where Macs differ (like Alfred and iCloud), scripts check what's there instead of asking. |
| **No personal info in the repo** | The repo is public. Name and git email are asked once per machine by chezmoi and stored in `~/.config/chezmoi/chezmoi.toml`. |
| **chezmoi symlink mode**, repo at `~/src/dotfiles` | Editing a config in `~` edits the repo directly. `~/.local/share/chezmoi` links to the repo so it's easy to find. Templated files (`.tmpl`) are copied and need `chezmoi apply`. |
| **No Dropbox or Mackup** | Everything lives in the repo or in each app's own sync. |
| **Default branch is `main`** | Modern default; matches `init.defaultBranch = main`. The pre-2020 setup is on the `archive` branch. |

## Git

| Decision | Why |
|---|---|
| One git email per Mac, asked on first setup | Simple: the work Mac never needs the personal email, and the other way round. |
| delta for diffs | Readable, syntax-highlighted diffs. |
| `pull.rebase`, `rebase.autoStash`, `zdiff3`, `rerere`, `autoSetupRemote` | Modern defaults that remove common friction. |
| No `fetch.prune` | Keep remote branches until deleted on purpose. |
| Short aliases for the commands actually used | `gs`, `gd`, `gco`, `gc`… are fast to type. `gb` is blame and `gbr` is branch. |
| No commit signing | Each laptop has different keys, so one shared signing key doesn't fit. A Mac can turn it on in `~/.gitconfig.local`. |

## Shell

| Decision | Why |
|---|---|
| Plain zsh, no oh-my-zsh | Faster and easier to understand; only the needed bits. |
| Plugins via brew, no plugin manager | Only one real plugin (autosuggestions); one `brew upgrade` updates everything. Switch to antidote if the list grows past ~5. |
| starship, two-line prompt | Folder, branch + status on the left; duration and time on the right. Only listed modules are shown, so it stays fast (~35ms). |
| Prompt folder and branch in solid arrow blocks | Inspired by the screenshot in the `mitchellh/nixos-config` README. Kept from before: git status, short time, and a separate line for typing. |
| `❯` turns red on failure, no exit code shown | Subtle is enough. |
| Per-tab history | Each tab keeps its own history until it closes; commands are still saved right away. |
| No syntax highlighting while typing | Colouring commands as you type is distracting. |
| Built-in `ls`/`grep` colours, not eza/bat | Simple and safe on Linux. eza/bat can be added later, aliased only if installed. |
| Miller (`mlr`) for CSV/TSV/JSON | Actively maintained toolkit; `csvhead` is a small shell function on top. |
| mise for Ruby and Node, no global versions | Fast, and reads existing `.ruby-version` / `.nvmrc` files. Each project pins its own version. |
| uv for Python | The modern standard for Python; keeps mise and uv from both managing Python. |

## Look and feel

| Decision | Why |
|---|---|
| Dracula everywhere | Trying standard Dracula in Dec 2026. Yellow is taken from Dracula+ (`#ffcb6b`): it's warmer, where Dracula's is a lemon yellow. Before that: Dracula+ (liked for its higher contrast), and Tokyo Night before that. Set in each tool; anything using the terminal's 16 colours follows automatically. See [theme.md](theme.md). |
| JetBrains Mono, ligatures off | Clear letterforms and comfortable line height; operators like `!=` stay as typed. Built into Ghostty, so nothing to install. |
| Ghostty as the terminal | Modern and fast, with the theme and icons built in. |
| Ghostty: solid window, no blur, extra padding | Background blur made the screen flicker, so the window is solid. Padding gives a little breathing room. |
| No Ghostty quick terminal | Alfred covers quick launching. |

## Apps and tools

| Decision | Why |
|---|---|
| `gh` and `glab` on every Mac | Small and harmless where unused; avoids per-Mac Brewfiles. |
| One-Mac apps in `~/.Brewfile.local` (e.g. osxphotos) | Kept out of the shared list; `chezmoi apply` installs it if present. |
| Every app and tool in the Brewfile, including ones installed by hand (adopted) | One list, one update command, and a new Mac gets everything. |
| Slack from brew, not the App Store | Consistent with the other apps; new Macs don't depend on an App Store sign-in. |
| Rectangle Pro | The paid version is the one in use. |
| Neovim as the editor | `vi` and `vim` open it; `EDITOR` is `nvim`. |
| Project services (redis, postgres…) aren't global | Added per project when needed. |

## SSH

| Decision | Why |
|---|---|
| SSH isn't managed by this repo | The work Mac's SSH settings are managed by Jamf, and keys are machine-specific. Each Mac sets up SSH on its own. |

## tmux

| Decision | Why |
|---|---|
| tmux, not Zellij | Mainly for keeping sessions alive (e.g. on kubetops). tmux is the standard and is everywhere. |
| Default prefix `Ctrl-b` | Matches guides online. |
| Few, guessable keys (`\|`, `-`, arrows, `z`, `c`, `x`) and the mouse on | Easier to build muscle memory. The status bar shows when the prefix is active. |
| No `Ctrl-1`..`9` window switching | macOS uses those keys for desktops. |
| No plugin manager | The config is small; colours are set directly. |
| Status bar shows only session, windows, and the machine name over SSH | Those are the only things worth acting on. The time is in the prompt and the Mac menu bar. Tried IP, disk, load and memory in Dec 2026: too much. |

## Neovim

| Decision | Why |
|---|---|
| LazyVim | Works well out of the box, and the key menu makes it easy to discover. |
| Whole `~/.config/nvim` linked to `nvim/` in the repo | Neovim writes its plugin lock file there, so it's saved in the repo too. |
| Starter's Apache LICENSE kept in `nvim/` | It covers the copied starter files. |
| Command line at the bottom | Classic vim position; noice's other features stay. |

## macOS

| Decision | Why |
|---|---|
| One settings script, run by chezmoi on change | Both Macs match; no admin needed. |
| Trackpad, mouse and Dock look recorded as they are | New Macs match the current feel. |
| Dock: no delay, no recent apps, pinned apps via `dockutil` | Faster, tidier, and a new Mac gets the same Dock. Apps not installed are skipped. |
| Keyboard: no autocorrect, smart quotes/dashes or double-space full stop | They break code and commands. |
| Finder: extension-change warning on | Avoids renaming mistakes. |
| Spotlight on Option+Space, Alfred on Cmd+Space; Ctrl+1–9 and Ctrl+arrows for desktops | Muscle memory. |
| Light mode, no hot corners, screenshots on the Desktop, volume sound and startup chime on | Personal preference. The chime is the macOS default, so no admin step is needed. |
| Alfred syncs via iCloud Drive, not the repo | iCloud is built into every Mac. Alfred data can be personal, so it stays out of a public repo. |
| Without iCloud (work Mac): plain Alfred, script sets Cmd+Space | iCloud can't be signed into there, and snippets/workflows aren't needed at work; only the hotkey matters. The script checks for the iCloud folder, so no work/personal setting is needed. |

## New Mac setup

| Decision | Why |
|---|---|
| One-command `install.sh`, run with `bash -c "$(curl ...)"` | A fresh Mac goes from nothing to set up. This form keeps the terminal interactive, so Homebrew's password prompt and chezmoi's questions work (`curl \| bash` breaks them). |
| `dotfiles-update` alias reruns the installer from GitHub | One easy-to-remember command; always runs the latest installer. |
| `chezmoi apply` runs `brew bundle --no-upgrade` when the Brewfile changes | Both Macs stay in sync automatically; upgrades stay a separate, deliberate `brew upgrade`. |
| Installer moves an existing `~/.zshrc` to `~/.zshrc.local` | Machines with their own shell setup (like the work Mac) keep it, and chezmoi doesn't stop to ask about overwriting. If `~/.zshrc.local` already exists, the old file is saved as `~/.zshrc.pre-dotfiles` so nothing is lost. |
| Work Mac: open a new Terminal tab after starting the Jamf admin window | A tab opened earlier can still turn down the password for `sudo`, so brew's prompts fail. |
| Short manual checklist: sign-ins, App Management, Alfred, log out | These need sign-ins or privacy approvals that can't be scripted. |
| Installer checks Alfred and log-out, and lists only what's left | Rerunning it shouldn't nag about things already done. Sign-ins and App Management are in the setup guide. |

## Claude Code

| Decision | Why |
|---|---|
| Shared `settings.json` in the repo | Both Macs get the same model, thinking, display and theme. |
| Model pinned to the newest Opus (5.6), not `opus` | Always want the newest. In Dec 2026 the `opus` shortcut still pointed to 5.5. Go back to `opus` once it catches up. |
| No status hooks | Ghostty shows Claude's status itself. |
| No Claude co-author line on commits or PRs | Commits are mine; the line made GitHub list Claude as a contributor. Old commits were rewritten to drop it. |
| One personal instructions file (`agents/AGENTS.md`) shared by Claude Code and Codex | Edit once, every tool follows it. |
| Theme: dark-ansi, your messages on a grey band | Code is coloured with the terminal's Dracula palette. ANSI themes only allow the 16 terminal colours, so diffs keep their built-in look. Prompts sit on black, which Ghostty sets to Dracula's "current line" grey `#44475a`: Dracula's own black is almost the background, and bright black was too light. Changing black rather than bright black keeps zsh's grey autosuggestions readable. |
