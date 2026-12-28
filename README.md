<div>
  <img src=".github/assets/logo.png" alt="DOT Logo" width="200"/>
</div>

# TK Dotfiles

This repo contains my dotfiles. There are many others like it, but this one is mine. My dotfiles are my best friend. It is my life. I must master it as I must master my life. Without me, my dotfiles are useless. Without my dotfiles, I am useless. (quote from Full Metal Jacket for the Gen Z'ers)

Originally forked from @Holman's dotfiles, I took his general premise and edited them to fit my own needs.

I use (Typescript/JavaScript, Node, Go, git, system libraries, and so on), so the project is structured accordingly.

[Fork it](https://github.com/akornmeier/dotfiles/fork), remove what you don't use, and build on what you do use.

## Topics

Below is the general layout of my setup. Please review this _**before**_ running the install scripts.

- **bin/**: Anything in `bin/` will be added to your `$PATH` and available everywhere. Includes `dot` (dotfiles manager), `e` (editor launcher), `claude-agents` (multi-pane tmux launcher for Claude Code agents), and `clear-caches` (frees disk space by clearing rebuildable caches; `-n` previews; pick what to clear from a checklist).
- **Brewfile**: Manages three types of applications:
  1. Brew Tap - service level tasks
  2. Brew formulas - command-line tools and packages
  3. Cask - GUI applications like Chrome, Discord, Warp, and Zoom

  **Note**: Mac App Store apps via `mas` are currently disabled due to compatibility issues with macOS Sequoia (15.x). These apps are commented out in the Brewfile and should be installed manually through the App Store.

  **You'll want to edit this file before you run the initial setup**.

- **claude/**: Configuration for Claude Desktop and Claude Code MCP (Model Context Protocol) servers. The `install.sh` script manages:
  - **Claude Desktop**: Symlinks MCP server config to `~/Library/Application Support/Claude/`
  - **Claude Code**: Adds MCP servers via CLI (`sequential-thinking`, `serena`)
  - Gracefully skips setup if Claude Desktop/Code is not installed
  - Preserves existing user configurations
- **tmux/**: Terminal multiplexer configuration for multi-pane workflows (e.g., running Claude Code agents side by side). Includes:
  - **tmux.conf.symlink**: Full tmux config with Ctrl+a prefix, vim-style navigation, mouse support, and a Tokyo Night-inspired status bar
  - **install.sh**: Installs TPM (Tmux Plugin Manager) and plugins (`tmux-sensible`, `tmux-resurrect`, `tmux-continuum`, `tmux-yank`)
  - **aliases.zsh**: Tmux shortcuts (`ta`, `ts`, `tl`, etc.) and Claude Code orchestration alias (`cldyo`)
- **topic/\*.zsh**: Any files ending in `.zsh` get loaded into your
  environment.
- **topic/path.zsh**: Any file named `path.zsh` is loaded first and is
  expected to set up `$PATH` or similar.
- **topic/completion.zsh**: Any file named `completion.zsh` is loaded
  last and is expected to set up autocomplete.
- **topic/\*.symlink**: Any files ending in `*.symlink` get symlinked into
  your `$HOME`. This is so you can keep all of those versioned in your dotfiles
  but still keep those autoloaded files in your home directory. These get
  symlinked in when you run `dot bootstrap` or `script/bootstrap`.

## Getting Started

### Quick Install

On a fresh macOS machine, run this one-liner to install everything:

```sh
bash -c "$(curl -fsSL https://raw.githubusercontent.com/akornmeier/dotfiles/main/install.sh)"
```

This will:

1. Clone the dotfiles repository to `~/.dotfiles`
2. Run `dot bootstrap` to set up everything
3. Prompt you through Git configuration and installation

**Note**: You'll need Git installed first. On macOS, run `xcode-select --install` if you don't have it.

### Manual Installation

If you prefer more control, clone and run manually:

```sh
# Clone (or fork) the repo
git clone https://github.com/akornmeier/dotfiles.git ~/.dotfiles

# Navigate to the directory
cd ~/.dotfiles

# Run the bootstrap command
dot bootstrap
# or use the legacy script
# script/bootstrap
```

### Prerequisites

Before running the installation, you may want to review and customize:

- **Brewfile**: Edit to include/exclude applications you want installed
- **zsh/zshrc.symlink**: Update paths specific to your machine
- **macos/set-defaults.sh**: Review macOS system preferences to be set

The bootstrap command will:

1. 🔧 Set up your Git configuration (name and email)
2. 🔗 Create symlinks for dotfiles in your home directory
3. 📦 Check if Homebrew is installed (installs if needed)
4. ❓ Prompt you to continue with the full installation

If you choose to continue, the installation (`dot install`) will:

1. 📦 Install all packages from the Brewfile (brew, cask, and mas apps)
2. 🔧 Set up FNM and Node.js LTS
3. ⚙️ Run all topic-specific installers (macos, fnm, zsh, tmux, claude)
4. 🍏 Apply macOS system defaults

### Password Prompts

You may be prompted for your password a few times during installation:

1. **For FNM symlinks** (only on first run) - Creates system-wide Node.js access
2. **For macOS defaults** - Applies system-level preferences

On subsequent runs, if everything is already configured, you may not be prompted at all!

### What Gets Installed

- **Homebrew packages**: Command-line tools like git, fnm, starship, uv, etc.
- **Cask applications**: GUI apps like Chrome, Discord, Warp, Zoom, Claude
- **Node.js**: Latest LTS version via FNM
- **Oh My Zsh**: If not already installed
- **tmux + TPM**: Tmux Plugin Manager and plugins (resurrect, continuum, yank)
- **Claude MCP servers**: Model Context Protocol servers for Claude Desktop and Claude Code
  - **sequential-thinking**: Enhanced reasoning capabilities (via npx)
  - **serena**: Advanced code analysis and understanding (via uvx)
- **macOS preferences**: System defaults and configurations

**Note on Mac App Store Apps**: Due to compatibility issues with `mas` on macOS Sequoia (15.x), Mac App Store apps must be installed manually. The following apps are recommended but commented out in the Brewfile:

- Be Focused (Pomodoro Timer)
- CopyClip (Clipboard Manager)
- Dato (Calendar/Time Zone App)
- Hand Mirror (Screen Mirroring)
- Keycastr (Keystroke Visualizer)
- Lungo (Prevents Sleep)
- Magnet (Window Manager)

### Linux (Omarchy)

The same repo installs on [Omarchy](https://omarchy.org) (Arch + Hyprland). `dot` checks `uname` and runs the steps in `linux/dot.sh` instead of `macos/dot.sh`. On Linux it:

- Installs `linux/packages` with `yay` (the Linux counterpart of the `Brewfile`)
- Uses **mise** instead of fnm, pyenv and Homebrew runtimes. Global tools live in `linux/mise.toml`, which is linked to `~/.config/mise/config.toml`
- Links `tmux/tmux.conf.symlink` over Omarchy's `~/.config/tmux/tmux.conf`
- Switches the login shell to zsh. `linux/omarchy.zsh` sources Omarchy's bash env, aliases and helpers so they keep working in zsh. It keeps `c` as the project jumper and maps `pbcopy`/`pbpaste` to `wl-copy`/`wl-paste`
- Skips the macOS defaults and the Homebrew and herdr installers. herdr is a pacman package on Omarchy
- Leaves out the apps removed from the Brewfile (Ghostty, cmux, iTerm2, Supacode, TablePlus); they aren't installed on either OS

System upgrades stay with `omarchy-update`. On Linux, `dot update` only installs missing packages and upgrades the mise tools.

## Keeping Things Up-to-Date

The unified `dot` command provides intelligent management for your dotfiles:

```sh
dot              # Smart updates (default - only updates what's needed)
dot update       # Same as above
dot bootstrap    # First-time setup
dot install      # Full installation
dot cleanup      # Uninstall Homebrew packages not in the Brewfile (macOS)
dot --edit       # Open dotfiles directory in your editor
dot --help       # Show help
```

### `dot` or `dot update` (default)

Intelligently updates only what's needed - perfect for regular maintenance:

- 🔗 Updates symlinks only if changed
- 🍺 Updates Homebrew to latest version
- 📦 Upgrades outdated packages only
- 📦 Installs missing Brewfile packages only
- 🧹 Cleans up Homebrew cache
- 🚫 Removes Homebrew's Node if detected (we use FNM)

**No unnecessary operations** - if everything is up-to-date, it will say so!

### `dot install`

Full installation - useful after major changes or pulling updates:

- 🔗 Updates all symlinks
- 📦 Installs all Brewfile packages
- ⚙️ Runs all topic installers (macOS, FNM, Zsh, tmux)
- 🤖 Configures Claude Desktop/Code MCP servers
- 🍏 Applies macOS system defaults
- 🔐 Only prompts for sudo when actually needed

### `dot cleanup`

macOS only. Lists formulae, casks, and taps installed but missing from the Brewfile, then asks before uninstalling them (`brew bundle cleanup --force`). Add anything you want to keep to the Brewfile first.

### `dot bootstrap`

First-time setup only - run this once when setting up a new machine:

- 📝 Sets up Git configuration (name and email)
- 🔗 Creates symlinks for dotfiles
- 🍺 Installs Homebrew if not present
- ❓ Prompts to continue with full installation

### `dot --edit`

Quickly open your dotfiles directory in your default editor (`$EDITOR`).

You can find this script in `bin/dot`.

## Git Sync and Branch Cleanup

`gsync` fetches and prunes remote refs, pulls when on the default branch, and cleans
up local branches without a matching remote branch. Branches checked out in any
worktree are skipped.

Cleanup checks the fetched `origin/<default-branch>`, not a potentially stale local
branch. It deletes without prompting when:

- The branch tip is an ancestor of the remote default branch.
- Both tips have identical file trees, including squash merges.
- Another branch already has all of its commits: any branch on `origin`, or a local
  branch that is further ahead. Local branches at the same commit still ask, since
  either could be the original.
- GitHub CLI confirms a merged PR to the default branch from the same repository,
  with exactly the local branch tip and a merge commit in the remote default
  branch's history.

Otherwise, it reports that it could not confirm the changes landed and asks before
deleting (default: no). Missing GitHub CLI, authentication/API failures, or extra
local commits do not count as proof of a merge.

In pnpm projects, `gsync` also runs install, build, and test after cleanup.
Run `pnpm test` (or `bash script/test-gsync`) to test cleanup in temporary Git repos;
GitHub responses are stubbed and no working repositories are changed.

## Version Management

This project uses [Changesets](https://github.com/changesets/changesets) to manage versions and releases.

### Creating a Changeset

When you make significant changes to the dotfiles, create a changeset:

```sh
pnpm changeset
# or
pnpm changeset:add
```

This will prompt you to:

1. Select the type of change (major, minor, or patch)
2. Provide a description of your changes

The changeset file will be created in `.changeset/` and committed with your PR.

### Release Process

When changes are merged to `main`, the GitHub Action workflow will:

1. Detect changesets and create a "Version Packages" PR
2. The PR will update the version in `package.json` and generate CHANGELOG.md
3. When the version PR is merged, it creates a Git tag for the release

### Changeset Types

- **Major** (1.x.x → 2.0.0): Breaking changes, major refactors
- **Minor** (x.1.x → x.2.0): New features, backward-compatible changes
- **Patch** (x.x.1 → x.x.2): Bug fixes, small improvements

### Quick Commands

```sh
pnpm changeset:add      # Create a new changeset
pnpm changeset:status   # View pending changesets
pnpm version            # Consume changesets and update version
pnpm release            # Create git tags for new versions
```

## Troubleshooting

### Mac App Store Apps (Mas)

The `mas` CLI tool has known compatibility issues with macOS Sequoia (15.x) and newer versions. Due to Apple's changes in the App Store authentication system:

- `mas account` and `mas signin` commands no longer work
- Installation often fails with `PKInstallErrorDomain Code=201` errors
- Even after manually "purchasing" apps, installation may fail

**Solution**: Install Mac App Store apps manually through the App Store GUI. All `mas` entries in the Brewfile are commented out by default.

### FNM and Node.js

FNM (Fast Node Manager) is used instead of nvm for better performance. Node.js binaries are symlinked to `/usr/local/bin` for system-wide access, which is particularly useful for:

- Claude MCP servers
- GUI applications that need Node.js
- System services and LaunchAgents

### tmux and Claude Code Agents

tmux is configured with TPM (Tmux Plugin Manager) for plugin management. The `claude-agents` script creates multi-pane tmux sessions for running Claude Code agents side by side:

```sh
claude-agents              # 2 panes (default)
claude-agents 3            # 3 panes
claude-agents 4 myproject  # 4 panes, session named "myproject"
```

Key tmux keybindings (prefix is `Ctrl+a`):

| Keybinding       | Action                     |
| ---------------- | -------------------------- |
| `Ctrl+a \|`      | Split pane vertically      |
| `Ctrl+a -`       | Split pane horizontally    |
| `Ctrl+a h/j/k/l` | Navigate panes (vim-style) |
| `Ctrl+a r`       | Reload tmux config         |

**Installing TPM plugins manually**: If plugins aren't installed, press `Ctrl+a I` (capital I) inside tmux to trigger TPM plugin installation.

**Session persistence**: `tmux-resurrect` and `tmux-continuum` auto-save your session layout every 15 minutes. After a reboot, run `tmux` and your pane layout will be restored automatically.

### Claude Desktop and MCP Servers

Claude Desktop and Claude Code can be extended with MCP (Model Context Protocol) servers. The dotfiles automatically configure two powerful servers:

- **sequential-thinking**: Provides enhanced reasoning and step-by-step problem solving
- **serena**: Offers advanced code analysis and symbol-level understanding

**Setup Requirements**:

- Claude Desktop must be installed via Brewfile (`cask 'claude'`)
- OR Claude Code must be installed (`brew install --cask claude-code`)
- Node.js via FNM (for `npx` command)
- `uv` via Homebrew (for `uvx` command)

**Post-Installation**:

- **Claude Desktop**: After running `dot install`, fully quit Claude (File → Exit, not just close window) and restart
- **Claude Code**: Run `/mcp` command to authenticate MCP servers
- Look for the hammer icon in Claude Desktop interface to verify MCP tools are loaded

**Adding More MCP Servers**:

- **Claude Desktop**: Edit `claude/claude_desktop_config.json.template` and run `./claude/install.sh`
- **Claude Code**: Use `claude mcp add` command (see `claude mcp --help`)

**Preserving Custom Configurations**:
If you already have a Claude Desktop config file, the installer will preserve it and show a warning. To use the dotfiles config, backup your existing file and re-run the installer.
