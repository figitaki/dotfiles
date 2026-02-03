# Dotfiles

Personal dotfiles for Unix/Linux development environments.

## Tools Managed

- **Shell**: Zsh with [oh-my-zsh](https://ohmyz.sh/), custom `hyperzsh` theme
- **Editors**: [Neovim](https://neovim.io/) (as submodule), [Emacs](https://www.gnu.org/software/emacs/) with evil mode
- **Terminals**: [Alacritty](https://alacritty.org/), [Ghostty](https://ghostty.org/)
- **Multiplexer**: [tmux](https://github.com/tmux/tmux) with powerline

## Installation

### macOS

```bash
git clone --recursive https://github.com/figitaki/dotfiles.git ~/dotfiles
cd ~/dotfiles
./macos.sh
```

### Ubuntu

```bash
git clone --recursive https://github.com/figitaki/dotfiles.git ~/dotfiles
cd ~/dotfiles
./ubuntu.sh
```

### Manual Setup

If you only want to symlink the configs without installing dependencies:

```bash
git clone --recursive https://github.com/figitaki/dotfiles.git ~/dotfiles
cd ~/dotfiles
./setup.sh
```

## Structure

```
dotfiles/
├── config/
│   ├── nvim/          # Neovim config (git submodule)
│   ├── alacritty/     # Alacritty terminal config
│   ├── ghostty/       # Ghostty terminal config
│   ├── emacs/         # Emacs configuration
│   └── segla/         # Custom color theme
├── oh-my-zsh/
│   └── custom/
│       ├── plugins/   # Zsh plugins (submodules)
│       └── themes/
├── setup.sh           # Universal installer
├── ubuntu.sh          # Ubuntu-specific setup
├── macos.sh           # macOS-specific setup
├── zshrc              # Zsh configuration
├── tmux.conf          # Tmux configuration
└── hyperzsh.zsh-theme # Custom zsh theme
```

## Features

- **Vi Mode**: Vi-style keybindings in zsh via `zsh-vi-mode`
- **Smart Navigation**: Seamless tmux pane navigation with vim/emacs/fzf awareness
- **Git Integration**: Custom prompt shows branch, status, and time since last commit
- **Modern CLI Tools**: Uses `eza`, `zoxide`, `fzf`, `ripgrep`

## Aliases

| Alias | Command |
|-------|---------|
| `vi`, `vim` | `nvim` |
| `vf` | Open file with fzf in vim |
| `ls` | `eza` |
| `ll` | `eza --long --header --git` |
| `b` | `bun` |

## License

MIT
