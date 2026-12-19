# Innei's Dotfiles

### Usage

Install rcm first. then run 

```bash
cd
git clone https://github.com/Innei/dotfiles --depth=1 --recurse-submodules --shallow-submodules ~/.dotfiles
rcup -t base
```

After, you will get normal config. (Eg. Tmux, zsh, git ...)

### Set up other config

nvim, ranger config can set up with `-t`

```sh
rcup -t nvim
rcup -t ranger
```

NeoVim docs following this: 

[Readme](./tag-nvim/config/nvim/README.md)

### Agent gates

`.agent-gates` is [Innei/agent-gates](https://github.com/Innei/agent-gates), shims that stop AI agents from running destructive `rm`, `git`, `pkill` and `killall` commands. On a new Mac:

```sh
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshenv
~/.dotfiles/.agent-gates/test.sh && ~/.dotfiles/.agent-gates/install.sh
```
